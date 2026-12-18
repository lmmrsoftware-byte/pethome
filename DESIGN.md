# Design

## Identidade
- Pedido do Luís: **animações de cães e linhas leves**.
- Cores: campo petróleo `#17323A` (barra lateral, dock), fundo branco, acento coral `#F06A4E`, superfícies `#F2F6F7`. Modo escuro com `light-dark()`.
- Tipografia: **Gabarito** (títulos e números) + **Figtree** (texto).
- Zonas têm cor própria escolhida pelo admin; essa cor pinta o anel da foto do animal.

## Ilustrações a traço (SVG inline)
- `dogSit()` — cão sentado; no ecrã de entrada desenha-se (stroke-dashoffset) e abana a cauda.
- `dogSleep()` — cão a dormir com «z» a subir, para estados vazios.
- `dogWalk()` — cão a andar sobre uma linha, na barra lateral.
- Todas as animações param com `prefers-reduced-motion`.

## Avatar do animal
- Foto (ou inicial) dentro de um círculo da cor da zona.
- Um **dente** branco por chamada de atenção, à volta do anel (até 9, depois `+n`).

## Mapa
- SVG com grelha leve, escala e norte; hotel em casa escura, paragens em pino da cor da zona com número; percurso tracejado que «corre» e ponto coral a percorrer as paragens em falta (parado com `prefers-reduced-motion`).
- Lista por baixo com visto circular grande (56 px) para uso com uma mão.

## Padrões
- Computador: barra lateral fixa. Telemóvel (≤ 860 px): dock inferior com 4–5 atalhos + «Mais».
- Cartões com borda fina, números grandes em Gabarito, barras HTML para gráficos (sem bibliotecas).
- Alvos ≥ 44 px, inputs 16 px, foco visível, tabelas `.stack` empilhadas no telemóvel.
- Avisos em «toast» com o cão a traço.
