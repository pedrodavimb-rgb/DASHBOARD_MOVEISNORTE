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

## Versão standalone (a que você hospeda — Hostinger, etc.)
O `index.html` da raiz deste repositório é uma versão **independente**, com os dados embutidos direto no HTML e a biblioteca de gráficos (`d3.min.js`) incluída em `assets/vendor/` — não depende de nenhum serviço externo nem da Claude para rodar. É essa versão que deve ser enviada para a Hostinger (ou qualquer outra hospedagem).

Para subir: envie a pasta inteira (`index.html`, `assets/`) mantendo a mesma estrutura — o `index.html` referencia `./assets/logo-moveis-norte.png` e `./assets/vendor/d3.min.js` por caminho relativo.

## Atualizando os dados
Os números (investimento, vendas, produtos) estão embutidos direto no `<script>` do `index.html`, nos arrays `metaAds`, `vendasAnuncio` e `produtos` — além disso nos CSVs em `data/`, que servem de fonte de referência. Para atualizar, peça para a Claude gerar uma nova versão com os números novos (ela atualiza os dois lugares e testa antes de enviar).
