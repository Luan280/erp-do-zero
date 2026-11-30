# ERP do Zero — fase de requisitos

Documentação de **descoberta e requisitos** de um ERP sob medida para a **Zé do Rock**, uma loja de camisetas de bandas que vende em marketplaces e na loja própria.

> **Estado atual:** fase de análise. O repositório contém **apenas documentação**; a implementação ainda não começou. O objetivo é praticar engenharia de requisitos antes de escrever código.

## Problema
- O estoque não é controlado: não se sabe quantas camisetas há, nem de quais modelos e tamanhos.
- A produção (comprar a peça lisa, estampar, separar, contar, embalar e enviar) não é registrada.
- Vendas em vários canais, sem um lugar único que atualize o estoque.
- Caixa, gastos, investimentos e lucro ficam sem controle centralizado.

## O que foi documentado
| Documento | Conteúdo | Requisitos |
|---|---|---|
| [Initial-definition.md](docs/Initial-definition.md) | Descoberta: problema, objetivos, contexto | — |
| [catalog-products.md](docs/catalog-products.md) | Produto, variações (tema/cor/tamanho/estilo), SKU, busca | 57 RF · 10 RN |
| [stock.md](docs/stock.md) | Estoque físico, reservado, disponível e defeituoso; movimentações, inventário, perdas | 78 RF · 19 RN |
| [production-requirements.md](docs/production-requirements.md) | Registro de produção e consumo de matéria-prima | 53 RF · 16 RN |
| [sales.md](docs/sales.md) | Vendas por canal, status, reserva de estoque | 27 RF · 14 RN |
| [financial.md](docs/financial.md) | Contas, recebimentos, repasses de marketplace | 37 RF · 16 RN |
| [business-rules.md](docs/business-rules.md) | Regras de negócio consolidadas | 91 RN |

**Total:** ~250 requisitos funcionais (RF) e 91 regras de negócio consolidadas (RN).

## Decisões de análise que valem destaque
- **Venda não é recebimento**: o financeiro separa a venda do dinheiro efetivamente recebido, com repasses de marketplace agrupando várias vendas.
- **Estoque por estado** (físico, reservado, disponível, defeituoso), e toda alteração vira uma movimentação rastreável.
- **Histórico preservado**: produtos, movimentações, vendas e lançamentos financeiros não são apagados.

## Próximos passos
Modelagem de dados → definição da stack (provavelmente Django + PostgreSQL) → MVP de catálogo e estoque.

---
Luan Ferreira Lima · [LinkedIn](https://www.linkedin.com/in/luan-lima280/)
