# 📟 Digidex BI — Painel Digimon Interativo

Painel em **um único arquivo HTML** (HTML/CSS/JS embutidos, sem bibliotecas externas): uma **Digidex estilo Pokédex com essência de Power BI** — fundo digital com grade, glow e binário em CSS puro, artes dos Digimon carregadas da [Digi-API](https://digi-api.com) e visuais de BI respondendo aos filtros.

> ⚠️ **Projeto de fã, sem afiliação** com a franquia Digimon. Imagens via Digi-API. HP/ATK/DEF/SPD são **valores ilustrativos** criados para este painel demonstrativo.

## Funcionalidades

- **27 Digimon em 8 linhas evolutivas clássicas** (Agumon, Gabumon, Patamon, Gatomon, Tentomon, Palmon, Gomamon e Biyomon), com arte real nos cartões.
- **Cartões de KPI** estilo Power BI: total exibido, poder médio, distribuição por atributo (Vacina/Dados/Vírus/Livre) e o mais forte do filtro.
- **Segmentações (slicers)** por atributo e nível + busca por nome (tolerante a acentos); todos os visuais recalculam juntos.
- **Gráfico de barras** de poder médio por nível (Infantil → Mega).
- **Ficha Digidex**: tela com scanlines, barras HP/ATK/DEF/SPD e **linha de evolução clicável** com miniaturas.
- **Botão EVOLUIR ⚡** com animação completa: tremor, partículas de dados digitais, alternância de silhueta entre as formas, barra de progresso, flash e anúncio da nova forma.
- **Comparação VS**: escolha dois cartões e veja barras espelhadas por atributo, placar e vencedor.
- Responsivo, acessível (foco visível, `aria-pressed`, `role="status"`, `prefers-reduced-motion`).

## Como rodar

Abra `index.html` no navegador (precisa de internet para carregar as artes da Digi-API) ou sirva a pasta:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Estrutura

```
painel-digimon-interativo/
├── index.html   # página completa (HTML + CSS + JS embutidos)
└── README.md
```

Os dados vivem no array `LINHAS` dentro do `<script>` — fácil expandir com novas linhas.
