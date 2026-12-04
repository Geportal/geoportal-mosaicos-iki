# Geoportal Mosaicos IKI

Mapas, dados e documentos dos mosaicos de áreas protegidas do Projeto IKI (Redes pela Conservação), Funatura – Geoprocessamento. Mesmo motor do [Geoportal UC Tocantins](https://geportal.github.io/geoportal-uc-tocantins/).

**Site:** https://geportal.github.io/geoportal-mosaicos-iki/

| Mosaico | Endereço |
| --- | --- |
| Jalapão | `/jalapao/` |
| Mirador | `/mirador/` |
| Veadeiros–Paranã | `/veadeiros/` |
| Sertão Veredas–Peruaçu | `/sertao-veredas-peruacu/` |
| Pantanal | `/pantanal/` |

Este repositório só publica o site. Os originais ficam no Google Drive (PROJETO IKI): os geodatabases de recorte em `SOCIOECONOMICO/Mosaico X/` e o site pronto em `GEOPORTAL MOSAICOS IKI/` (site.zip em pedaços de 4,5 MB).

## Como o site é atualizado

O fluxo `Publicar geoportal` (`.github/workflows/publicar.yml`) baixa os pedaços do Drive, junta e publica no GitHub Pages. Roda todo dia às 06:41 (Brasília) e pelo botão **Actions → Publicar geoportal → Run workflow**. Se o número de pedaços mudar, atualize a lista `PARTES` no fluxo.
