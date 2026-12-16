# Setup e evidência

## Origem
- Data: 16/12/2026.
- Vibe Coding Toolkit: revisão `7ef68dd` (commit de 08/11/2026), clonada fresca de github.com/soumatheusgomes/vibe-coding-toolkit para uma pasta temporária fora do projeto.
- Produto: PetHome (LMMR Software). Cliente de desenvolvimento: Claude.

## Decisões
| Decisão | Razão | Rever quando |
|---|---|---|
| Protótipo em HTML único, sem Next.js | Validar ecrãs e regras com o Luís antes de investir na stack | Regras de `PRODUCT.md` fechadas |
| Dados em `localStorage` | Protótipo sem servidor | Bootstrap de produção |
| Sem lint/tipos/testes no protótipo | Não há toolchain num ficheiro único | Bootstrap de produção |

## Componentes
| Componente | Ação | Âmbito | Estado |
|---|---|---|---|
| Next.js + TypeScript + Tailwind | Planeado (`docs/prompts/11-next-project-bootstrap.md` do toolkit) | Projeto | Pendente |
| Drizzle + PostgreSQL | Planeado | Projeto | Pendente |
| Zod, Pino, Vitest, ESLint perfil completo | Planeado | Projeto | Pendente |
| Skills Vercel / find-skills | A avaliar no bootstrap | Projeto | Pendente |

## Documentação criada
`PRODUCT.md`, `README.md`, `AGENTS.md`, `CLAUDE.md` (`@AGENTS.md`), `docs/architecture.md`, `docs/design.md`, `docs/onboarding.md`, `docs/quality.md`, `docs/setup.md` — com conteúdo do projeto, sem placeholders.

## Verificações
| Item | Estado | Evidência |
|---|---|---|
| Protótipo abre sem erros nos 3 perfis | Validado | Playwright/Chromium headless, consola sem erros (16/12/2026) |
| Fluxos de pagamentos, recibos, salários e entregas | Validado | Mesmo teste |
| Lint, tipos, testes, build | Pendente | Sem toolchain até ao bootstrap |

## Memória
- Decisões duráveis: `PRODUCT.md` e `docs/architecture.md` neste repositório.
- Registo paralelo no projeto claude.ai «LMMR SOFTWARE» (`claude/pethome.md`).
