# ERP Zé do Rock — Requisitos de Vendas

**Versão:** 0.1
**Status:** Levantamento inicial concluído
**Módulo:** Vendas

---

# 1. Objetivo

O módulo de Vendas deverá permitir registrar manualmente as vendas realizadas nos marketplaces e controlar:

* canal da venda;
* pedido;
* produtos vendidos;
* quantidades;
* preços;
* descontos;
* frete;
* taxas;
* status;
* reserva de estoque;
* saída física;
* cancelamentos;
* devoluções;
* valores necessários para análise financeira.

Inicialmente serão utilizados:

* Shopee;
* Mercado Livre.

---

# 2. Fluxo principal

```text
Venda criada
    ↓
Pendente
    ↓
Estoque reservado
    ↓
┌─────────────────────┐
│                     │
Pagamento confirmado  Cancelamento
│                     │
↓                     ↓
Pago              Liberar estoque
│
↓
Enviado
│
↓
Baixa física do estoque
│
↓
Concluído
```

---

# 3. Cadastro de venda

## RF-VEN-001 — Registrar venda manualmente

O sistema deve permitir cadastrar manualmente uma venda realizada em marketplace.

---

## RF-VEN-002 — Identificar canal

A venda deve possuir um canal.

Inicialmente:

```text
Shopee
Mercado Livre
```

---

## RF-VEN-003 — Registrar identificador externo

O sistema deve permitir guardar o número ou código do pedido fornecido pelo marketplace.

Exemplo:

```text
Canal: Shopee
Pedido: 260817ABC123
```

---

## RF-VEN-004 — Permitir múltiplos itens

Uma venda poderá possuir vários produtos diferentes.

Exemplo:

```text
Venda #001

1 × Nazareth Tour / Preta / G
2 × Iron Maiden / Preta / M
```

---

## RF-VEN-005 — Não exigir cadastro completo de cliente

O registro de venda não deverá depender da existência de um cadastro completo de cliente.

Dados de cliente poderão ser adicionados futuramente se houver necessidade.

---

# 4. Status

## RF-VEN-006 — Controlar status da venda

A venda deverá possuir os seguintes status iniciais:

```text
Pendente
Pago
Cancelado
Enviado
Concluído
```

---

# 5. Reserva de estoque

## RF-VEN-007 — Reservar ao criar venda pendente

Ao registrar uma venda como `Pendente`, a quantidade correspondente deverá ser reservada imediatamente.

---

## RF-VEN-008 — Retirar reserva do disponível

Produtos reservados continuarão fisicamente existentes, mas não poderão ser utilizados em outra venda.

Exemplo:

```text
Físico:      10
Reservado:    2
Disponível:   8
```

---

## RF-VEN-009 — Manter reserva após pagamento

Quando a venda passar para `Pago`, os produtos continuarão reservados até o envio.

---

# 6. Envio e baixa de estoque

## RF-VEN-010 — Realizar baixa física no envio

Quando o pedido passar para `Enviado`:

```text
Reserva é encerrada
+
Estoque físico é reduzido
```

---

## RF-VEN-011 — Registrar movimentação

A saída deverá gerar movimentação no histórico de estoque associada à venda.

---

# 7. Cancelamento

## RF-VEN-012 — Cancelar antes do envio

Uma venda ainda não enviada poderá ser cancelada.

---

## RF-VEN-013 — Liberar estoque

Ao cancelar uma venda antes do envio, as unidades reservadas deverão retornar automaticamente ao estoque disponível.

---

## RF-VEN-014 — Não apagar venda cancelada

A venda deverá permanecer no histórico com status `Cancelado`.

---

# 8. Devolução

## RF-VEN-015 — Tratar retorno após envio como devolução

Depois que um produto tiver sido enviado, o retorno não deverá ser tratado como simples cancelamento.

Deverá ser considerado uma devolução.

---

## RF-VEN-016 — Aguardar recebimento físico

O produto devolvido somente poderá retornar ao estoque depois de ser recebido e conferido fisicamente.

---

## RF-VEN-017 — Classificar retorno

Depois da conferência, o produto poderá retornar como:

```text
Disponível

ou

Defeituoso
```

---

# 9. Valores da venda

## RF-VEN-018 — Preservar preço vendido

O preço utilizado na venda deverá permanecer registrado historicamente.

Alterações futuras no preço do produto não poderão alterar vendas anteriores.

---

## RF-VEN-019 — Registrar desconto

O sistema deverá permitir registrar desconto na venda.

Exemplo:

```text
Subtotal: R$ 119,80
Desconto: R$ 10,00
Total:    R$ 109,80
```

---

## RF-VEN-020 — Registrar frete

O sistema deverá permitir registrar de maneira simples:

```text
Frete cobrado do cliente
Frete pago pela loja
```

---

## RF-VEN-021 — Registrar taxas do marketplace

O sistema deverá permitir informar taxas ou comissões cobradas pelo marketplace.

Exemplo:

```text
Venda:        R$ 59,90
Taxa Shopee:  R$ 9,00
```

---

## RF-VEN-022 — Calcular valor líquido

O sistema deverá permitir determinar quanto efetivamente restou da venda após descontos, taxas e custos comerciais aplicáveis.

Exemplo:

```text
Venda:             R$ 59,90
Taxa marketplace: -R$ 9,00

Líquido:            R$ 50,90
```

A composição financeira definitiva será consolidada no módulo Financeiro.

---

# 10. Custo histórico

## RF-VEN-023 — Preservar custo relacionado à venda

O sistema deverá preservar as informações de custo necessárias para que uma venda antiga continue apresentando resultado financeiro correto.

Alterações futuras nos custos dos produtos não deverão modificar resultados históricos.

---

## Ponto em aberto

Foi definido que **não é necessário utilizar obrigatoriamente o custo médio do estoque no momento da venda**.

Portanto, a origem exata do custo utilizado no cálculo do resultado será definida no levantamento do módulo Financeiro.

---

# 11. Visualização da venda

## RF-VEN-024 — Exibir resumo da venda

Ao consultar uma venda, o ERP deverá apresentar de forma simples:

```text
Venda #001

Canal: Shopee
Status: Enviado
Pedido: 260817ABC123

ITENS

1 × Nazareth Tour / Preta / G
R$ 59,90

FINANCEIRO

Subtotal:     R$ 59,90
Desconto:     R$ 0,00
Frete:        R$ 0,00
Taxas:       -R$ 9,00
Total venda:  R$ 59,90
Líquido:      R$ 50,90

Custo:        R$ XX,XX
Resultado:    R$ XX,XX
```

---

# 12. Histórico

## RF-VEN-025 — Consultar vendas

O sistema deverá permitir consultar vendas realizadas.

---

## RF-VEN-026 — Filtrar vendas

As vendas deverão poder ser filtradas pelo menos por:

* período;
* canal;
* status.

---

## RF-VEN-027 — Buscar por pedido externo

O usuário deverá conseguir localizar uma venda através do código do pedido da Shopee ou Mercado Livre.

---

# 13. Requisitos não funcionais

## RNF-VEN-001 — Simplicidade

Registrar uma venda manual deverá exigir poucos passos.

---

## RNF-VEN-002 — Integridade de estoque

Nenhuma venda poderá reservar quantidade superior ao estoque disponível.

---

## RNF-VEN-003 — Atomicidade

Operações que alterem venda e estoque deverão ser consistentes.

Exemplo:

```text
Marcar como Enviado
↓
baixar estoque
```

Se a baixa falhar, a mudança de status não deverá deixar o sistema inconsistente.

---

## RNF-VEN-004 — Histórico

Vendas concluídas ou canceladas deverão permanecer registradas.

---

## RNF-VEN-005 — Preservação financeira

Mudanças futuras em preços, custos ou taxas não deverão modificar valores históricos de vendas já registradas.

---

## RNF-VEN-006 — Independência dos marketplaces

O módulo deverá funcionar mesmo sem conexão automática com Shopee ou Mercado Livre.

---

## RNF-VEN-007 — Extensibilidade

O sistema deverá permitir futuramente adicionar:

* novos canais;
* importação automática de pedidos;
* sincronização de estoque;
* integração logística;
* pagamentos;
* emissão fiscal.

Sem exigir reconstrução do módulo de vendas.

---

# 14. Regras preliminares

## RN-VEN-001

Toda venda pendente reserva estoque.

## RN-VEN-002

Produto reservado não pode ser utilizado por outra venda.

## RN-VEN-003

Produto reservado continua fazendo parte do estoque físico.

## RN-VEN-004

Pagamento confirmado mantém a reserva.

## RN-VEN-005

A baixa física acontece quando o produto é enviado.

## RN-VEN-006

Cancelamento antes do envio libera a reserva.

## RN-VEN-007

Retorno de produto já enviado é tratado como devolução.

## RN-VEN-008

Produto devolvido somente retorna ao estoque após recebimento e conferência física.

## RN-VEN-009

Produto devolvido poderá retornar como disponível ou defeituoso.

## RN-VEN-010

Uma venda pode conter vários produtos.

## RN-VEN-011

Venda não exige cadastro completo do cliente.

## RN-VEN-012

Preço histórico da venda não deve mudar posteriormente.

## RN-VEN-013

Taxas e descontos devem permanecer registrados historicamente.

## RN-VEN-014

Venda cancelada não deve ser excluída.

---

# 15. Fora do escopo do MVP

Não serão tratados inicialmente:

* integração automática Shopee;
* integração automática Mercado Livre;
* checkout próprio;
* gateways de pagamento;
* múltiplas formas de pagamento;
* split de pagamento;
* cupons complexos;
* promoções automáticas;
* logística integrada;
* rastreamento de entrega;
* emissão fiscal;
* CRM;
* cadastro completo de clientes;
* cálculo automático das taxas dos marketplaces.

---

# 16. Estrutura conceitual

```text
Venda
 │
 ├── Canal
 ├── Pedido externo
 ├── Status
 │
 ├── Itens
 │    ├── Produto
 │    ├── Quantidade
 │    └── Preço vendido
 │
 ├── Desconto
 ├── Frete
 ├── Taxas
 ├── Total
 └── Resultado financeiro
```

---

# 17. Critério de conclusão

O módulo deverá responder facilmente:

```text
O que foi vendido?

Quanto foi vendido?

Por qual marketplace?

Qual pedido originou a venda?

Quanto foi cobrado?

Quanto houve de desconto?

Quanto foi gasto com frete?

Quanto o marketplace cobrou?

Quanto efetivamente ficou para a loja?

O pedido está pendente, pago, enviado,
concluído ou cancelado?

O estoque está reservado ou já saiu?

O produto foi devolvido?
```
