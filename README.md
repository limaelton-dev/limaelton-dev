# Elton Lima · Desenvolvedor backend

Desenvolvo APIs em TypeScript com Node.js, NestJS e PostgreSQL. Tenho três anos de experiência com sistemas comerciais e integrações. Também trabalho com PHP e Oracle.

## Junelo · Finanças compartilhadas

Criei o Junelo para acompanhar despesas e calcular acertos entre duas pessoas. A aplicação está no ar e hoje sou seu único usuário. A API é um monólito modular em NestJS, com persistência em PostgreSQL via TypeORM e interface em Next.js.

- **Modelagem com DDD.** No módulo financeiro, `Money` representa valores em centavos e `ResponsibilitySplit` calcula a parte de cada pessoa. O rateio percentual usa aritmética inteira com `BigInt` e distribui os centavos restantes pelo maior resto. Assim, as partes sempre somam o valor original da compra. [Implementação do rateio](https://github.com/limaelton-dev/junelo-api/blob/main/src/modules/finances/domain/shared-expense/responsibility-split.ts)
- **Transações e idempotência.** O caso de uso grava a despesa e o recibo de idempotência na mesma transação. Se a resposta se perder, o cliente pode repetir a requisição com a mesma chave e recuperar o resultado original sem duplicar o lançamento. [Caso de uso de registro de despesa](https://github.com/limaelton-dev/junelo-api/blob/main/src/modules/finances/application/handlers/record-shared-cash-expense.handler.ts)
- **Testes de integração.** Uso PostgreSQL real para testar duas requisições concorrentes e a tentativa de lançar uma despesa em um ciclo já encerrado. Os testes verificam o que ficou gravado, inclusive após um rollback. [Testes de persistência](https://github.com/limaelton-dev/junelo-api/blob/main/test/shared-cash-expense-persistence.e2e-spec.ts)

O próximo passo é integrar um agente de IA ao Junelo.

[Repositório da API](https://github.com/limaelton-dev/junelo-api) · [Repositório da aplicação web](https://github.com/limaelton-dev/junelo-web)

## Experiência na Coletek

- **CRM comercial.** Automatizei a distribuição de leads entre as equipes de vendas de Minas Gerais e São Paulo. O CRM recebia cerca de **200 leads por mês**.
- **E-commerce B2C.** Desenvolvi o fluxo de checkout e trabalhei nas integrações com Mercado Pago e ANYMARKET durante a construção da loja. O projeto ficou em desenvolvimento e não chegou a ser publicado.

[LinkedIn](https://www.linkedin.com/in/limaeltondev) · [eltonlima.contato@gmail.com](mailto:eltonlima.contato@gmail.com)
