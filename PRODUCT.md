# PetHome — produto

## Objetivo

Gerir uma empresa de hotel para animais e petsitting num só sistema: animais, espaço, equipa, agenda, dinheiro e comunicação com os donos. Começa com cães; o termo do animal é configurável («Cão/Cães» → «Animal/Animais», «Gato/Gatos») para vender o sistema a outros negócios.

## Perfis

| Perfil | Onde | Acesso |
|---|---|---|
| Administração | Web completa + app | Tudo |
| Equipa | App (também funciona na web) | Hoje, Registar, Cães, Dormidas, Stock, Pagamentos (registar), Chat |
| Dono | App | O meu cão, Novidades, Chat, Por pagar |

## Regras de negócio (definidas pelo Luís, 15/12/2026)

### Ficha do animal
- Foto num círculo com a **cor da zona** a que pertence.
- Cada **chamada de atenção** (agressão) acrescenta um **dente** ao círculo.
- Chip, seguro sim/não (+ seguradora), dono responsável e **segundo número**.
- Autorizações: estar em grupo, fotos nas redes sociais, dar medicação, quem pode recolher.
- Histórico de em que casota dormiu.

### Espaço
- O admin define quantas zonas existem, a cor e a capacidade de dia de cada uma.
- Casotas pertencem a uma zona e têm número de lugares para dormir.
- Rotina diária com horas (por zona ou para todas).

### Equipa e registos
- O admin marca quem vai buscar/levar cada animal, treinos e visitas de petsitting.
- A equipa regista recolhas, entregas, treinos, petsitting, refeições, passeios, dormidas, fotos e chamadas de atenção.
- **Cada registo gera aviso em tempo real para o dono.**
- A equipa pode registar pagamentos.

### Rotas (pedido do Luís, 18/12/2026)
- Cada animal tem **morada** e ponto no mapa (marcado na ficha).
- O admin cria uma rota (dia, hora de saída, quem vai, recolha ou entrega, animais). A ordem é automática a partir do hotel, indo sempre à morada mais perto; pode reordenar à mão.
- Mapa da rota com o hotel, paragens numeradas e percurso; por baixo a **lista pela ordem**: nome, dono, contacto (e 2.º número), morada e **visto no fim**.
- O visto tira a paragem da lista, regista o levantamento/entrega e **avisa o dono e a administração**. Pode anular-se.
- A equipa vê as suas rotas do dia no topo de «Hoje». Botão para abrir o percurso no Google Maps.
- **Depois de criada** (18/12/2026): o admin muda a ordem (↑↓ ou «Ordenar pela mais perto»), e em cada paragem a **hora** (fica fixa), o **local** e o ponto no mapa **só nessa rota** (marcado «só hoje»), uma nota para quem vai, ou passa-o a morada habitual. «Editar rota» muda nome, dia, hora de saída, colaborador, tira/acrescenta animais e pode recalcular as horas.
- **Rotas guardadas (habituais)**: guardar uma rota com nome e dias da semana (ordem e horas; os locais «só hoje» só se escolhido). Em cada dia aparecem as habituais desse dia da semana para criar com um toque, «Criar todas», ou criar as dos próximos 7 dias.
- **Várias rotas por colaborador no mesmo dia** (ex.: recolhas 08:30 e 14:00); aviso quando um animal já está noutra rota desse dia.

### Serviços, dívidas e pagamentos
- Catálogo de serviços com preço, unidade e tempo de equipa (min).
- **Marcar uma estadia ou tarefa lança logo o valor em falta** na conta do dono (preço do serviço ou preço próprio).
- Despesas avulsas (banho, extras) lançadas à mão.
- Ao pagar escolhe-se **abater dívida pendente** (quais serviços) ou **novo pagamento** (fica crédito).
- **Recibo sim/não**; pode ser emitido depois. Numeração `R AAAA/0001`.
- O recibo é interno: a fatura-recibo fiscal tem de sair de programa certificado pela AT.
- **O dono só vê o que tem por pagar** — não vê pagamentos feitos nem recibos.

### Finanças
- Despesas da empresa: **periódicas** (mensal/trimestral/anual), **sazonais** (meses do ano) e **pontuais**.
- Métricas: faturado, recebido, em falta, despesas, resultado e margem; faturado e entradas por mês (mês com mais entradas); cães por dia e ocupação; valor por serviço; ranking por animal (entradas, noites, horas, valor, €/hora); valor médio por estadia, duração média, receita por lugar/noite, taxa de cobrança, custos fixos, ponto de equilíbrio, donos ativos, já marcado a 30 dias.
- **Salários**: salário + prémios por mês, recibo de vencimento entregue sim/não, confronto entre o que o colaborador cobrou aos donos e o que entregou ao admin.
- **Equipa**: retorno, serviços, horas, salários e prémios, retorno por 1 € pago; resumo por colaborador.
- Regra provisória (a confirmar): retorno do colaborador = serviços que fez + quota das noites de hotel do mês dividida pelas horas trabalhadas.

## Fora do âmbito por agora
- Faturação certificada AT (integrar com programa externo).
- Pagamentos online (MB Way/Stripe) dentro da app.
- Marketplace / várias empresas na mesma instalação (multi-tenant) — decidir antes da produção.

## Em aberto
- Chat entre donos (comunidade) ou só dono ↔ equipa (hoje: só dono ↔ equipa).
- Regra de atribuição do retorno das noites de hotel.
- Nome comercial, domínio e preço de venda do sistema.
