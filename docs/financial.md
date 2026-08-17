# ERP Zé do Rock — Requisitos Financeiros

**Versão:** 0.1
**Status:** Levantamento inicial concluído
**Módulo:** Financeiro

---

# 1. Objetivo

O módulo Financeiro deverá permitir compreender de forma simples:

* quanto dinheiro a empresa possui;
* onde esse dinheiro está;
* quanto foi vendido;
* quanto já foi recebido;
* quanto ainda será recebido;
* quanto foi gasto;
* quanto foi investido;
* quanto foi aportado pelos sócios;
* quanto foi retirado;
* qual foi o resultado bruto;
* qual foi o resultado líquido.

O módulo terá foco **gerencial**, não contábil/fiscal.

---

# 2. Contas financeiras

## RF-FIN-001 — Controlar contas separadamente

O ERP deverá permitir separar onde os valores estão.

Exemplos:

```text
Conta bancária
Dinheiro
Shopee a receber
Mercado Livre a receber
Reserva financeira
```

---

## RF-FIN-002 — Exibir saldo por conta

Cada conta deverá possuir seu próprio saldo.

---

## RF-FIN-003 — Exibir saldo consolidado

O sistema também deverá permitir visualizar o total financeiro consolidado da empresa.

---

# 3. Venda não é recebimento

## RF-FIN-004 — Separar venda de recebimento

Registrar uma venda não significa que o dinheiro entrou no caixa.

Exemplo:

```text
Venda Shopee
R$ 100,00
      ↓
Venda registrada

Shopee ainda não repassou
      ↓
R$ 100,00 não entra na conta bancária
```

---

## RF-FIN-005 — Registrar valores a receber

Vendas ainda não repassadas deverão compor os valores a receber.

---

## RF-FIN-006 — Registrar recebimento

Quando Shopee ou Mercado Livre realizar o pagamento, o ERP deverá registrar o recebimento.

---

## RF-FIN-007 — Registrar data do recebimento

Todo recebimento deverá possuir uma data.

---

# 4. Repasses dos marketplaces

## RF-FIN-008 — Registrar repasse

O sistema deverá permitir registrar repasses da Shopee e Mercado Livre.

Exemplo:

```text
Shopee

Valor das vendas: R$ 1.000
Taxas:            R$   160
Repasse:          R$   840
```

---

## RF-FIN-009 — Agrupar várias vendas

Um único repasse poderá estar relacionado a várias vendas.

Exemplo:

```text
Repasse Shopee #15

Venda #101
Venda #102
Venda #103
Venda #104

Total recebido:
R$ 840,00
```

---

## RF-FIN-010 — Baixar valores a receber

Quando o repasse for confirmado, os valores correspondentes deverão deixar de aparecer como pendentes de recebimento.

---

# 5. Despesas

## RF-FIN-011 — Registrar despesas

O usuário deverá poder cadastrar despesas manualmente.

---

## RF-FIN-012 — Categorizar despesas

Categorias iniciais:

```text
Produção
Embalagem
Frete
Marketing
Equipamentos
Impostos
Serviços
Outros
```

Novas categorias poderão ser criadas futuramente.

---

## RF-FIN-013 — Registrar somente despesas pagas

No MVP, o ERP não precisará funcionar como sistema de contas a pagar.

A despesa será registrada quando o pagamento efetivamente acontecer.

---

## RF-FIN-014 — Registrar informações básicas

Uma despesa deverá possuir pelo menos:

```text
Valor
Data
Categoria
Descrição
```

e poderá possuir observação opcional.

---

# 6. Compras de estoque

Aqui existe uma distinção importante.

## RF-FIN-015 — Integrar compras ao Financeiro

Compras registradas no módulo correspondente deverão alimentar automaticamente o Financeiro quando forem pagas.

Não deverá ser necessário cadastrar a mesma saída novamente.

---

## RF-FIN-016 — Registrar saída de caixa da compra

O pagamento de mercadoria deverá diminuir o dinheiro disponível.

Exemplo:

```text
Conta bancária: R$ 3.000

Compra de camisetas:
R$ 500

Novo saldo:
R$ 2.500
```

---

## RN-FIN-001 — Compra de estoque não deve ser contada duas vezes como prejuízo

A compra de mercadoria representa uma **saída de caixa**, mas o mesmo valor não deverá ser novamente tratado como despesa operacional e como custo da mercadoria vendida.

Conceitualmente:

```text
R$ 500 saem do banco
        ↓
R$ 500 passam a existir como estoque
```

Depois, quando a mercadoria for vendida:

```text
parte daquele estoque
        ↓
vira custo da mercadoria vendida
```

Isso evita duplicar custos e apresentar lucro incorreto.

---

# 7. Produção

## RF-FIN-017 — Integrar custos de produção

Custos registrados no módulo de Produção deverão alimentar automaticamente as informações financeiras e o custo dos produtos produzidos.

---

## RF-FIN-018 — Não duplicar custo de produção

Um custo incorporado ao produto não deverá ser novamente descontado indevidamente do resultado quando a camiseta for vendida.

---

# 8. Aportes dos sócios

Precisamos separar **aporte** de **investimento realizado pela empresa**.

## RF-FIN-019 — Registrar aporte

O sistema deverá permitir registrar dinheiro novo colocado na empresa por um sócio.

Exemplo:

```text
Pai aporta R$ 2.000

Caixa da empresa:
+ R$ 2.000
```

---

## RF-FIN-020 — Aporte não é faturamento

Aporte:

```text
aumenta o caixa
```

mas:

```text
não aumenta faturamento
não aumenta receita de vendas
não representa lucro
```

---

## RF-FIN-021 — Identificar aportador

O sistema deverá permitir registrar:

```text
Pessoa responsável
Valor
Data
```

---

# 9. Investimentos realizados pela empresa

O termo "investimento" terá significado diferente de aporte.

Exemplo:

```text
Comprar impressora
Comprar equipamento
Comprar estrutura
Investir em infraestrutura
```

## RF-FIN-022 — Registrar investimento como saída financeira

Quando a empresa utilizar dinheiro para fazer um investimento, haverá uma saída de caixa.

Exemplo:

```text
Saldo: R$ 5.000

Impressora:
R$ 1.500

Disponível depois:
R$ 3.500
```

Isso atende à regra operacional:

> Investir dinheiro significa deixar de tê-lo disponível no caixa.

---

# 10. Reserva financeira

Existe uma exceção importante.

Se a empresa mover dinheiro para uma aplicação ou reserva de emergência:

```text
Conta bancária
- R$ 2.000

Reserva financeira
+ R$ 2.000
```

o patrimônio financeiro continua existindo.

## RF-FIN-023 — Transferir dinheiro entre contas

O ERP deverá permitir transferências financeiras entre contas.

---

## RN-FIN-002 — Transferência não é despesa

Mover dinheiro:

```text
Banco
→ Reserva de emergência
```

não deverá ser tratado como gasto.

O dinheiro apenas mudou de lugar.

---

# 11. Retirada de sócios

## RF-FIN-024 — Registrar retirada

O sistema deverá permitir registrar retiradas realizadas pelos sócios.

---

## RF-FIN-025 — Separar retirada de despesa operacional

Retirada deverá possuir classificação própria.

Exemplo:

```text
Retirada do sócio:
R$ 500

Saldo financeiro:
- R$ 500
```

Não deverá ser confundida com:

```text
Marketing
Frete
Compra
Produção
```

---

# 12. Resultado das vendas

## RF-FIN-026 — Calcular resultado bruto

O sistema deverá permitir calcular:

```text
Faturamento
- descontos
- taxas dos marketplaces
- frete pago pela empresa
- custo dos produtos vendidos
--------------------------------
Resultado bruto das vendas
```

---

## RF-FIN-027 — Calcular resultado líquido

Posteriormente:

```text
Resultado bruto
- despesas operacionais do período
----------------------------------
Resultado líquido
```

---

# 13. Custos indiretos

## RF-FIN-028 — Separar despesas gerais do custo da camiseta

Despesas como:

```text
Marketing
Internet
Contador
Serviços
```

deverão afetar o resultado do período, sem alterar necessariamente o custo individual da camiseta.

---

# 14. Custo histórico da venda

## RF-FIN-029 — Congelar custo utilizado na venda

Quando uma camiseta for vendida, o ERP deverá preservar o custo reconhecido naquele momento.

Exemplo:

```text
Venda:
R$ 59,90

Custo no momento:
R$ 21,50
```

A venda continuará utilizando:

```text
R$ 21,50
```

mesmo que o custo atual do produto mude posteriormente.

---

## RF-FIN-030 — Não recalcular vendas antigas

Mudanças futuras em:

* custo de aquisição;
* custo de produção;
* fornecedores;
* preço;

não poderão alterar resultados históricos das vendas anteriores.

---

# 15. Impostos

## RF-FIN-031 — Registrar impostos como saída

No MVP, impostos serão registrados manualmente.

Exemplo:

```text
DAS Simples Nacional
R$ 250

Categoria:
Impostos
```

---

## RF-FIN-032 — Não calcular tributos automaticamente

O ERP não fará inicialmente:

* cálculo do Simples Nacional;
* apuração fiscal;
* emissão tributária;
* substituição da contabilidade.

---

# 16. Dashboard financeiro

## RF-FIN-033 — Exibir indicadores principais

O painel deverá apresentar:

```text
Saldo atual

Faturamento
Valor recebido
Valor a receber

Despesas
Aportes

Resultado bruto
Resultado líquido

Valor em estoque

Vendas Shopee
Vendas Mercado Livre
```

---

## RF-FIN-034 — Filtrar por período

O usuário deverá conseguir consultar:

```text
Hoje
Este mês
Últimos 30 dias
Este ano
Período personalizado
```

---

# 17. Histórico financeiro

## RF-FIN-035 — Preservar movimentações

Movimentações financeiras confirmadas não poderão ser simplesmente apagadas.

---

## RF-FIN-036 — Corrigir através de estorno

Quando houver erro:

```text
Movimentação original
        ↓
Estorno
        ↓
Nova movimentação correta
```

---

## RF-FIN-037 — Permitir observação

Movimentações financeiras poderão possuir observação opcional.

---

# 18. Requisitos não funcionais

## RNF-FIN-001 — Simplicidade

O módulo financeiro deverá priorizar informações gerenciais simples e compreensíveis.

---

## RNF-FIN-002 — Consistência

Toda movimentação que alterar um saldo deverá produzir resultado consistente nas contas envolvidas.

---

## RNF-FIN-003 — Rastreabilidade

Deverá ser possível descobrir a origem das principais movimentações.

Exemplo:

```text
Recebimento
→ Repasse Shopee
→ Venda #104
```

ou:

```text
Saída
→ Compra #32
```

---

## RNF-FIN-004 — Histórico imutável

Movimentações confirmadas deverão ser preservadas.

---

## RNF-FIN-005 — Integração entre módulos

Sempre que possível:

```text
Compra
Produção
Venda
```

deverão gerar suas consequências financeiras automaticamente.

---

## RNF-FIN-006 — Evitar duplicidade

Uma mesma operação não deverá gerar dois registros financeiros equivalentes por erro de integração ou ação do usuário.

---

## RNF-FIN-007 — Segurança

Somente usuários autorizados deverão acessar ou registrar movimentações financeiras.

---

## RNF-FIN-008 — Extensibilidade

A arquitetura deverá permitir futuramente:

* contas a pagar;
* contas a receber avançadas;
* conciliação bancária;
* integração bancária;
* integração automática com marketplaces;
* relatórios contábeis;
* fluxo de caixa projetado;
* aplicações financeiras;
* múltiplos sócios;
* distribuição de lucros.

---

# 19. Regras preliminares

## RN-FIN-003

Venda e recebimento são eventos diferentes.

## RN-FIN-004

Venda ainda não repassada deverá aparecer como valor a receber.

## RN-FIN-005

Um repasse poderá liquidar várias vendas.

## RN-FIN-006

Despesa comum será registrada somente após pagamento.

## RN-FIN-007

Aporte aumenta caixa, mas não é faturamento nem lucro.

## RN-FIN-008

Retirada de sócio reduz caixa, mas não é despesa operacional comum.

## RN-FIN-009

Transferência entre contas não representa receita nem despesa.

## RN-FIN-010

Dinheiro enviado para reserva financeira continua sendo patrimônio da empresa.

## RN-FIN-011

Investimento realizado pela empresa representa saída de caixa.

## RN-FIN-012

Compra de estoque diminui caixa, mas seu custo não deverá ser duplicado no cálculo do resultado.

## RN-FIN-013

O custo dos produtos vendidos deverá permanecer congelado historicamente.

## RN-FIN-014

Alterações atuais não poderão modificar resultados financeiros antigos.

## RN-FIN-015

Movimentações confirmadas não serão excluídas.

## RN-FIN-016

Correções deverão utilizar estorno ou movimentação compensatória.

---

# 20. Fluxo simplificado

```text
                        EMPRESA
                           │
          ┌────────────────┼─────────────────┐
          │                │                 │
          ↓                ↓                 ↓
        Vendas          Aportes          Retiradas
          │                │                 │
          ↓                ↓                 ↓
     A receber          + Caixa           - Caixa
          │
          ↓
       Repasse
          │
          ↓
       + Caixa


                       SAÍDAS
                         │
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
      Compras         Despesas       Investimentos
        │
        ↓
      Estoque


Banco ───────── transferência ─────────→ Reserva
   -                                     +

        NÃO gera receita ou despesa
```

---

# 21. Fora do escopo inicial

Não serão implementados inicialmente:

* contas a pagar;
* cobrança;
* integração bancária;
* conciliação automática;
* cálculo fiscal;
* demonstrações contábeis formais;
* depreciação automática;
* fluxo de caixa projetado;
* parcelamentos complexos;
* cartão de crédito empresarial;
* controle detalhado de aplicações;
* distribuição automática de lucros.

---

# 22. O que o Financeiro deverá responder

Ao final do MVP, o ERP deverá responder:

```text
Quanto dinheiro temos?

Onde está esse dinheiro?

Quanto vendemos?

Quanto já recebemos?

Quanto ainda temos para receber?

Quanto gastamos?

Quanto gastamos com cada categoria?

Quanto foi colocado pelos sócios?

Quanto foi retirado?

Quanto temos em estoque?

Quanto as vendas geraram de resultado?

Qual foi o resultado líquido do período?

Quanto a Shopee vendeu?

Quanto o Mercado Livre vendeu?
```
