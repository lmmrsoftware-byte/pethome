# PetHome

Sistema de gestão para hotel de animais e petsitting, da LMMR Software. Web app com três perfis — administração, equipa e donos — pensado primeiro para cães e preparado para outros animais.

> **Estado:** protótipo funcional (HTML único, dados no browser). A versão de produção (Next.js + PostgreSQL) ainda não começou — ver `docs/architecture.md`.

## Abrir o protótipo

Sem instalação nem build:

```bash
# opção 1: abrir diretamente
open prototype/index.html          # macOS
xdg-open prototype/index.html      # Linux

# opção 2: servidor local (recomendado para testar 2 separadores em tempo real)
python3 -m http.server 8080 --directory prototype
# → http://localhost:8080
```

Entra como **Administração**, **Equipa** ou **Dono**. Os dados de exemplo (20 cães, 12 meses de histórico) ficam no `localStorage` do browser (chave `pethome-v3`). Em **Definições → Repor dados de exemplo** volta ao início.

Para ver os avisos em tempo real: abre dois separadores, um como dono e outro como equipa, e faz um registo.

## O que faz

| Área | Funções |
|---|---|
| Cães | Ficha com foto, chip, seguro, zona (cor do círculo), dentes por chamada de atenção, dono + 2.º contacto, alimentação, autorizações, histórico de casotas |
| Espaço | Zonas com cor e capacidade, casotas com lugares, rotina diária |
| Dormidas | Esta noite, grelha de 14 noites por casota, alerta de lotação, horas de entrada/saída |
| Agenda e rotas | Rotas de recolha/entrega num mapa, ordem automática (mais perto primeiro), lista com nome, contacto, morada e visto; aviso ao dono e à administração em cada levantamento. Tarefas por colaborador |
| Serviços e preços | Catálogo; marcar estadia/tarefa lança logo o valor em falta ao dono |
| Pagamentos | Em falta, por dono, abater dívida ou novo pagamento, recibo sim/não |
| Finanças | Geral (faturado, despesas periódicas/sazonais/pontuais, métricas), Salários (prémios, recibo de vencimento, dinheiro cobrado vs entregue), Equipa (retorno vs custo, resumo por colaborador) |
| Equipa (app) | Tarefas do dia, registo rápido com foto, pagamentos |
| Dono (app) | O meu cão, novidades em tempo real, chat, por pagar |

## Documentação

- `PRODUCT.md` — âmbito, perfis e regras de negócio
- `docs/architecture.md` — estrutura atual e plano de produção
- `docs/design.md` — identidade visual e padrões de interface
- `docs/onboarding.md` — como começar a trabalhar no projeto
- `docs/quality.md` — verificações
- `docs/setup.md` — revisão do toolkit, decisões e estado
- `AGENTS.md` — instruções para agentes de código

© LMMR Software — Luís Matos e Miguel Rego. Repositório privado.
