# 📟 Digidex BI — Painel Digimon Interativo

Painel em **um único arquivo HTML** (HTML/CSS/JS embutidos, sem bibliotecas externas): uma **Digidex estilo Pokédex com essência de Power BI** — fundo digital com grade, glow e binário em CSS puro, artes dos Digimon carregadas da [Digi-API](https://digi-api.com) (com lazy-load) e visuais de BI respondendo aos filtros.

> ⚠️ **Projeto de fã, sem afiliação** com a franquia Digimon. Imagens via Digi-API. HP/ATK/DEF/SPD são **valores ilustrativos** (escala até 150) criados para este painel demonstrativo.

## Coleção — 100 Digimon

- **Heróis (54)**: as 8 linhas clássicas (Agumon, Gabumon, Patamon, Gatomon, Tentomon, Palmon, Gomamon e Biyomon) + linhas do Veemon (até Imperialdramon Modo Paladino), Guilmon, Terriermon, Renamon, Frontier (Fogo e Luz) e Shoutmon (até X7 Superior Mode).
- **Cavaleiros Reais (12)**: Gallantmon/Dukemon e Crimson Mode, Alphamon e Ouryuken, Omnimon/Omegamon e Merciful Mode, Jesmon e GX, UlforceVeedramon e Future Mode, Examon e Magnamon.
- **Sete Lordes Demônios (11)**: Lucemon (3 formas, até Satan Mode), Belphemon (Sleep/Rage), Beelzemon e Blast Mode, Leviamon, Demon/Creepymon, Barbamon e Lilithmon.
- **Vilões supremos (14)**: Apocalymon, Millenniummon e ZeedMillenniummon, Diaboromon e Armageddemon, Myotismon e MaloMyotismon, Mestres das Trevas (Piedmon, Machinedramon, MetalSeadramon, Puppetmon), Devimon, BlackWarGreymon e Ordinemon.
- **Olimpo XII (3 representantes)**: Jupitermon, Apollomon e Dianamon.
- **Quatro Bestas Sagradas (4)**: Azulongmon/Qinglongmon, Zhuqiaomon, Baihumon e Ebonwumon/Xuanwumon.
- **Lendas/Mitos (2)**: Susanoomon e Fanglongmon/Huanglongmon.

Níveis do Infantil ao **Divino** (Mega → Ultra → Divino no topo): 13 Infantil, 15 Adulto, 15 Perfeito, 39 Mega, 12 Ultra e 6 Divino.

## Funcionalidades

- **Cartões de KPI** estilo Power BI: total exibido, poder médio, distribuição por atributo (Vacina/Dados/Vírus/Livre) e o mais forte do filtro.
- **Segmentações (slicers)** por atributo, nível e **categoria** + busca por nome (tolerante a acentos); todos os visuais recalculam juntos.
- **Gráfico de barras** de poder médio por nível (Infantil → Divino).
- **Ficha Digidex**: tela com scanlines, barras HP/ATK/DEF/SPD e **linha de evolução clicável** com miniaturas.
- **Botão EVOLUIR ⚡** com animação completa: tremor, partículas de dados digitais, alternância de silhueta entre as formas, barra de progresso, flash e anúncio da nova forma.
- **Comparação VS**: escolha dois cartões e veja barras espelhadas por atributo, placar e vencedor.
- Responsivo, acessível (foco visível, `aria-pressed`, `role="status"`, `prefers-reduced-motion`) e imagens com `loading="lazy"`.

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

Os dados vivem no array `LINHAS` dentro do `<script>` — fácil expandir com novas linhas. Os nomes de arquivo das imagens foram verificados contra a Digi-API (a API usa vários nomes japoneses, ex.: `V-mon`, `Dukemon`, `Beelzebumon`, `Zeed_Millenniumon`).
