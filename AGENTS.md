# PetHome

## Produto e stack

- Âmbito e regras: `PRODUCT.md`.
- Stack atual: protótipo em HTML/CSS/JS sem dependências nem build (`prototype/index.html`), dados em `localStorage`, tempo real entre separadores por `BroadcastChannel`.
- Stack de produção planeada (ainda não criada): Next.js App Router + TypeScript strict + Tailwind, Drizzle ORM + PostgreSQL, Zod, Pino, Vitest — ver `docs/architecture.md`.
- Setup e evidência: `docs/setup.md`.

## Comandos

- Instalar: não aplicável (sem dependências).
- Desenvolver: `python3 -m http.server 8080 --directory prototype`.
- Lint / tipos / testes / build: indisponíveis no protótipo (ficheiro único sem toolchain). Passam a existir com o bootstrap Next.js.
- Verificação manual: abrir os três perfis e percorrer todas as vistas sem erros na consola (ver `docs/quality.md`).

## Acordos de trabalho

- Ler o código e os docs relevantes antes de editar. Indicar suposições que mudem comportamento ou âmbito.
- A menor alteração completa. Reutilizar padrões existentes (`V.<vista>`, `A.<ação>`, `F.<formulário>`, `modal()`, `avatar()`).
- Manter validação, acessibilidade (alvos ≥ 44 px, foco visível, `prefers-reduced-motion`) e as regras de `PRODUCT.md`.
- Sem abstrações, dependências ou funcionalidades não pedidas.
- Mudar a forma dos dados guardados exige migração em `migrate()` ou nova chave de armazenamento, registada em `docs/architecture.md`.
- Publicar, fazer push, deploy, gastos e ações destrutivas exigem autorização explícita.
- Cada mudança de comportamento atualiza o documento responsável na mesma alteração.

## Padrões e documentação

- Persistência nova (produção): Drizzle + PostgreSQL, um ponto de entrada de ligação, pool limitado e inicialização lazy. Gerar e rever SQL antes de migrar; nunca migrar durante build ou pedidos.
- Validar inputs e env com Zod; Pino no servidor sem segredos.
- `PRODUCT.md` = âmbito; `docs/architecture.md` = estrutura e decisões; `docs/design.md` = interface; `docs/onboarding.md` = preparação; `docs/quality.md` = verificações.

## Ferramentas e estilo

- Conversa concisa em português europeu; código, docs e commits com redação normal.
- Processo proporcional ao tamanho da tarefa (brainstorm → plano → execução → verificação só quando justifica).
- Documentação oficial/Context7 para APIs e versões; canal estável. Nunca enviar segredos ou código privado em pesquisas.

## Git

- Sem hooks, bloqueios de push em `main` ou exigências de branch/worktree.
- Segredos fora de ficheiros versionados; `.env.local` ignorado.
