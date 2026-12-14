import ctypes
import html
import json
import os
import platform
import re
import subprocess
import sys
import time
import urllib.parse
import urllib.request
from pathlib import Path

API_KEY = os.getenv("NASA_API_KEY", "DEMO_KEY")
APOD_API_URL = f"https://api.nasa.gov/planetary/apod?api_key={API_KEY}"
APOD_BASE_URL = "https://apod.nasa.gov/apod/"
HEADERS = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"}


def requisitar_url(url: str, tentativas: int = 2, espera: int = 2, timeout: int = 15) -> bytes:
    """Faz requisição HTTP com novas tentativas em caso de falha temporária."""
    ultimo_erro = None
    for tentativa in range(1, tentativas + 1):
        try:
            req = urllib.request.Request(url, headers=HEADERS)
            with urllib.request.urlopen(req, timeout=timeout) as response:
                return response.read()
        except Exception as e:
            ultimo_erro = e
            if tentativa < tentativas:
                time.sleep(espera)
            else:
                raise
    raise ultimo_erro


def extrair_dados_pagina_apod(url_pagina: str, data_rotulo: str) -> dict | None:
    """Extrai imagem, título e descrição de uma página HTML do APOD."""
    pagina = requisitar_url(url_pagina, tentativas=2, timeout=15).decode("utf-8", errors="ignore")

    match_img = re.search(
        r'(?:href|src)\s*=\s*["\']?([^"\'\s>]*image/[^"\'\s>]+\.(?:jpg|jpeg|png|gif))["\']?',
        pagina,
        re.IGNORECASE,
    )
    if not match_img:
        return None

    url_img = urllib.parse.urljoin(url_pagina, match_img.group(1))

    match_titulo = re.search(r"<center>.*?<b>\s*(.*?)\s*</b>", pagina, re.DOTALL | re.IGNORECASE)
    titulo = html.unescape(re.sub(r"<[^>]+>", "", match_titulo.group(1))).strip() if match_titulo else "NASA APOD"

    match_exp = re.search(r"<b>\s*Explanation:\s*</b>(.*?)<p>", pagina, re.DOTALL | re.IGNORECASE)
    descricao = (
        html.unescape(re.sub(r"\s+", " ", re.sub(r"<[^>]+>", "", match_exp.group(1)))).strip()
        if match_exp
        else "Obtido via site oficial APOD."
    )

    return {
        "title": titulo,
        "date": data_rotulo,
        "explanation": descricao,
        "media_type": "image",
        "hdurl": url_img,
        "url": url_img,
    }


def buscar_apod_fallback_site() -> dict:
    """Busca a imagem de hoje no site oficial; se hoje for vídeo, usa o arquivo oficial do APOD."""
    dados_hoje = extrair_dados_pagina_apod(APOD_BASE_URL + "astropix.html", "Hoje")
    if dados_hoje:
        return dados_hoje

    print("O destaque de hoje é um vídeo. Buscando a imagem mais recente no arquivo da NASA...")
    indice = requisitar_url(APOD_BASE_URL + "archivepix.html", tentativas=2, timeout=15).decode("utf-8", errors="ignore")
    paginas_recentes = re.findall(r'href=["\']?(ap\d{6}\.html)["\']?', indice, re.IGNORECASE)[:10]

    for arquivo_html in paginas_recentes:
        data_formatada = f"20{arquivo_html[2:4]}-{arquivo_html[4:6]}-{arquivo_html[6:8]}"
        dados = extrair_dados_pagina_apod(APOD_BASE_URL + arquivo_html, data_formatada)
        if dados:
            return dados

    raise RuntimeError("Não foi possível encontrar uma imagem recente no site oficial da NASA.")


def buscar_apod() -> dict:
    """Consulta a API APOD da NASA e usa o site oficial como fallback automático."""
    try:
        conteudo = requisitar_url(APOD_API_URL, tentativas=1, timeout=6)
        dados = json.loads(conteudo.decode("utf-8"))
        if dados.get("media_type") == "image":
            return dados
        print(f"O destaque de hoje na API é um vídeo ({dados.get('title')}). Buscando imagem recente...")
        return buscar_apod_fallback_site()
    except Exception:
        print("API principal lenta/indisponível. Buscando direto no site oficial da NASA...")
        return buscar_apod_fallback_site()


def baixar_imagem(url: str, pasta_destino: Path) -> Path:
    """Baixa a imagem em alta resolução e retorna o caminho local."""
    pasta_destino.mkdir(parents=True, exist_ok=True)
    extensao = Path(url.split("?")[0]).suffix or ".jpg"
    caminho_arquivo = pasta_destino / f"nasa_apod{extensao}"
    dados_img = requisitar_url(url, tentativas=3, espera=2, timeout=30)
    caminho_arquivo.write_bytes(dados_img)
    return caminho_arquivo.resolve()


def definir_papel_de_parede(caminho_imagem: Path) -> bool:
    """Define a imagem como papel de parede no Windows, macOS ou Linux."""
    sistema = platform.system()
    caminho_str = str(caminho_imagem)

    try:
        if sistema == "Windows":
            return bool(ctypes.windll.user32.SystemParametersInfoW(20, 0, caminho_str, 3))

        if sistema == "Darwin":
            script = f'tell application "Finder" to set desktop picture to POSIX file "{caminho_str}"'
            subprocess.run(["osascript", "-e", script], check=True)
            return True

        if sistema == "Linux":
            uri = caminho_imagem.as_uri()
            subprocess.run(["gsettings", "set", "org.gnome.desktop.background", "picture-uri", uri], check=False)
            subprocess.run(["gsettings", "set", "org.gnome.desktop.background", "picture-uri-dark", uri], check=False)
            return True

    except Exception as erro:
        print(f"Não foi possível aplicar o papel de parede automaticamente: {erro}")

    return False


def main():
    print("Buscando imagem na NASA (APOD)...")
    try:
        dados = buscar_apod()
    except Exception as erro:
        print(f"Erro ao acessar a NASA: {erro}")
        sys.exit(1)

    titulo = dados.get("title", "Sem título")
    data = dados.get("date", "Data desconhecida")
    descricao = dados.get("explanation", "Sem descrição.")

    print("\n" + "=" * 60)
    print(f"Título: {titulo}")
    print(f"Data:   {data}")
    print("=" * 60)
    print(f"\n{descricao}\n")

    url_imagem = dados.get("hdurl") or dados.get("url")
    pasta_imagens = Path.home() / "Pictures" / "NASA_APOD"

    print("Baixando imagem em alta resolução...")
    arquivo_salvo = baixar_imagem(url_imagem, pasta_imagens)
    print(f"Imagem salva em: {arquivo_salvo}")

    if definir_papel_de_parede(arquivo_salvo):
        print("Papel de parede atualizado com sucesso!")
    else:
        print("A imagem foi baixada, mas você precisará defini-la manualmente no seu sistema.")


if __name__ == "__main__":
    main()




































































# NASA Wallpaper 2

Aplicação para buscar e definir imagens astronômicas da NASA como papel de parede.

## Funcionalidades
- Busca imagens diárias através da API pública da NASA (APOD - Astronomy Picture of the HD).
- Exibe título, data e descrição da imagem selecionada.
- Permite baixar ou definir a imagem diretamente como papel de parede.

## Tecnologias utilizadas
- [Ex: Python / JavaScript / HTML & CSS]
- [API da NASA](https://api.nasa.gov/)

## Como executar
1. Clone este repositório:
   ```bash
   git clone [https://github.com/x3agpondi-dev/nasa-wallpaper2.git](https://github.com/x3agpondi-dev/nasa-wallpaper2.git)
