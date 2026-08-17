# ERP Zé do Rock — Requisitos de Produção

**Versão:** 0.1
**Status:** Levantamento inicial concluído
**Módulo:** Produção

---

# 1. Objetivo do módulo

O módulo de Produção deverá registrar a transformação de camisetas lisas em produtos prontos para venda.

O ERP não será utilizado inicialmente para acompanhar o processo produtivo em tempo real.

A produção será registrada **somente depois de concluída fisicamente**.

Fluxo principal:

```text
Produção física
      ↓
Produção concluída
      ↓
Registrar no ERP
      ↓
Consumir camisetas lisas
      ↓
Registrar perdas
      ↓
Adicionar produtos prontos
      ↓
Registrar custos
```

---

# 2. Conceito de produção

Uma produção representa uma sessão de fabricação já concluída.

Uma mesma produção poderá conter diferentes produtos e variações.

Exemplo:

```text
Produção registrada

5 × Nazareth Tour / Preta / G
3 × Nazareth Tour / Preta / M
4 × Iron Maiden / Preta / G
2 × Anime / Preta / M
```

Não será necessário criar uma produção antes de começar o trabalho físico.

---

# 3. Requisitos funcionais — Registro

## RF-PROD-001 — Registrar produção concluída

O sistema deve permitir registrar uma produção após sua conclusão física.

---

## RF-PROD-002 — Registrar múltiplos itens

Uma única produção deverá aceitar vários produtos e variações.

Exemplo:

```text
Produção

Produto A → 5 unidades
Produto B → 3 unidades
Produto C → 7 unidades
```

---

## RF-PROD-003 — Não exigir planejamento prévio

O usuário não deverá precisar cadastrar ou planejar a produção antes de executá-la.

---

## RF-PROD-004 — Não exigir estados intermediários

No MVP, não será necessário trabalhar com estados como:

* planejada;
* em andamento;
* pausada.

O registro representará uma produção já concluída.

---

## RF-PROD-005 — Registrar resultado final

O usuário deverá informar apenas as quantidades efetivamente produzidas.

Exemplo:

Se fisicamente foram tentadas 10 camisetas e apenas 8 ficaram vendáveis:

```text
Produção registrada:
8 produtos prontos

Perda:
2 camisetas
```

---

# 4. Consumo de camiseta lisa

## RF-PROD-006 — Identificar matéria-prima utilizada

O sistema deverá registrar qual camiseta lisa foi utilizada para fabricar cada produto.

Exemplo:

```text
Produto final:
Nazareth Tour / Preta / G

Matéria-prima:
Camiseta lisa
Tradicional
Preta
G
Fornecedor X
```

---

## RF-PROD-007 — Consumir matéria-prima no registro

Ao registrar a produção concluída, o ERP deverá retirar do estoque a quantidade correspondente de camisetas lisas utilizadas.

---

## RF-PROD-008 — Validar disponibilidade

O sistema deverá impedir o registro de uma produção cujo consumo seja superior ao estoque disponível de camisetas lisas.

Exemplo:

```text
Camisetas lisas disponíveis: 5
Produção informada: 8

→ operação bloqueada
```

---

## RF-PROD-009 — Permitir matéria-prima equivalente

Um mesmo produto final poderá ser produzido utilizando camisetas lisas equivalentes de fornecedores diferentes.

---

## RF-PROD-010 — Escolher matéria-prima

No momento do registro da produção, o usuário deverá escolher qual camiseta lisa efetivamente foi utilizada.

---

# 5. Ficha técnica

## RF-PROD-011 — Não exigir ficha técnica

O MVP não precisará possuir uma receita ou ficha técnica automática para cada produto.

Não será necessário cadastrar previamente:

```text
1 camiseta lisa
+
1 estampa frontal
+
1 estampa traseira
```

como uma composição obrigatória.

O consumo será informado durante o registro da produção.

---

# 6. Estampas

## RF-PROD-012 — Registrar estampas utilizadas

O sistema deverá permitir identificar quais estampas foram utilizadas na produção.

---

## RF-PROD-013 — Associar estampas ao item produzido

Cada item produzido deverá manter relação com as estampas aplicadas quando necessário.

---

## RF-PROD-014 — Não acompanhar etapas de estampa

O ERP não precisará controlar situações como:

```text
frente concluída
costas pendente
```

A camiseta somente será registrada quando o processo físico estiver concluído.

---

## RF-PROD-015 — Não controlar número de impressões

O sistema não precisará registrar quantas impressões foram realizadas para cada estampa.

---

# 7. Perdas de produção

## RF-PROD-016 — Registrar perda

O sistema deverá permitir registrar camisetas perdidas durante o processo produtivo.

---

## RF-PROD-017 — Consumir camiseta perdida

Uma camiseta perdida durante a produção deverá ser removida do estoque de matéria-prima.

---

## RF-PROD-018 — Não transformar perda automaticamente em produto defeituoso

Quando uma camiseta for perdida durante a produção, poderá ser registrada diretamente como perda.

Não será necessário criar primeiro um produto acabado defeituoso.

---

## RF-PROD-019 — Permitir uso posterior para teste

Uma camiseta fisicamente preservada após uma falha poderá posteriormente ser utilizada em testes conforme as regras do módulo de Estoque.

---

## RF-PROD-020 — Considerar custo da perda

As camisetas perdidas deverão participar dos relatórios financeiros de perdas.

---

# 8. Entrada do produto acabado

## RF-PROD-021 — Adicionar produto pronto ao estoque

Ao registrar uma produção, as unidades produzidas corretamente deverão entrar no estoque de produtos prontos.

---

## RF-PROD-022 — Executar consumo e entrada conjuntamente

O processo deverá realizar:

```text
- camiseta lisa
+
produto pronto
+
eventuais perdas
```

como uma operação lógica única.

---

## RF-PROD-023 — Evitar estados parciais

Uma falha durante o registro não poderá deixar uma situação como:

```text
camiseta lisa consumida

mas

produto pronto não adicionado
```

---

# 9. Custos de produção

## RF-CUST-PROD-001 — Calcular custo do produto produzido

O produto produzido deverá possuir custo baseado em:

```text
custo da camiseta lisa
+
custos de produção aplicáveis
```

---

## RF-CUST-PROD-002 — Não incluir mão de obra própria

No MVP, o custo da produção não incluirá remuneração ou mão de obra do proprietário.

---

## RF-CUST-PROD-003 — Não incluir energia elétrica

Energia elétrica não será rateada diretamente por camiseta no MVP.

---

## RF-CUST-PROD-004 — Não incluir depreciação de equipamentos

O custo do produto não deverá incluir inicialmente depreciação de:

* mesa;
* impressora;
* refletor;
* ferramentas;
* máquinas;
* demais equipamentos.

A compra desses equipamentos poderá posteriormente ser tratada como despesa ou investimento no módulo Financeiro.

---

## RF-CUST-PROD-005 — Considerar materiais consumidos

Custos efetivamente associados aos materiais utilizados na produção poderão integrar o custo do produto.

---

# 10. Preparação de telas

## RF-CUST-PROD-006 — Registrar custo de preparação

O custo de preparação de uma tela deverá poder ser considerado na produção.

---

## RF-CUST-PROD-007 — Ratear preparação

O sistema deverá permitir distribuir o custo de preparação entre as camisetas às quais o custo estiver associado.

Exemplo:

```text
Preparação da tela: R$ 30,00

30 camisetas associadas

Rateio:
R$ 1,00 por camiseta
```

---

## RF-CUST-PROD-008 — Permitir reutilização da tela

Uma tela poderá ser reutilizada em produções futuras.

---

## RF-CUST-PROD-009 — Não controlar vida útil da tela

O MVP não precisará registrar:

* quantidade de utilizações;
* quantidade de impressões;
* vida útil;
* desgaste.

---

# 11. Produtos adquiridos prontos

## RF-PROD-024 — Não enviar produto pronto para produção

Camisetas adquiridas já estampadas e prontas para venda não deverão passar pelo módulo de Produção.

Fluxo:

```text
Compra
 ↓
Recebimento
 ↓
Estoque de produto pronto
```

---

## RF-PROD-025 — Alterações posteriores não exigem produção

No MVP, uma eventual modificação em um produto comprado pronto não será obrigatoriamente tratada como uma nova produção.

Essa situação poderá ser refinada futuramente caso se torne frequente.

---

# 12. Produção sob demanda

## RF-PROD-026 — Preparar conceito de produção sob demanda

A arquitetura poderá futuramente permitir que uma produção esteja relacionada a uma demanda específica de venda.

---

## RF-PROD-027 — Não vender com base em estoque produzível no MVP

No MVP, a disponibilidade de camisetas lisas não autoriza a venda de um produto acabado inexistente.

Exemplo:

```text
Produto pronto: 0
Camisetas lisas: 20

Estoque comercial disponível:
0
```

---

## RF-PROD-028 — Venda somente de produto pronto

O estoque utilizado para vendas no MVP deverá considerar somente produtos efetivamente produzidos e disponíveis.

---

# 13. Histórico de produção

## RF-HIST-PROD-001 — Preservar produção

Toda produção registrada deverá permanecer no histórico.

---

## RF-HIST-PROD-002 — Consultar total produzido

O sistema deverá permitir consultar a quantidade total fabricada de determinado produto.

Exemplo:

```text
Nazareth Tour

Total produzido:
120 unidades
```

---

## RF-HIST-PROD-003 — Consultar quantidade de produções

O sistema deverá permitir descobrir quantos registros de produção foram realizados.

---

## RF-HIST-PROD-004 — Consultar perdas

O sistema deverá permitir conhecer a quantidade de perdas relacionadas à produção.

---

## RF-HIST-PROD-005 — Calcular taxa de perda

O ERP deverá permitir calcular indicadores como:

```text
Produzidas corretamente: 95
Perdidas: 5

Total consumido: 100

Taxa de perda:
5%
```

---

## RF-HIST-PROD-006 — Consultar custo médio de fabricação

O ERP deverá permitir consultar o custo médio dos produtos fabricados.

---

## RF-HIST-PROD-007 — Filtrar por período

Os registros de produção deverão permitir filtro por período.

Exemplo:

```text
01/08/2026
até
31/08/2026
```

---

## RF-HIST-PROD-008 — Não exigir relatório de produtos com mais defeitos

O MVP não precisará possuir análise específica dos produtos com maior índice de defeitos.

---

# 14. Usuário e informações operacionais

## RF-PROD-029 — Não exigir operador

No MVP, não será obrigatório registrar quem executou fisicamente a produção.

---

## RF-PROD-030 — Registrar autoria administrativa automaticamente

Mesmo não sendo necessário informar o produtor, operações realizadas dentro do ERP poderão utilizar a auditoria geral para registrar qual usuário cadastrou a informação.

---

## RF-PROD-031 — Não exigir horário de início

Não será necessário registrar o horário ou data de início da produção.

---

## RF-PROD-032 — Registrar data do resultado

A produção deverá possuir pelo menos uma data de referência para permitir consultas históricas.

Essa data poderá representar:

```text
data da produção

ou

data do registro
```

A definição técnica será feita posteriormente.

---

## RF-PROD-033 — Não exigir observação

Observação não será campo obrigatório do módulo.

---

# 15. Edição e exclusão

## RF-PROD-034 — Não editar produção concluída

Uma produção registrada não deverá permitir edição direta das quantidades que altere seu histórico.

---

## RF-PROD-035 — Não excluir produção

Uma produção concluída não deverá ser excluída.

---

## RF-PROD-036 — Corrigir através de operação compensatória

Caso seja identificado um erro posteriormente, a correção deverá ocorrer por meio de mecanismos específicos de ajuste.

Exemplo:

```text
Produção original
      ↓
Erro identificado
      ↓
Operação corretiva
      ↓
Movimentações compensatórias
```

A estratégia exata será definida durante a modelagem das regras de negócio.

---

# 16. Requisitos não funcionais

## RNF-PROD-001 — Simplicidade

Registrar uma produção deverá ser uma operação rápida, pois o sistema será utilizado depois que o trabalho físico estiver concluído.

---

## RNF-PROD-002 — Atomicidade

O registro deverá ser atômico.

Consumo de matéria-prima, perdas, custo e entrada de produto acabado deverão ser confirmados conjuntamente.

---

## RNF-PROD-003 — Integridade de estoque

O registro não poderá provocar estoque negativo.

---

## RNF-PROD-004 — Histórico imutável

Produções concluídas não deverão ser apagadas ou reescritas para corrigir dados históricos.

---

## RNF-PROD-005 — Rastreabilidade

Deverá ser possível relacionar a produção às movimentações de estoque originadas por ela.

---

## RNF-PROD-006 — Consistência financeira

O custo registrado na produção deverá poder ser utilizado posteriormente pelo módulo Financeiro sem reconstruir dados históricos utilizando valores atuais.

---

## RNF-PROD-007 — Independência de marketplace

O processo de produção não deverá depender da Shopee, Mercado Livre ou outro canal.

---

## RNF-PROD-008 — Extensibilidade

A arquitetura deverá permitir futuramente adicionar:

* planejamento;
* ordens de produção;
* produção em andamento;
* produção sob demanda;
* receitas/fichas técnicas;
* controle de materiais;
* operadores;
* lotes;
* controle mais preciso de custos.

---

## RNF-PROD-009 — Segurança

Somente usuários autorizados poderão registrar ou corrigir produções.

---

## RNF-PROD-010 — Testabilidade

Deverão existir testes automatizados para pelo menos:

* consumo de matéria-prima;
* criação de produto acabado;
* perdas;
* custo;
* estoque insuficiente;
* atomicidade;
* correções.

---

# 17. Regras de negócio preliminares

## RN-PROD-001

A produção será registrada somente depois de concluída fisicamente.

---

## RN-PROD-002

Uma produção pode produzir múltiplos produtos e variações.

---

## RN-PROD-003

Somente as quantidades efetivamente produzidas devem entrar no estoque de produto pronto.

---

## RN-PROD-004

Matéria-prima utilizada deverá ser consumida ao registrar a produção.

---

## RN-PROD-005

Perdas de produção também deverão consumir matéria-prima.

---

## RN-PROD-006

Uma produção não pode consumir uma quantidade superior ao estoque disponível.

---

## RN-PROD-007

O usuário deve informar qual camiseta lisa foi efetivamente utilizada.

---

## RN-PROD-008

Camisetas equivalentes de fornecedores diferentes poderão ser utilizadas conforme escolha do usuário.

---

## RN-PROD-009

Produtos comprados prontos não passam pelo fluxo normal de produção.

---

## RN-PROD-010

No MVP, somente produtos prontos existentes poderão ser vendidos.

---

## RN-PROD-011

A disponibilidade de matéria-prima não aumenta o estoque comercial disponível.

---

## RN-PROD-012

Produções registradas não poderão ser excluídas.

---

## RN-PROD-013

Produções registradas não poderão ter suas quantidades simplesmente editadas.

---

## RN-PROD-014

Correções históricas deverão utilizar operações compensatórias.

---

## RN-PROD-015

O custo de produção deverá considerar a camiseta utilizada e os custos produtivos definidos para aquela produção.

---

## RN-PROD-016

Mão de obra própria, energia e depreciação de equipamentos não farão parte inicialmente do custo unitário de fabricação.

---

# 18. Fluxo principal

```text
PRODUÇÃO FÍSICA CONCLUÍDA
            ↓
Registrar produção no ERP
            ↓
Selecionar produtos produzidos
            ↓
Informar quantidades
            ↓
Selecionar camisetas lisas utilizadas
            ↓
Informar eventuais perdas
            ↓
Registrar estampas
            ↓
Registrar custos de produção
            ↓
Validar estoque
            ↓
┌─────────────────────────┐
│ Transação única         │
│                         │
│ - matéria-prima         │
│ - perdas                │
│ + produtos acabados     │
│ + custos históricos     │
└─────────────────────────┘
            ↓
Produção registrada
```

---

# 19. Fora do escopo do MVP

Não serão implementados inicialmente:

* planejamento de produção;
* produção em andamento;
* ordens de produção abertas;
* estados intermediários;
* controle de operador;
* tempo de fabricação;
* ficha técnica obrigatória;
* quantidade de impressões;
* vida útil das telas;
* acompanhamento frente/costas;
* estoque "em produção";
* lote de fabricação;
* rastreabilidade por unidade;
* mão de obra por produto;
* energia por produto;
* depreciação por produto;
* produção automática baseada em pedido;
* venda baseada em capacidade de produção.

---

# 20. Ponto de atenção para o futuro

Foi definido que a operação pretende trabalhar também com **produção sob demanda**, mas, no MVP, uma venda somente poderá ocorrer quando existir produto pronto disponível.

Portanto:

```text
MVP

Produto pronto > 0
→ pode vender

Produto pronto = 0
→ não pode vender
```

Mesmo que existam camisetas lisas suficientes.

No futuro, poderá existir:

```text
Produto pronto:      0
Capacidade produção: 8
Disponível sob demanda: 8
```

Esse comportamento NÃO fará parte da primeira versão.

---

# 21. Critério de conclusão do módulo

O módulo deverá conseguir responder:

```text
O que foi produzido?

Quanto foi produzido?

Quais camisetas lisas foram consumidas?

Quais estampas foram utilizadas?

Quanto foi perdido?

Quanto custou produzir?

Quanto já foi produzido de determinado produto?

Qual foi a taxa de perda?

Qual é o custo médio de fabricação?
```

sem exigir que o usuário acompanhe o processo produtivo dentro do ERP.
