# Elton Lima · Desenvolvedor backend

Desenvolvo APIs em TypeScript com Node.js e NestJS. Tenho três anos de experiência com sistemas comerciais, integrando lojas virtuais, ERPs e meios de pagamento. Também trabalho com PHP, PostgreSQL e Oracle.

## O que entreguei na Coletek

- **CRM comercial.** Automatizei a distribuição de leads entre as equipes de vendas de Minas Gerais e São Paulo. O CRM recebia cerca de **200 leads por mês**.
- **E-commerce B2C.** Fui o principal desenvolvedor do MVP da loja. Implementei o checkout com compra sem cadastro e pagamento por Pix ou cartão via Mercado Pago. Integrei o catálogo e os pedidos ao ANYMARKET.

## Projeto em destaque · Junelo

Criei o Junelo para duas pessoas que dividem despesas e precisam saber quanto cada uma pagou e quanto falta acertar.

Na API, tratei dois casos que afetam o saldo de quem usa o sistema. Um rateio de R$ 49,99 em partes iguais resulta em R$ 25,00 para uma pessoa e R$ 24,99 para a outra. Se a conexão cair depois que a API salvar a despesa, o cliente pode reenviar a requisição com a mesma chave de idempotência sem duplicar o lançamento. Os testes de integração verificam os dois comportamentos com PostgreSQL.

[API em NestJS](https://github.com/limaelton-dev/junelo-api) · [Testes de rateio e idempotência](https://github.com/limaelton-dev/junelo-api/blob/main/test/shared-cash-expense-persistence.e2e-spec.ts) · [Interface em Next.js](https://github.com/limaelton-dev/junelo-web)

[LinkedIn](https://www.linkedin.com/in/limaeltondev) · [eltonlima.contato@gmail.com](mailto:eltonlima.contato@gmail.com)
