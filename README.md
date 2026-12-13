# 🌀 Painel Digimon Interativo

Painel web interativo em **um único arquivo HTML** (HTML/CSS/JS embutidos, sem dependências externas e sem imagens protegidas), criado como projeto demonstrativo para o GitHub de **hadestrider**.

> ⚠️ **Dados demonstrativos:** os valores numéricos (HP, ataque, defesa, velocidade e inteligência) são **ilustrativos/fictícios**, criados apenas para este painel. Não são dados oficiais da franquia. Nomes de Digimon pertencem aos seus respectivos detentores; este projeto não usa artes oficiais e não é afiliado à franquia.

## Problema

Explorar uma coleção de personagens costuma exigir rolar listas estáticas, sem forma rápida de filtrar por características nem de comparar dois itens lado a lado. Para estudo de front-end, faltava um exemplo compacto que juntasse busca, filtros combinados, cartões responsivos e comparação — sem framework e sem build.

## Solução

Uma página única, com tema escuro, que embute os dados de 18 Digimon conhecidos (nome, nível, tipo e atributo) e atributos numéricos ilustrativos em escala 0–100. A interface usa apenas iniciais, cores por atributo e CSS/SVG próprios — nenhuma imagem protegida.

## Funcionalidades

- **Busca por nome** (ex.: “Agumon”, “WarGreymon”), com contagem de resultados anunciada via `aria-live`.
- **Filtros combinados** por **nível**, **tipo** e **atributo** (opções geradas a partir dos próprios dados) + botão “Limpar filtros”.
- **Grade responsiva de cartões** com nome, nível, tipo, atributo (com cor própria: Vacina, Vírus, Dados, Livre) e **barras de atributos** — HP, ataque, defesa, velocidade e inteligência.
- **Comparação entre dois Digimon**: selecione dois cartões (o terceiro clique substitui o mais antigo) e veja barras lado a lado, pontos totais, **vencedor por atributo** (🏆) e placar geral em tabela acessível.
- **Acessibilidade**: labels em todos os controles, foco visível, `aria-pressed`/`aria-selected`, `role="status"`, tabela de comparação com `caption` e cabeçalhos, suporte a `prefers-reduced-motion`.
- **Responsivo**: grade e comparação se adaptam de celular a desktop.
- Código **comentado em pt-BR**.

Digimon incluídos (18): Agumon, Gabumon, Patamon, Gatomon, Tentomon, Biyomon, Palmon, Gomamon, Greymon, Garurumon, Angemon, MetalGreymon, WereGarurumon, MagnaAngemon, WarGreymon, MetalGarurumon, Seraphimon e Omnimon.

## Como abrir / rodar

Não precisa instalar nada:

1. Baixe/clone esta pasta.
2. Abra `index.html` direto no navegador (duplo clique) — funciona offline.

Opcional, para servir localmente:

```bash
# na pasta do projeto
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Dados demonstrativos

- Nomes, níveis, tipos e atributos são informações gerais dos personagens.
- **Todos os números são ilustrativos**, inventados para demonstrar barras e comparação. A página exibe esse aviso no topo e no rodapé.
- Os dados vivem no array `DIGIMON` dentro do `<script>` de `index.html` — fácil de editar/expandir.

## Estrutura

```
painel-digimon-interativo/
├── index.html   # página completa (HTML + CSS + JS embutidos)
└── README.md
```

## Próximos passos

- [ ] Ordenar por atributo (ex.: maior ataque primeiro) e busca tolerante a acentos.
- [ ] Compartilhar comparação via URL (`?vs=Agumon,Gabumon`).
- [ ] Linha evolutiva clicável (Infantil → Adulto → Perfeito → Mega).
- [ ] Modo “torneio” com chaveamento entre 4/8 selecionados.
- [ ] Testes automatizados da lógica de filtro/comparação.
