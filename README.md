# Aromoterapia — Débora Araújo dos Reis

Site institucional estático da aromaterapeuta Débora Araújo dos Reis.

- **Site no ar:** https://wilsonreis.github.io/aromoterapia/
- **Proposta de design e conteúdo:** [docs/proposta-site-debora.md](docs/proposta-site-debora.md)
- **Guia para desenvolvimento (Claude Code):** [CLAUDE.md](CLAUDE.md)

## Stack

Python (Jinja2, só como gerador estático — não roda em produção) + HTML5 + CSS3 + JavaScript vanilla. Saída 100% estática, sem framework, sem build tool de frontend.

## Como rodar

```powershell
uv sync
uv run python build.py
```

Isso gera o site completo em `dist/`. Para visualizar, sirva a pasta por HTTP (os links internos são absolutos a partir da raiz e não funcionam abrindo o arquivo direto):

```powershell
cd dist
uv run python -m http.server 8000
# abra http://localhost:8000/index.html
```

## Estrutura

```
templates/     páginas e componentes Jinja2 (base, home, blog, política de privacidade)
static/        css, js e imagens
content/blog/  artigos do blog em Markdown (front-matter + corpo)
build.py       gerador estático — também concentra a configuração do site
                (nome, WhatsApp, e-mail, Instagram, domínio, BASE_PATH)
docs/          proposta de design/conteúdo original do projeto
dist/          saída gerada (não versionada — recriada a cada build)
```

## Deploy

O site publicado vem da branch `gh-pages` (histórico próprio, contém só o conteúdo de `dist/`), separada do código-fonte em `master`. Como é um GitHub Pages "de projeto" (`wilsonreis.github.io/aromoterapia/`), o build de publicação precisa do prefixo de caminho correto:

```powershell
$env:BASE_PATH = "/aromoterapia"
uv run python build.py
```

Detalhes completos do fluxo de deploy estão no `CLAUDE.md`.

## Status

Fase inicial — depoimentos são placeholders (marcados no código), e alguns dados de contato/domínio ainda podem mudar conforme a Débora revisa o site.
