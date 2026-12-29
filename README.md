# estudos/ufms/tads/open_weather_map/news_on_weather — News on Weather

> Aplicação de estudo (UFMS/TADS) com serviços Flask (weather/newsletter) + PostgreSQL + Nginx, orquestrados por Docker Compose.

**Status:** `pausado` (trabalho acadêmico) · **Domínio/cliente:** acadêmico (UFMS, TADS / OpenWeatherMap) · **Herança:** submódulo de `estudos`

## O que é / Para que serve

Projeto que integra consulta de clima (OpenWeatherMap) e boletim/notícias, com APIs Flask separadas (`weather` e `newsletter`), banco PostgreSQL e proxy Nginx.

## Features e status

- [x] Compose de desenvolvimento `api_flask_compose/api_flask_compose_dev.yml`
- [x] Serviços Flask `weather` (porta 5002) e `newsletter` (porta 5003)
- [x] PostgreSQL com init em `db/docker-entrypoint-initdb.d`
- [x] Nginx configurado em `api_flask_compose/nginx/`
- [~] Arquivo `api_flask_compose/.env` está **rastreado** (contém configuração; não deve conter segredo real) — saneamento pendente

## Stack

- Python 3.10 / Flask
- PostgreSQL
- Nginx
- Docker / Docker Compose

## Como instalar e executar (Docker)

```sh
cd api_flask_compose
# revise/crie o .env local com as variáveis necessárias (POSTGRES_*, TZ etc.)
docker compose -f api_flask_compose_dev.yml up --build
```

Variáveis de ambiente (nomes): `POSTGRES_DB_DATA`, `POSTGRES_DB_NWS`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`, `TZ` (ver `.env` de exemplo no diretório; **não commitar segredos**).

## Estrutura do repo

```text
news_on_weather/
├── api_flask_compose/
│   ├── api_flask_compose_dev.yml
│   ├── .env                 # ⚠️ rastreado (saneamento pendente)
│   ├── flask/app/
│   │   ├── weather/         # API clima (Flask)
│   │   └── newsletter/      # API newsletter (Flask)
│   ├── db/docker-entrypoint-initdb.d/
│   └── nginx/
├── v1/                      # versão anterior/rascunho
└── README.md
```

## Pendências / próximos passos

- [ ] Trocar `.env` rastreado por `.env.example` e adicionar `.gitignore` para `.env`.
- [ ] Documentar chaves de API externas (ex.: OpenWeatherMap) como variáveis de ambiente, sem valores.

## Links

- Repositório: https://github.com/budkee/news_on_weather
