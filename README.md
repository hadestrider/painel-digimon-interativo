# 📟 Digidex BI — Painel Digimon Interativo

Painel em **um único arquivo HTML** (HTML/CSS/JS embutidos, sem bibliotecas externas): uma **Digidex estilo Pokédex com essência de Power BI** — fundo digital com grade, glow e binário em CSS puro, artes dos Digimon carregadas da [Digi-API](https://digi-api.com) (com lazy-load) e visuais de BI respondendo aos filtros.

> ⚠️ **Projeto de fã, sem afiliação** com a franquia Digimon. Dados e imagens via Digi-API. HP/ATK/DEF/SPD são **valores ilustrativos** (a API não fornece stats de batalha): gerados de forma determinística com semente **id + nível**, então são estáveis entre visitas. Os 100 Digimon da coleção curada mantêm stats/níveis de destaque próprios (até o nível **Divino**).

## Coleção — TODOS os Digimon da Digi-API

- Carrega **todos** os Digimon da API no navegador (total real exibido no KPI — **1.488** na última verificação), paginando `GET /api/v1/digimon?pageSize=500`.
- Nível e atributo de cada um vêm dos filtros da própria API (`?level=` / `?attribute=`, um conjunto por valor), então os slicers de **atributo** e **nível** são exatos sem baixar 1.488 detalhes.
- **Categoria** (Herói, Vilão, Cavaleiro Real, Lorde Demônio, Olimpo XII, Quatro Sagrados, Lenda/Mito) vale para a **coleção curada de 100**: linhas clássicas, Veemon até Imperialdramon Paladino, Guilmon, Terriermon, Renamon, Frontier, Shoutmon X7 Superior Mode, Cavaleiros Reais, Sete Lordes Demônios completos, vilões supremos, Quatro Bestas Sagradas, Olimpo XII e lendas (Susanoomon, Fanglongmon).

## Funcionalidades

- **Cartões de KPI** estilo Power BI: exibidos no filtro / total real da API, poder médio, distribuição por atributo e o mais forte do filtro.
- **Segmentações (slicers)**: busca por nome/id (tolerante a acentos), **atributo**, **nível** (Bebê I → Divino), **🌍 região/field** e **categoria**; todos os visuais recalculam juntos.
- **Ordenação**: número, **⚔️ ataque maior**, **❤️ HP maior**, poder total, nome e nível.
- **Região/field** (Nature Spirits, Nightmare Soldiers, Dragon's Roar, Metal Empire, Deep Savers, Wind Guardians, Jungle Troopers, Virus Busters, Dark Area, Unknown): a API ignora `?field=` na lista e `/field/:id` não lista membros, então o painel busca o detalhe de cada Digimon do conjunto filtrado (concorrência limitada a 8, com barra de progresso) e guarda os fields em **cache no navegador** (`localStorage`) — nas próximas visitas o filtro de região é instantâneo. Combinar região com atributo/nível/busca reduz o mapeamento.
- **Grade em lotes** de 60 com botão "Carregar mais" e imagens `loading="lazy"` — performance com 1.488 itens.
- **Gráfico de barras** de poder médio por nível sobre o filtro atual.
- **Ficha Digidex**: arte, tipo, região/field, técnicas e **árvore de evolução** (vem de ▼ forma atual ▼ pode evoluir para, com ramificações e imagens) a partir de `priorEvolutions`/`nextEvolutions` reais da API, nós clicáveis para navegar.
- **Botões EVOLUIR ⚡ e DEGENERAR ↩️** com animação completa: evoluir tem tremor, partículas subindo, silhueta alternando, barra de progresso e flash; degenerar (voltar à forma anterior) tem encolhimento, partículas caindo e flash azul. Sem forma anterior/próxima, o botão mostra FORMA INICIAL/FINAL desabilitado.
- **Comparação VS**: escolha dois cartões e veja barras espelhadas por atributo, placar e vencedor.
- Responsivo, acessível (foco visível, `aria-pressed`, `role="status"`, `prefers-reduced-motion`).

## Como rodar

Abra `index.html` no navegador (precisa de internet para a Digi-API) ou sirva a pasta:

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

A coleção curada vive no objeto `CURADOS` dentro do `<script>` (chave = nome do arquivo de imagem na Digi-API, ex.: `V-mon`, `Dukemon`, `Beelzebumon`, `Zeed_Millenniumon`); todo o restante vem da API em tempo de execução.

## Navegação otimizada
Paginação real (24/48/96 por página, anterior/próxima, números, ir para página), barra fixa com contagem e filtros ativos removíveis, busca instantânea (tecla `/` foca a busca), estado dos filtros/página na URL (hash compartilhável), cards leves com `content-visibility` e imagens lazy, skeletons no carregamento e mapeamento de região em segundo plano sem travar a interface. Todos os 1.488 Digimon e filtros/ordenação/evolução/VS mantidos.
