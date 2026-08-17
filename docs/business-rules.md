# ERP Zé do Rock — Regras de Negócio Consolidadas

**Versão:** 0.1  
**Status:** Consolidação inicial  
**Base:** Descoberta inicial + Catálogo e Produtos + Estoque + Produção + Vendas + Financeiro

---

# 1. Objetivo deste documento

Este documento é a fonte de verdade inicial para as regras de negócio do MVP do ERP Zé do Rock.

Ele consolida as decisões já tomadas e elimina duplicações ou conflitos entre os documentos de requisitos.

O MVP tem como objetivo centralizar a operação interna da loja, principalmente:

- catálogo e produtos;
- estoque;
- produção;
- vendas;
- financeiro.

As integrações automáticas com Shopee e Mercado Livre ficam para evolução futura. No MVP, as vendas serão registradas manualmente.

---

# 2. Princípios gerais

## RN-GER-001 — Histórico deve ser preservado

Registros que já tenham participado de operações históricas não poderão ser simplesmente apagados quando isso comprometer a rastreabilidade.

Isso se aplica especialmente a:

- produtos e variações;
- movimentações de estoque;
- produções;
- vendas;
- movimentações financeiras.

Correções deverão ocorrer por inativação, estorno, ajuste ou operação compensatória, conforme o domínio.

## RN-GER-002 — Operações críticas devem ser atômicas

Uma operação que afete mais de um domínio deverá ser concluída integralmente ou não produzir efeito algum.

Exemplo:

```text
Concluir produção
↓
consumir camiseta lisa
+
registrar perda
+
adicionar produto pronto
+
registrar custo
```

Não poderá existir resultado parcialmente aplicado.

## RN-GER-003 — Dados históricos não devem ser recalculados com valores atuais

Alterações posteriores em preço, custo, fornecedor ou cadastro não poderão alterar o resultado de operações já concluídas.

## RN-GER-004 — O MVP deve funcionar sem marketplaces conectados

Shopee e Mercado Livre serão canais identificados pelo ERP, mas o funcionamento de catálogo, estoque, produção, vendas e financeiro não dependerá de APIs externas.

---

# 3. Catálogo e produtos

## RN-CAT-001 — Produto e variação são conceitos diferentes

O produto representa o item comercial geral.

A variação representa a unidade comercial efetivamente controlada no estoque.

Uma variação poderá ser diferenciada por atributos como:

- cor;
- tamanho;
- modelo;
- estilo.

## RN-CAT-002 — Categoria não deve ser limitada a bandas

O catálogo deverá aceitar diferentes categorias, inicialmente incluindo:

- Rock;
- Anime.

O sistema não deverá assumir que todo produto pertence a uma banda.

## RN-CAT-003 — Tema é independente da categoria

Um produto poderá possuir um tema associado.

Exemplos:

```text
Categoria: Rock
Tema: Nazareth
```

```text
Categoria: Anime
Tema: Dragon Ball
```

Novos tipos de tema poderão ser adicionados futuramente.

## RN-CAT-004 — Estilo pode diferenciar uma variação

Os estilos iniciais serão:

- Loja;
- Tour.

Quando Loja e Tour representarem produtos físicos diferentes, deverão ser variações distintas.

## RN-CAT-005 — Cada variação comercial deve possuir SKU único

Nenhuma variação comercial poderá compartilhar o mesmo SKU com outra variação.

O padrão textual definitivo do SKU será definido posteriormente.

## RN-CAT-006 — Preço da variação prevalece sobre o preço padrão

Um produto poderá possuir preço padrão.

Uma variação poderá possuir preço específico.

Quando houver preço específico na variação, ele prevalecerá sobre o preço padrão do produto.

## RN-CAT-007 — Produtos utilizados historicamente não devem ser apagados

Produto ou variação que já tenha participado de compra, produção, estoque ou venda deverá ser preservado no histórico.

O fluxo normal para retirar um produto de uso será a inativação.

## RN-CAT-008 — Camiseta lisa não é produto vendável no MVP

A camiseta lisa será tratada como item de produção e não poderá ser vendida diretamente no MVP.

## RN-CAT-009 — Camiseta lisa deve ser identificável por suas características relevantes

A camiseta lisa deverá poder ser diferenciada por, pelo menos:

- tecido;
- fornecedor;
- custo;
- cor;
- tamanho;
- modelo.

A cor é considerada necessária porque camisetas de cores diferentes não podem compartilhar o mesmo saldo de estoque.

## RN-CAT-010 — O mesmo produto final pode possuir origens diferentes

Uma mesma variação comercial poderá possuir unidades:

- produzidas internamente;
- compradas prontas.

Para venda, elas poderão compor o mesmo produto comercial, mesmo tendo custos de origem diferentes.

## RN-CAT-011 — Estampas existem independentemente do produto final

Uma estampa poderá ser cadastrada e relacionada a diversas variações.

Um produto poderá possuir estampa frontal, traseira ou ambas.

---

# 4. Estoque

## RN-EST-001 — O estoque será controlado por variação

Cada variação deverá possuir seu próprio controle de quantidade.

Exemplo:

```text
Nazareth / Tour / Tradicional / Preta / G
```

é um saldo diferente de:

```text
Nazareth / Tour / Tradicional / Preta / M
```

## RN-EST-002 — O estoque possui quatro visões principais

O MVP deverá distinguir:

- físico;
- reservado;
- disponível;
- defeituoso.

Conceitualmente:

```text
Disponível = Físico - Reservado - Defeituoso
```

## RN-EST-003 — Estoque reservado continua fisicamente existente

Uma unidade reservada continua no estoque físico, porém não poderá ser utilizada por outra venda.

## RN-EST-004 — Estoque defeituoso não é vendável

Uma unidade classificada como defeituosa continua fisicamente existente, mas não integra o estoque disponível.

## RN-EST-005 — Estoque negativo é proibido

Nenhuma operação poderá resultar em estoque negativo, inclusive operações administrativas.

## RN-EST-006 — Toda alteração de estoque deve ser rastreável

Alterações de quantidade não deverão ocorrer silenciosamente.

Entradas, saídas, reservas, liberações, perdas, defeitos e ajustes deverão gerar histórico de movimentação.

## RN-EST-007 — Movimentações históricas não devem ser apagadas

Uma movimentação incorreta deverá ser corrigida por nova movimentação compensatória ou ajuste apropriado.

## RN-EST-008 — Saída manual exige motivo

Operações manuais de saída deverão informar um motivo.

Exemplos:

- perda;
- extravio;
- uso próprio;
- teste de estampa;
- ajuste.

## RN-EST-009 — Ajuste manual é excepcional

Os fluxos normais deverão gerar movimentações automaticamente:

```text
Recebimento → entrada
Produção → consumo + entrada
Venda → reserva + saída
Devolução → entrada
```

Ajuste manual deverá ser usado apenas para correção.

## RN-EST-010 — Defeito, perda e extravio não são equivalentes

- **Defeito:** a peça continua existindo fisicamente, mas não está vendável.
- **Perda:** a peça deixou de gerar produto vendável durante a operação.
- **Extravio:** a peça não está mais fisicamente disponível.

## RN-EST-011 — Uma peça defeituosa pode mudar de destino

Uma peça defeituosa poderá posteriormente:

- voltar ao estoque disponível;
- ser utilizada em teste;
- ser descartada.

Cada mudança deverá gerar a movimentação correspondente.

## RN-EST-012 — Teste de estampa retira a peça do estoque vendável

Uma camiseta utilizada definitivamente em teste não poderá continuar como disponível para venda.

## RN-EST-013 — No MVP, o controle quantitativo será de camisetas

Tintas, emulsões, químicos e outros consumíveis não terão saldo quantitativo individual no estoque inicial.

## RN-EST-014 — O estoque trabalhará inicialmente com um único local

Não haverá controle de depósito, estante, prateleira ou caixa no MVP.

## RN-EST-015 — O método de avaliação de estoque será custo médio ponderado

Quando novas unidades entrarem com custo diferente, o valor médio do estoque deverá ser atualizado.

Exemplo:

```text
10 × R$ 12 = R$ 120
10 × R$ 15 = R$ 150

20 unidades = R$ 270
Custo médio = R$ 13,50
```

## RN-EST-016 — Não haverá rastreamento por lote no MVP

O ERP não precisará identificar qual lote específico originou a unidade vendida.

## RN-EST-017 — Reposição será baseada em estoque mínimo

O sistema deverá permitir identificar itens abaixo de um estoque mínimo definido e sugerir necessidade de reposição.

## RN-EST-018 — Conferência física será simples e parcial

O MVP não terá um módulo complexo de inventário.

Deverá ser possível conferir parcialmente categoria, tema, produto ou variação e gerar um ajuste quando o saldo físico divergir do sistema.

---

# 5. Recebimento de compras

Como o levantamento detalhado de Compras ficou para depois, estas são as regras mínimas já estabelecidas.

## RN-COMP-001 — Registrar compra não altera estoque

Uma compra somente aumentará o estoque quando a mercadoria for recebida fisicamente.

## RN-COMP-002 — Recebimento pode ser parcial

Exemplo:

```text
Comprado: 30
Recebido: 28
Pendente: 2
```

Somente as 28 unidades recebidas entram no estoque.

## RN-COMP-003 — Divergências de recebimento devem ser preservadas

Quantidade diferente, produto incorreto ou unidade defeituosa recebida não deverá ser escondida através de alteração silenciosa da compra.

## RN-COMP-004 — Produto comprado pronto entra diretamente como produto final

Camisetas adquiridas já estampadas não passam pelo fluxo normal de produção.

---

# 6. Produção

## RN-PROD-001 — A produção é registrada somente após conclusão física

O ERP não acompanhará planejamento ou execução da produção em tempo real no MVP.

O usuário realiza a produção fisicamente e depois registra seu resultado.

## RN-PROD-002 — Uma produção pode conter múltiplos produtos e variações

Uma mesma sessão registrada poderá incluir diferentes camisetas produzidas.

## RN-PROD-003 — Somente produtos efetivamente concluídos entram no estoque vendável

Tentativas que falharam não poderão aumentar o estoque de produto pronto.

## RN-PROD-004 — A matéria-prima é consumida no registro da produção

Ao registrar uma produção concluída, as camisetas lisas utilizadas deverão ser retiradas do estoque.

## RN-PROD-005 — Produção não pode consumir estoque inexistente

O registro será bloqueado quando a quantidade necessária de camisetas lisas for superior à quantidade disponível.

## RN-PROD-006 — O usuário escolhe a camiseta lisa efetivamente utilizada

Produtos equivalentes poderão utilizar camisetas lisas de fornecedores diferentes, desde que o usuário informe qual matéria-prima foi utilizada.

## RN-PROD-007 — Não haverá ficha técnica obrigatória no MVP

O ERP não precisará possuir uma receita automática de materiais para cada produto.

A matéria-prima será informada durante o registro da produção.

## RN-PROD-008 — Estampas utilizadas devem ser identificáveis

O registro deverá permitir relacionar as estampas utilizadas aos produtos produzidos, sem controlar cada etapa de impressão.

## RN-PROD-009 — Falha de produção deve ser contabilizada como perda

Uma camiseta consumida que não resulte em produto vendável deverá participar das perdas da produção.

Se a peça ainda existir fisicamente e for mantida para testes ou possível recuperação, ela deverá ser direcionada ao estoque defeituoso; se for descartada, deixará o estoque físico.

Assim, a perda produtiva e a existência física da peça permanecem coerentes.

## RN-PROD-010 — Registro de produção deve ser atômico

O sistema deverá concluir conjuntamente:

- consumo da camiseta lisa;
- registro de perdas;
- entrada de produtos prontos;
- registro dos custos aplicáveis.

## RN-PROD-011 — Custo de produção considera camiseta e custos produtivos aplicáveis

O custo do produto produzido será formado pela camiseta lisa utilizada e pelos custos de produção registrados para aquela fabricação.

## RN-PROD-012 — Alguns custos ficam fora do custo unitário no MVP

Não serão incorporados inicialmente ao custo unitário:

- mão de obra própria;
- energia elétrica;
- depreciação de equipamentos.

## RN-PROD-013 — Preparação de tela pode ser rateada

Quando houver custo de preparação de tela atribuído à produção, esse valor poderá ser distribuído entre as camisetas relacionadas.

Não haverá controle de quantidade de usos ou vida útil da tela.

## RN-PROD-014 — Produto comprado pronto não passa pela produção

Produtos adquiridos já acabados entram pelo recebimento de compras.

## RN-PROD-015 — Somente produto pronto pode ser vendido no MVP

A existência de camisetas lisas disponíveis não cria estoque comercial.

Exemplo:

```text
Produto pronto: 0
Camisetas lisas: 20

Disponível para venda: 0
```

## RN-PROD-016 — Produção concluída não pode ser excluída ou reescrita

Correções deverão utilizar operação compensatória apropriada.

---

# 7. Vendas

## RN-VEN-001 — Os canais iniciais são Shopee e Mercado Livre

As vendas serão registradas manualmente no MVP.

## RN-VEN-002 — Uma venda pode possuir vários itens

Cada item deverá manter sua variação, quantidade e preço histórico.

## RN-VEN-003 — Cadastro completo de cliente não é obrigatório

O ERP não dependerá de CRM para registrar uma venda.

O identificador externo do pedido deverá ser armazenável.

## RN-VEN-004 — O fluxo principal de status será controlado

Fluxo normal:

```text
Pendente → Pago → Enviado → Concluído
```

Antes do envio:

```text
Pendente/Pago → Cancelado
```

Depois do envio, retorno de mercadoria será tratado como devolução, e não como simples cancelamento.

## RN-VEN-005 — Venda pendente reserva estoque imediatamente

A criação da venda pendente deverá reservar a quantidade necessária.

Se não houver estoque disponível suficiente, a venda não poderá ser registrada com a reserva completa.

## RN-VEN-006 — Pagamento mantém a reserva

Alterar o pedido para Pago não reduz o estoque físico.

As unidades continuam reservadas até o envio.

## RN-VEN-007 — Baixa física ocorre no envio

Quando a venda passa para Enviado:

```text
reservado diminui
+
físico diminui
```

A saída deverá ficar vinculada à venda.

## RN-VEN-008 — Cancelamento antes do envio libera a reserva

A unidade deverá retornar ao estoque disponível automaticamente.

A venda cancelada permanece no histórico.

## RN-VEN-009 — Reserva sem pagamento deve ser liberada

Quando o pagamento falhar, for cancelado ou a reserva expirar de acordo com a regra futura do canal, a quantidade deverá retornar ao disponível.

O prazo exato de expiração não será definido nesta versão.

## RN-VEN-010 — Devolução só altera estoque após recebimento físico

Produto enviado que retornar somente será reintegrado quando for recebido e conferido.

## RN-VEN-011 — Produto devolvido pode voltar como disponível ou defeituoso

A classificação deverá ocorrer durante a conferência do retorno.

## RN-VEN-012 — Valores históricos da venda devem ser preservados

Devem permanecer registrados, quando aplicáveis:

- preço vendido;
- desconto;
- frete;
- taxas de marketplace;
- valor total;
- valor líquido;
- custo reconhecido da mercadoria.

Alterações futuras não poderão recalcular a venda antiga.

---

# 8. Custo da mercadoria vendida

## RN-CUST-001 — O estoque usa custo médio, mas a venda preserva um custo histórico

O estoque utilizará custo médio ponderado para avaliação.

Na baixa física da venda, o sistema deverá capturar o custo unitário reconhecido naquele momento e armazená-lo historicamente na venda.

Esse valor não será recalculado depois.

## RN-CUST-002 — Custo histórico deve permanecer congelado

Uma entrada futura mais cara ou mais barata não poderá alterar o resultado de vendas anteriores.

## RN-CUST-003 — Não haverá FIFO ou rastreamento por lote no MVP

O cálculo não dependerá de identificar fisicamente qual unidade específica foi vendida.

---

# 9. Financeiro

## RN-FIN-001 — Venda e recebimento são eventos diferentes

Uma venda registrada gera resultado comercial e valor a receber, mas não significa que o dinheiro já esteja disponível na conta da empresa.

## RN-FIN-002 — Valores de marketplace ficam a receber até o repasse

Shopee e Mercado Livre deverão possuir valores a receber separados das contas com dinheiro já disponível.

## RN-FIN-003 — Um repasse pode liquidar várias vendas

Um único recebimento do marketplace poderá estar associado a várias vendas.

## RN-FIN-004 — Recebimento move valor para uma conta disponível

Quando o repasse for confirmado, os valores correspondentes deixam de estar a receber e passam para a conta financeira que efetivamente recebeu o dinheiro.

## RN-FIN-005 — Despesas comuns são registradas quando pagas

O MVP não terá contas a pagar completas.

Uma despesa comum entra no financeiro quando o pagamento efetivamente ocorrer.

## RN-FIN-006 — Compras pagas reduzem caixa e aumentam estoque

O pagamento de camisetas reduz o saldo financeiro disponível.

Quando recebidas, as mercadorias passam a compor o estoque.

O mesmo custo não poderá ser descontado duas vezes do resultado.

## RN-FIN-007 — Compra de estoque não é duplicada como despesa do resultado

O valor da compra representa saída de caixa e aquisição de estoque.

O custo afeta o resultado conforme os produtos forem vendidos através do custo das mercadorias vendidas.

## RN-FIN-008 — Aporte não é faturamento nem lucro

Dinheiro colocado por um sócio:

- aumenta o caixa;
- deve identificar o aportador;
- não aumenta faturamento;
- não representa lucro.

## RN-FIN-009 — Retirada de sócio não é despesa operacional

A retirada reduz o dinheiro disponível, mas deverá ser apresentada separadamente das despesas normais da operação.

## RN-FIN-010 — Transferência entre contas não é receita nem despesa

Exemplo:

```text
Conta bancária → Reserva financeira
```

O patrimônio financeiro permanece na empresa; apenas muda de localização.

## RN-FIN-011 — Reserva financeira continua pertencendo à empresa

Dinheiro separado como reserva de emergência deverá continuar aparecendo no saldo patrimonial consolidado.

## RN-FIN-012 — Investimento operacional representa saída de caixa

Compra de equipamentos, infraestrutura ou outros investimentos reduz o dinheiro disponível.

No MVP, esses gastos poderão ser apresentados separadamente como investimentos/despesas gerenciais do período e não serão incorporados ao custo unitário das camisetas.

## RN-FIN-013 — O resultado bruto das vendas será gerencial

Conceitualmente:

```text
Faturamento
- descontos
- taxas de marketplace
- frete pago pela loja
- custo dos produtos vendidos
= resultado bruto das vendas
```

## RN-FIN-014 — O resultado líquido será gerencial

Conceitualmente:

```text
Resultado bruto
- despesas do período
- investimentos classificados para o resultado gerencial do MVP
= resultado líquido gerencial
```

Aportes e retiradas de sócios não devem ser confundidos com receita ou despesa operacional.

Este indicador é gerencial e não substitui lucro contábil ou fiscal.

## RN-FIN-015 — Impostos serão registrados manualmente como saída

No MVP, tributos como DAS serão registrados como despesa paga, sem cálculo tributário automático.

## RN-FIN-016 — Movimentação financeira confirmada não deve ser apagada

Correções deverão utilizar estorno ou movimentação compensatória.

---

# 10. Relações entre os módulos

## RN-INT-001 — Recebimento de compra alimenta estoque

```text
Compra
↓
Recebimento físico
↓
Entrada em estoque
↓
Atualização de custo médio
```

## RN-INT-002 — Produção transforma estoque

```text
Camiseta lisa
↓
Produção concluída registrada
↓
- matéria-prima
- perdas aplicáveis
+ produto pronto
```

## RN-INT-003 — Venda compromete e depois retira estoque

```text
Pendente
↓
Reserva
↓
Pago
↓
Mantém reserva
↓
Enviado
↓
Baixa física
```

## RN-INT-004 — Cancelamento anterior ao envio não gera saída física

Apenas a reserva é liberada.

## RN-INT-005 — Devolução pode gerar nova entrada física

A entrada somente ocorre depois do recebimento e da classificação da peça.

## RN-INT-006 — Venda gera valor a receber, não caixa imediato

```text
Venda
↓
Marketplace a receber
↓
Repasse
↓
Conta financeira
```

## RN-INT-007 — Eventos integrados não devem ser duplicados manualmente

Quando uma compra, produção ou venda gerar automaticamente uma movimentação de estoque ou financeira, o usuário não deverá precisar criar outra movimentação equivalente manualmente.

---

# 11. Decisões consolidadas após revisão dos requisitos

Durante a consolidação, alguns pontos dos documentos anteriores precisavam de uma interpretação única.

## DC-001 — Objetivo do MVP

A centralização automática dos marketplaces continua sendo um objetivo futuro.

O objetivo imediato do MVP será centralizar a **gestão interna** da operação. Shopee e Mercado Livre serão registrados como canais manuais inicialmente.

## DC-002 — Cor da camiseta lisa

A cor passa a ser considerada atributo necessário da camiseta lisa, pois interfere diretamente na produção e no saldo de estoque.

## DC-003 — Inventário

Não será desenvolvido um módulo complexo de inventário no MVP.

Será mantida apenas uma conferência parcial simples que poderá gerar ajuste de estoque.

## DC-004 — Perda de produção mantida fisicamente

Uma falha pode ser classificada como perda produtiva para os indicadores. Porém, se a camiseta ainda existir fisicamente e for mantida para teste ou recuperação, deverá permanecer representada como peça defeituosa até seu destino final.

## DC-005 — Custo médio e custo da venda

O estoque trabalhará com custo médio ponderado.

No momento da baixa física de uma venda, o custo reconhecido será congelado no item vendido, evitando recálculo histórico.

## DC-006 — Investimentos e resultado

O ERP terá foco gerencial, não contábil.

Investimentos como equipamentos reduzem caixa e poderão reduzir o resultado gerencial do período, mas ficarão separados das despesas operacionais comuns e não serão rateados no custo unitário das camisetas no MVP.

---

# 12. Pontos deliberadamente adiados

Os seguintes assuntos não bloqueiam a modelagem inicial e serão decididos somente quando houver necessidade real:

- padrão definitivo de geração do SKU;
- prazo automático de expiração de reservas;
- requisitos completos de compras e fornecedores;
- contas a pagar;
- emissão fiscal;
- cálculo automático de impostos;
- integração automática com Shopee;
- integração automática com Mercado Livre;
- múltiplos depósitos;
- estoque de tintas e outros consumíveis;
- rastreamento por lote;
- produção em andamento;
- ficha técnica automática;
- produção sob demanda vendável;
- CRM e cadastro completo de clientes;
- depreciação contábil de equipamentos.

---

# 13. Fluxo geral consolidado do MVP

```text
APORTE
  ↓
CAIXA
  │
  ├──────────────→ COMPRA DE CAMISETAS
  │                       ↓
  │                RECEBIMENTO FÍSICO
  │                       ↓
  │                 ESTOQUE DE LISAS
  │                       ↓
  │                    PRODUÇÃO
  │                       ↓
  │                PRODUTO PRONTO
  │                       ↓
  │                     VENDA
  │                       ↓
  │                    RESERVA
  │                       ↓
  │                  PAGAMENTO OK
  │                       ↓
  │                     ENVIO
  │                       ↓
  │                BAIXA DE ESTOQUE
  │                       ↓
  │               MARKETPLACE A RECEBER
  │                       ↓
  └─────────────────── REPASSE
                          ↓
                         CAIXA
```

Paralelamente:

```text
CAIXA
 ├── despesas
 ├── impostos
 ├── investimentos
 ├── retiradas
 └── transferências → reserva financeira
```

---

# 14. Critério para avançar

Com estas regras consolidadas, o projeto já possui informação suficiente para seguir para a próxima etapa sem precisar definir todos os módulos futuros.

A próxima etapa deverá ser a **definição formal do MVP**, transformando estas regras em um escopo fechado para a primeira versão.

Depois:

```text
Regras de negócio consolidadas
↓
Definição formal do MVP
↓
Fluxos principais do MVP
↓
Modelagem de domínio
↓
Modelagem do banco de dados
↓
Arquitetura
↓
Planejamento de desenvolvimento
↓
Implementação
```
