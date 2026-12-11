# Dashboard Meta Ads x Vendas — Móveis Norte

Backup/versionamento do dashboard interativo da Móveis Norte, criado como um artefato (Dashboard) na Claude.

## Versão ao vivo (interativa, com filtros e gráficos funcionando)
https://claude.ai/artifact/PoymWxfQfVZtNhHmWvfH1H

## O que tem aqui
- `index.html` — HTML/CSS/JS do dashboard (identidade visual Móveis Norte: cores, logo, tipografia).
- `assets/logo-moveis-norte.png` — logo da marca usada no cabeçalho.
- `data/meta_ads.csv` — investimento e resultados por campanha (Meta Ads, conta BM01MN, lido manualmente em 11/12/2026).
- `data/vendas_anuncio.csv` — vendas atribuídas a anúncio (cruzamento com a Kommo).
- `data/produtos.csv` — quantidade e valor por tipo de móvel vendido.

## Importante
Este `index.html` **não funciona sozinho** fora da Claude (abrindo direto no navegador ou publicando no GitHub Pages, por exemplo). Ele depende de um runtime (`dash.calc`, `dash.draw`, `dash.data`...) que só existe dentro do artefato na Claude, que é quem lê os CSVs e alimenta os cálculos e gráficos. Este repositório serve como **cópia de segurança do código-fonte e dos dados**, não como um site publicável neste formato.

Para atualizar os dados, edite os CSVs em `data/` e peça para a Claude atualizar o artefato com os novos números.
