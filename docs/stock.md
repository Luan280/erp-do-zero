# ERP Zé do Rock — Requisitos de Estoque

**Versão:** 0.1
**Status:** Levantamento inicial
**Módulo:** Estoque

---

# 1. Objetivo do módulo

O módulo de Estoque deverá manter a quantidade real de camisetas existentes na operação da Zé do Rock, permitindo controlar:

* estoque físico;
* estoque reservado;
* estoque disponível;
* estoque defeituoso;
* entradas;
* saídas;
* reservas;
* cancelamentos;
* perdas;
* extravios;
* testes de estampa;
* uso próprio;
* ajustes;
* reposição;
* movimentações históricas;
* custo médio;
* produtos abaixo do estoque mínimo.

O estoque deverá ser uma fonte confiável para os módulos de:

* Compras;
* Produção;
* Vendas;
* Financeiro;
* Relatórios;
* futuras integrações com marketplaces.

---

# 2. Estados de estoque

O ERP deverá trabalhar inicialmente com quatro quantidades principais:

```text
Estoque físico
Estoque reservado
Estoque disponível
Estoque defeituoso
```

Exemplo:

```text
Físico:      20
Reservado:    3
Defeituoso:   1
Disponível:  16
```

Conceitualmente:

```text
Disponível =
Físico
- Reservado
- Defeituoso
```

O cálculo definitivo será validado durante a modelagem do domínio.

---

# 3. Requisitos funcionais — Consulta de estoque

## RF-ESTOQUE-001 — Consultar estoque por variação

O sistema deve permitir consultar a quantidade de estoque de cada variação de produto.

Exemplo:

```text
Nazareth — No Mean City
Modelo: Tradicional
Cor: Preta
Tamanho: G
Estilo: Tour
```

---

## RF-ESTOQUE-002 — Exibir estoque físico

O sistema deve apresentar a quantidade física existente.

---

## RF-ESTOQUE-003 — Exibir estoque reservado

O sistema deve apresentar separadamente a quantidade comprometida com pedidos ainda não concluídos.

---

## RF-ESTOQUE-004 — Exibir estoque disponível

O sistema deve apresentar a quantidade efetivamente disponível para nova venda ou operação.

---

## RF-ESTOQUE-005 — Exibir estoque defeituoso

O sistema deve apresentar separadamente a quantidade de unidades classificadas como defeituosas.

---

# 4. Movimentações de estoque

## RF-MOV-001 — Registrar toda alteração de estoque

Toda alteração de quantidade deverá gerar uma movimentação.

Nenhuma quantidade deverá ser alterada silenciosamente.

---

## RF-MOV-002 — Registrar tipo da movimentação

Cada movimentação deverá possuir uma natureza.

Exemplos:

```text
Entrada por compra
Entrada por produção
Entrada por devolução
Saída por venda
Saída por defeito
Saída por perda
Saída por extravio
Saída por uso próprio
Saída por teste
Ajuste positivo
Ajuste negativo
Reserva
Liberação de reserva
```

---

## RF-MOV-003 — Registrar data e hora

Toda movimentação deverá registrar quando ocorreu.

---

## RF-MOV-004 — Registrar usuário responsável

Toda movimentação deverá registrar o usuário responsável pela operação quando houver intervenção humana.

---

## RF-MOV-005 — Permitir observação

Uma movimentação deverá aceitar uma observação livre.

---

## RF-MOV-006 — Exigir motivo para saída manual

Toda saída manual deverá possuir um motivo.

Exemplo:

```text
Quantidade: -1

Motivo:
Teste de estampa

Observação:
Teste realizado com nova tela.
```

---

## RF-MOV-007 — Consultar histórico

O sistema deverá permitir visualizar o histórico de movimentações de uma variação.

Exemplo:

```text
17/08  +10  Compra
18/08   -2  Venda
19/08   -1  Teste
20/08   -1  Defeito
22/08   +3  Compra
```

---

# 5. Entrada por compra

## RF-COMP-EST-001 — Não alterar estoque na compra

O simples registro de uma compra não deverá adicionar unidades ao estoque.

---

## RF-COMP-EST-002 — Confirmar recebimento

A entrada física deverá ocorrer somente quando o usuário confirmar que a mercadoria foi recebida.

Fluxo:

```text
Compra registrada
      ↓
Mercadoria em trânsito/aguardando
      ↓
Recebimento físico
      ↓
Entrada em estoque
```

---

## RF-COMP-EST-003 — Permitir recebimento parcial

O sistema deverá permitir que uma compra seja recebida parcialmente.

Exemplo:

```text
Comprado:  30
Recebido:  28
Pendente:   2
```

---

## RF-COMP-EST-004 — Registrar divergência no recebimento

O sistema deverá permitir identificar que a quantidade recebida foi diferente da quantidade adquirida.

---

## RF-COMP-EST-005 — Registrar produtos defeituosos no recebimento

O sistema deverá permitir receber unidades que apresentem defeitos e classificá-las separadamente.

---

# 6. Produção e estoque

## RF-PROD-EST-001 — Consumir camiseta lisa ao concluir produção

No escopo inicial, as camisetas lisas utilizadas em produção somente deverão ser consumidas do estoque quando a produção for concluída.

---

## RF-PROD-EST-002 — Não possuir estoque "em produção"

O módulo de estoque não deverá possuir inicialmente uma quantidade separada de itens classificados como "em produção".

---

## RF-PROD-EST-003 — Dar entrada no produto final

Ao concluir uma produção, o ERP deverá:

```text
reduzir estoque da camiseta lisa
+
aumentar estoque do produto final
```

A operação deverá ser tratada como uma única transação lógica.

---

# 7. Reservas

## RF-RES-001 — Reservar estoque para pedidos

O sistema deverá permitir reservar unidades para uma venda ou pedido.

---

## RF-RES-002 — Retirar unidade do disponível ao reservar

Uma unidade reservada continuará fisicamente no estoque, mas deixará de estar disponível para outra venda.

Exemplo:

```text
Físico:      10
Reservado:    2
Disponível:   8
```

---

## RF-RES-003 — Reservar antes da confirmação final do pagamento

Quando um pedido exigir reserva, a unidade poderá ser retirada temporariamente do estoque disponível antes da confirmação definitiva do pagamento.

---

## RF-RES-004 — Liberar reserva sem pagamento

Caso o pagamento não seja confirmado dentro das regras definidas para o pedido, a reserva deverá ser cancelada e a unidade deverá retornar ao estoque disponível.

---

## RF-RES-005 — Liberar reserva em cancelamento

Se uma venda for cancelada antes da conclusão da saída física, as unidades deverão retornar ao estoque disponível.

---

## RF-RES-006 — Preservar histórico da reserva

A criação e liberação de uma reserva deverão permanecer registradas no histórico.

---

# 8. Estoque negativo

## RF-NEG-001 — Proibir estoque negativo

O sistema não deverá permitir estoque negativo.

---

## RF-NEG-002 — Bloquear operação sem disponibilidade

Uma operação que exija quantidade superior ao estoque disponível deverá ser bloqueada.

Exemplo:

```text
Disponível: 2

Venda: 3

Resultado:
Operação recusada
```

---

## RF-NEG-003 — Não permitir exceção administrativa

Nem mesmo um administrador poderá forçar uma operação que resulte em estoque negativo.

---

# 9. Defeitos

## RF-DEF-001 — Classificar unidade como defeituosa

O sistema deverá permitir retirar uma unidade do estoque vendável e classificá-la como defeituosa.

---

## RF-DEF-002 — Manter estoque defeituoso separado

Unidades defeituosas deverão ser mantidas fisicamente separadas das unidades vendáveis.

---

## RF-DEF-003 — Não exigir classificação detalhada do defeito

O MVP não precisará possuir catálogo de tipos de defeito.

Uma observação poderá ser utilizada quando necessário.

---

## RF-DEF-004 — Permitir recuperação de unidade defeituosa

Uma unidade defeituosa poderá posteriormente:

* voltar ao estoque disponível;
* ser utilizada em testes;
* ser descartada.

---

## RF-DEF-005 — Calcular perda financeira por defeitos

O sistema deverá permitir calcular o impacto financeiro causado por peças defeituosas.

---

# 10. Perdas e extravios

## RF-PERDA-001 — Diferenciar defeito de perda

O ERP deverá tratar defeito e perda como conceitos distintos.

---

## RF-PERDA-002 — Diferenciar extravio

O ERP deverá permitir registrar extravio separadamente de defeito.

Exemplo:

```text
Defeito
→ unidade ainda existe fisicamente

Extravio
→ unidade não está mais disponível fisicamente
```

---

## RF-PERDA-003 — Registrar perdas através da movimentação

Perdas e extravios deverão utilizar o mecanismo padrão de movimentação do estoque.

Não será necessário criar um formulário financeiro separado contendo diversos campos específicos.

---

## RF-PERDA-004 — Calcular impacto financeiro

O sistema deverá conseguir calcular posteriormente o custo das unidades perdidas ou extraviadas utilizando as informações de custo existentes.

---

# 11. Uso próprio

## RF-USO-001 — Registrar uso próprio

O sistema deverá permitir retirar uma unidade por uso próprio.

---

## RF-USO-002 — Exigir motivo

A operação deverá possuir motivo registrado.

---

## RF-USO-003 — Preservar custo

A saída por uso próprio deverá permanecer disponível para relatórios financeiros e gerenciais.

---

# 12. Teste de estampa

## RF-TESTE-001 — Registrar consumo para teste

O ERP deverá permitir registrar que uma camiseta foi utilizada em teste de estampa.

---

## RF-TESTE-002 — Retirar unidade do estoque disponível

Uma camiseta utilizada definitivamente em teste deverá deixar o estoque disponível.

---

## RF-TESTE-003 — Preservar custo do teste

O custo da camiseta utilizada deverá poder ser considerado posteriormente nos custos de produção ou perdas operacionais.

A classificação financeira definitiva será feita no módulo Financeiro/Produção.

---

# 13. Ajustes manuais

## RF-AJUSTE-001 — Permitir ajuste excepcional

O sistema deverá possuir uma operação manual de ajuste para correções excepcionais.

---

## RF-AJUSTE-002 — Não utilizar ajuste como fluxo normal

Entradas e saídas comuns deverão ocorrer através de seus respectivos módulos.

Exemplo:

```text
Compra      → entrada
Produção    → consumo + entrada
Venda       → reserva + saída
Devolução   → entrada
```

O ajuste manual deverá ser utilizado somente para correções.

---

## RF-AJUSTE-003 — Exigir motivo

Todo ajuste manual deverá exigir motivo.

---

## RF-AJUSTE-004 — Preservar histórico

Ajustes nunca deverão apagar ou sobrescrever movimentações anteriores.

---

# 14. Inventário e conferência

## RF-INV-001 — Permitir inventário parcial

O sistema deverá permitir realizar conferências parciais de estoque.

Poderá ser conferido:

* uma categoria;
* um tema;
* um produto;
* uma variação.

---

## RF-INV-002 — Comparar sistema e quantidade física

O ERP deverá permitir comparar:

```text
Quantidade registrada
vs.
Quantidade encontrada fisicamente
```

---

## RF-INV-003 — Gerar ajuste após conferência

Caso seja identificada diferença, o sistema deverá permitir gerar uma movimentação de ajuste.

---

## RF-INV-004 — Não exigir justificativa adicional na conferência

A confirmação de diferença de inventário não precisará exigir uma justificativa textual específica.

A própria movimentação deverá permanecer registrada.

---

# 15. Estoque mínimo

## RF-MIN-001 — Definir estoque mínimo

O sistema deverá permitir definir estoque mínimo.

---

## RF-MIN-002 — Não exigir mínimo diferente por tamanho

No MVP, não será necessário obrigatoriamente definir mínimos distintos para cada tamanho.

---

## RF-MIN-003 — Identificar itens abaixo do mínimo

O sistema deverá detectar automaticamente produtos abaixo do estoque mínimo.

---

## RF-MIN-004 — Exibir necessidade de reposição

Deverá existir uma consulta semelhante a:

```text
PRECISA REPOR

Nazareth Tour / Preta / G
Disponível: 2
Mínimo:     5

Reposição sugerida: 3
```

---

# 16. Escopo de materiais

## RF-MAT-EST-001 — Controlar camisetas

No MVP, o controle quantitativo de estoque ficará concentrado em camisetas.

---

## RF-MAT-EST-002 — Não controlar insumos líquidos ou consumíveis

Não será obrigatório manter saldo quantitativo de:

* tinta;
* emulsão;
* cola;
* químicos;
* outros consumíveis.

Esses elementos poderão participar do cálculo de custo de produção sem possuir estoque quantitativo individual.

---

## RF-MAT-EST-003 — Preparar unidades de medida para expansão

Caso futuramente outros materiais passem a ser controlados, a arquitetura deverá permitir unidades como:

* unidade;
* ml;
* litro;
* grama;
* kg;
* metro;
* folha.

---

# 17. Custo médio

## RF-CUST-EST-001 — Utilizar custo médio

O ERP deverá trabalhar com custo médio para avaliação das unidades em estoque.

---

## RF-CUST-EST-002 — Recalcular custo médio após entrada

Ao receber novas unidades com custo diferente, o sistema deverá recalcular o custo médio conforme a regra definida.

Exemplo:

```text
10 × R$ 12,00 = R$ 120,00
10 × R$ 15,00 = R$ 150,00

Quantidade: 20
Valor: R$ 270,00

Custo médio: R$ 13,50
```

---

## RF-CUST-EST-003 — Não rastrear unidade por lote

O ERP não precisará identificar individualmente qual lote originou cada unidade vendida.

---

## RF-CUST-EST-004 — Não exigir rastreamento de lote de produção

Produtos fabricados não precisarão permanecer vinculados a um lote específico para fins de estoque.

O histórico da produção poderá existir no módulo de Produção sem transformar cada unidade em um item rastreável.

---

# 18. Localização física

## RF-LOC-001 — Não controlar localização interna no MVP

O ERP não precisará registrar:

* estante;
* prateleira;
* caixa;
* posição física.

---

## RF-LOC-002 — Trabalhar inicialmente com um único local

No escopo inicial, o estoque será tratado como pertencente a um único local físico.

---

# 19. Vendas manuais

## RF-VENDA-EST-001 — Permitir registro manual de venda

Antes das integrações automáticas, o ERP deverá permitir cadastrar vendas manualmente.

Exemplo:

```text
Canal: Shopee

Produto:
Nazareth Tour / Preta / G

Quantidade: 1
```

---

## RF-VENDA-EST-002 — Atualizar estoque

Uma venda manual deverá utilizar o mesmo mecanismo de estoque das futuras vendas integradas.

---

## RF-VENDA-EST-003 — Identificar canal

A venda deverá poder informar de qual canal se originou.

Exemplo:

```text
Shopee
Mercado Livre
Venda direta
Outro
```

O levantamento completo será feito no módulo de Vendas.

---

# 20. Dashboard de estoque

## RF-DASH-001 — Exibir total físico

O painel deverá mostrar o total de unidades físicas.

---

## RF-DASH-002 — Exibir total disponível

O painel deverá mostrar o total de unidades disponíveis.

---

## RF-DASH-003 — Exibir total reservado

O painel deverá mostrar o total reservado.

---

## RF-DASH-004 — Exibir total defeituoso

O painel deverá mostrar o total de unidades defeituosas.

---

## RF-DASH-005 — Exibir valor do estoque

O painel deverá informar o valor financeiro aproximado do estoque.

---

## RF-DASH-006 — Exibir produtos abaixo do mínimo

O painel deverá destacar itens que precisam de reposição.

---

## RF-DASH-007 — Exibir produtos sem estoque

O painel deverá permitir identificar rapidamente itens zerados.

---

## RF-DASH-008 — Exibir movimentações recentes

O usuário deverá visualizar as movimentações recentes de estoque.

---

## RF-DASH-009 — Exibir itens com maior saída

O painel deverá permitir identificar os itens com maior movimentação de saída.

---

## RF-DASH-010 — Exibir produtos parados

O sistema deverá permitir identificar itens sem movimentação por determinado período.

A definição do período será feita posteriormente.

---

# 21. Requisitos não funcionais

## RNF-EST-001 — Integridade

O sistema não deverá permitir operações que produzam estoque negativo.

---

## RNF-EST-002 — Atomicidade

Operações compostas deverão ser atômicas.

Exemplo:

```text
Concluir produção

1. retirar matéria-prima
2. adicionar produto final
```

Se uma das partes falhar, nenhuma alteração deverá permanecer parcialmente aplicada.

---

## RNF-EST-003 — Rastreabilidade

Toda alteração de estoque deverá possuir histórico rastreável.

---

## RNF-EST-004 — Auditabilidade

Movimentações humanas deverão guardar identificação do usuário responsável.

---

## RNF-EST-005 — Consistência

O saldo exibido deverá ser consequência das regras e movimentações registradas, evitando alterações diretas não controladas.

---

## RNF-EST-006 — Concorrência

O sistema deverá impedir que duas operações simultâneas utilizem a mesma disponibilidade.

Exemplo:

```text
Disponível: 1

Venda A solicita 1
Venda B solicita 1
```

Apenas uma poderá obter sucesso.

---

## RNF-EST-007 — Independência de marketplace

O estoque deverá funcionar integralmente sem conexão com Shopee, Mercado Livre ou outros canais.

---

## RNF-EST-008 — Extensibilidade

A arquitetura deverá permitir futuramente:

* múltiplos depósitos;
* localizações internas;
* novas unidades de medida;
* controle quantitativo de insumos;
* integrações automáticas.

---

## RNF-EST-009 — Desempenho

Consultas comuns de estoque deverão responder rapidamente mesmo com histórico crescente de movimentações.

---

## RNF-EST-010 — Paginação

Históricos extensos deverão ser paginados.

---

## RNF-EST-011 — Segurança

Somente usuários autorizados poderão realizar movimentações manuais de estoque.

---

## RNF-EST-012 — Validação no backend

As regras de quantidade deverão ser verificadas no servidor.

---

## RNF-EST-013 — Histórico imutável

Movimentações concluídas não deverão ser simplesmente editadas ou apagadas.

Correções deverão ocorrer através de novas movimentações compensatórias.

---

## RNF-EST-014 — Backup

Os dados de estoque e movimentações deverão fazer parte dos backups do ERP.

---

## RNF-EST-015 — Testabilidade

Regras de reserva, disponibilidade, custo médio e movimentação deverão possuir testes automatizados.

---

# 22. Regras de negócio preliminares

## RN-EST-001

Estoque negativo é proibido.

---

## RN-EST-002

Quantidade reservada continua fazendo parte do estoque físico.

---

## RN-EST-003

Quantidade reservada não faz parte do estoque disponível.

---

## RN-EST-004

Quantidade defeituosa não faz parte do estoque disponível.

---

## RN-EST-005

Uma compra somente gera entrada de estoque após confirmação do recebimento físico.

---

## RN-EST-006

Uma compra pode ser recebida parcialmente.

---

## RN-EST-007

Toda saída manual exige motivo.

---

## RN-EST-008

Ajustes manuais são exceções e não substituem os fluxos normais.

---

## RN-EST-009

Uma venda pode reservar estoque antes da confirmação final do pagamento.

---

## RN-EST-010

Reserva sem pagamento confirmado deverá ser liberada.

---

## RN-EST-011

Cancelamento deverá devolver a unidade reservada ao disponível quando não houver saída definitiva.

---

## RN-EST-012

Defeito não equivale a extravio.

---

## RN-EST-013

Uma unidade defeituosa pode ser recuperada, utilizada em teste ou descartada.

---

## RN-EST-014

Camisetas utilizadas em teste devem deixar de compor o estoque vendável.

---

## RN-EST-015

No MVP, somente camisetas terão controle quantitativo de estoque.

---

## RN-EST-016

O método de avaliação de estoque será custo médio.

---

## RN-EST-017

O ERP não precisará identificar de qual lote específico saiu uma unidade vendida.

---

## RN-EST-018

Toda alteração deverá ser representada por movimentação.

---

## RN-EST-019

Movimentações históricas não deverão ser apagadas para corrigir saldo.

---

# 23. Fluxos principais

## Compra

```text
Compra registrada
        ↓
Aguardando recebimento
        ↓
Recebimento físico
        ↓
Conferir quantidade
        ↓
Entrada no estoque
        ↓
Atualizar custo médio
```

---

## Produção

```text
Camisetas lisas disponíveis
          ↓
Produção realizada
          ↓
Produção concluída
          ↓
Consumir camisetas lisas
          +
Adicionar produto pronto
```

---

## Venda

```text
Pedido
  ↓
Reserva
  ↓
┌───────────────────┐
│                   │
Pagamento OK     Pagamento falhou
│                   │
↓                   ↓
Venda           Liberar reserva
```

---

## Defeito

```text
Produto disponível
       ↓
Marcar defeito
       ↓
Estoque defeituoso
       ↓
┌────────┬──────────┬──────────┐
↓        ↓          ↓
Recuperar Teste   Descartar
```

---

## Ajuste

```text
Diferença identificada
        ↓
Ajuste manual
        ↓
Motivo obrigatório
        ↓
Nova movimentação
        ↓
Saldo atualizado
```

---

# 24. Fora do escopo

Não faz parte inicialmente:

* múltiplos depósitos;
* localização por estante/prateleira;
* rastreamento individual de unidades;
* FIFO;
* rastreamento obrigatório por lote;
* estoque quantitativo de tinta;
* estoque quantitativo de emulsão;
* estoque quantitativo de químicos;
* estoque "em produção";
* sincronização automática com marketplaces.

---

# 25. Pontos em aberto

## 25.1 Inventário físico

Existe uma pequena inconsistência no levantamento:

Foi respondido:

```text
22. Deseja função de inventário?
Não
```

mas depois:

```text
23. Tipo:
Inventários parciais
```

Esta versão assume que deverá existir uma funcionalidade simples de **conferência/inventário parcial**.

Deverá ser confirmado antes da modelagem.

---

## 25.2 Consumo apenas ao concluir produção

A regra atual determina:

```text
Início da produção
→ matéria-prima continua disponível

Fim da produção
→ matéria-prima é consumida
```

Isso cria um risco se duas produções forem abertas simultaneamente utilizando a mesma matéria-prima.

Exemplo:

```text
Disponíveis: 10

Produção A pretende usar: 8
Produção B pretende usar: 8
```

Como nenhuma das duas consome estoque antes da conclusão, teoricamente ambas poderiam ser abertas.

Antes da modelagem de Produção precisaremos decidir entre:

```text
A) reservar matéria-prima ao iniciar produção

ou

B) validar disponibilidade somente na conclusão
```

A preferência atual é B, conforme levantamento.

---

## 25.3 Tempo de expiração da reserva

Já foi definido que uma reserva sem pagamento confirmado retorna ao estoque.

Ainda falta decidir:

```text
quanto tempo uma reserva pode permanecer ativa?
```

Essa regra será melhor definida no módulo de Vendas.

---

# 26. Critério de conclusão

O módulo de Estoque deverá ser capaz de responder com confiança:

```text
Quantas camisetas existem?

Quantas podem ser vendidas agora?

Quantas estão reservadas?

Quantas estão defeituosas?

O que entrou?

O que saiu?

Por quê?

Quem realizou a operação?

Quanto vale o estoque?

O que precisa ser reposto?

Quais produtos estão parados?

Quais produtos têm maior saída?
```

A principal regra arquitetural derivada deste levantamento é:

> O estoque não deverá ser tratado apenas como um número editável. Ele deverá possuir histórico e movimentações rastreáveis que expliquem como o saldo chegou ao valor atual.
