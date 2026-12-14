# Papel de parede da NASA 2

Aplicação em Python para buscar imagens astronômicas diárias da NASA (APOD) e defini-las automaticamente como papel de parede.

## Funcionalidades

- Busca a imagem astronômica do dia através da API pública da NASA (APOD).
- Fallback automático para o site oficial do APOD caso a API esteja indisponível ou o destaque do dia seja um vídeo.
- Exibe título, data e descrição no terminal.
- Baixa a imagem em alta resolução para `~/Pictures/NASA_APOD` e aplica como papel de parede (Windows, macOS e Linux).

## Tecnologias utilizadas

- Python 3 (bibliotecas padrão)
- [API da NASA (APOD)](https://api.nasa.gov/)

## Como executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/x3agpondi-dev/nasa-wallpaper2.git](https://github.com/x3agpondi-dev/nasa-wallpaper2.git)
   cd nasa-wallpaper2
