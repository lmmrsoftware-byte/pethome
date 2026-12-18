# Arquitetura

## Hoje: protótipo (`prototype/index.html`)

Um único ficheiro HTML com CSS e JavaScript inline, sem dependências (só fontes Google: Gabarito e Figtree).

| Peça | Onde | Notas |
|---|---|---|
| Estado | objeto `S` | Guardado em `localStorage` com a chave `pethome-v3` |
| Dados de exemplo | `seed()`, `history()`, `seedAll()` | PRNG com semente fixa → resultados reproduzíveis |
| Migração | `migrate(st)` | Acrescenta campos em falta (serviços, cobranças, despesas, salários) |
| Vistas | `V.<nome>()` devolve HTML | Rota pelo `#hash` (ex.: `#financas`) |
| Ações | `A.<nome>(dataset)` | Delegação de `click` em `[data-a]` |
| Formulários | `F.<nome>(valores, form)` | Delegação de `submit` em `form[data-f]` |
| Tempo real | `BroadcastChannel('pethome')` | Só entre separadores do mesmo browser |
| Sessão | `sessionStorage` `pethome-sessao` | Perfil escolhido; sem palavra-passe |

### Coleções em `S`

`settings` (inclui `base` = localização do hotel), `routes`, `zones`, `kennels`, `owners`, `dogs`, `staff`, `stays`, `tasks`, `services`, `charges`, `payments`, `stock`, `routines`, `logs`, `notifs`, `msgs`, `expenses`, `salaries`, `handovers`, `seen`.

Ligações principais:
- `stays.serviceId` / `tasks.serviceId` → `services`; cada estadia/tarefa tem uma `charge` com `ref:{kind,id}` (criada/atualizada em `syncCharge`).
- `charges.pago` acumula; `falta(c) = total − pago`.
- `payments.alloc[] = {chargeId, valor}`; o que sobra é crédito do dono.
- `routes = {data, staffId, tipo, hora, nome, tplId, stops:[taskId]}`; cada paragem é uma `task` com `routeId`, `horaFixa`, `nota` e `lat/lng/morada` próprios quando o local muda só nessa rota (`null` = usa a ficha).
- `routeTemplates = {nome, tipo, staffId, hora, dias:[1–7], stops:[{dogId, hora, morada?, lat?, lng?}]}` — rotas guardadas semanais; `routeFromTpl()` cria a rota de um dia. `dogs` têm `morada`, `lat`, `lng`.
- Avisos à administração: `notifs` com `to:'admin'` (levantamentos e entregas).
- `handovers` = dinheiro cobrado por um colaborador num mês vs o que entregou ao admin.
- Pagamentos ligam ao colaborador pelo nome (`by`) — **a corrigir em produção** (usar `staff_id`).

## Produção (planeado, ainda não criado)

Segue o Vibe Coding Toolkit (`docs/setup.md`).

- Next.js App Router, TypeScript strict, Tailwind, `src/`, alias `@/*`, pnpm.
- Drizzle ORM + PostgreSQL (`pg`), schema em `src/db/schema/`, SQL em `drizzle/`, entrada única `src/db/index.ts`, pool limitado e lazy.
- Zod (env, inputs), Pino com redação de segredos, Vitest para lógica de servidor.
- Autenticação por email com três papéis (`admin`, `staff`, `owner`); cada pedido filtra pelo papel no servidor (o dono só lê os seus animais e cobranças em aberto).
- Tempo real para avisos e chat (ex.: Supabase Realtime ou SSE) — decidir na fase de bootstrap.
- **Mapa real**: o protótipo desenha um mapa esquemático (SVG com grelha, sem ruas) porque a página não pode carregar mapas nem geocodificar moradas. Em produção: MapLibre/Leaflet com mosaicos OpenStreetMap ou Mapbox, geocodificação da morada ao guardar a ficha e otimização do percurso por estrada (ex.: OSRM/Mapbox Optimization).
- Fotos em armazenamento de objetos, reduzidas para WebP antes de guardar.
- PWA com notificações push para donos e equipa.

### Tabelas previstas

`companies` (se multi-empresa), `users` (papel), `owners`, `animals`, `animal_warnings`, `animal_authorizations`, `zones`, `kennels`, `routines`, `stays`, `tasks`, `services`, `charges`, `payments`, `payment_allocations`, `receipts`, `logs`, `notifications`, `messages`, `stock_items`, `stock_moves`, `expenses`, `salaries`, `cash_handovers`.

### Decisões em aberto
- Uma empresa por instalação ou multi-empresa (necessário para vender o sistema).
- Fornecedor de base de dados e tempo real (Supabase vs Postgres gerido + SSE).
- Integração com programa de faturação certificado.
