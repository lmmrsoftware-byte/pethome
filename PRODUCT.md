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
