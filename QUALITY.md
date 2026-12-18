# Qualidade

## Protótipo

Sem toolchain: as verificações são de comportamento num browser.

| Verificação | Como |
|---|---|
| Sem erros JS | Abrir cada vista dos três perfis com a consola aberta |
| Fluxos principais | Criar ficha, estadia, tarefa (gera valor em falta), registar pagamento a abater dívida com recibo, novo pagamento sem recibo, salário, confirmar entrega de dinheiro |
| Dono | Só vê o próprio animal e «Por pagar» (nada já pago) |
| Rotas | Criar rota, editar paragem (hora/local só hoje), editar rota (acrescentar/tirar, recalcular horas), guardar como habitual, criar as da semana, duas rotas do mesmo colaborador no mesmo dia, reordenar, visto numa paragem (sai da lista), aviso no dono e no Painel do admin noutro separador, anular |
| Responsivo | 360 px, 768 px, 1280 px |
| Tempo real | Dois separadores (equipa + dono): registo na equipa aparece como aviso no dono |

A 15–16/12/2026 estes fluxos foram percorridos com Playwright (Chromium headless) sem erros na consola.

## Produção (quando existir)

`pnpm check` = lint + lint:typed + typecheck + lint:rules + test + build, conforme o Vibe Coding Toolkit. Nunca ligar à base de dados nem migrar durante `check` ou `build`.
