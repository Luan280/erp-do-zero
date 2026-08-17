# ERP Zé do Rock — Requisitos de Catálogo e Produtos

**Versão:** 0.1
**Status:** Levantamento inicial
**Módulo:** Catálogo e Produtos

---

# 1. Objetivo do módulo

O módulo de Catálogo e Produtos deverá permitir cadastrar, organizar, identificar e consultar todos os itens comercializados ou utilizados na produção da Zé do Rock.

O sistema deverá suportar:

* camisetas prontas para venda;
* camisetas lisas utilizadas como matéria-prima;
* estampas;
* variações de produtos;
* diferentes categorias de produtos;
* diferentes temas, como bandas e animes;
* produtos fabricados internamente;
* produtos adquiridos prontos;
* diferentes custos para um mesmo produto;
* identificação por SKU.

---

# 2. Conceitos identificados

## Produto final

Representa o produto comercial.

Exemplo:

```text
Camiseta Nazareth — No Mean City
```

O produto poderá possuir diversas variações.

Exemplo:

```text
Produto:
Nazareth — No Mean City

Categoria:
Rock

Tema:
Nazareth

Variações:
- Tradicional / Preta / P / Loja
- Tradicional / Preta / M / Loja
- Tradicional / Preta / G / Loja
- Tradicional / Preta / G / Tour
- Tradicional / Vinho / G / Tour
```

---

# 3. Categorias

Os produtos deverão poder ser classificados por categoria.

Exemplos iniciais:

```text
Rock
Anime
```

A categoria deverá ser independente do tema representado na camiseta.

Exemplos:

```text
Categoria: Rock
Tema: Nazareth

Categoria: Anime
Tema: Dragon Ball
```

Isso permitirá expandir o ERP futuramente sem associar obrigatoriamente todo produto a uma banda.

---

# 4. Tema do produto

O sistema deverá permitir identificar o tema associado ao produto.

Inicialmente poderão existir, pelo menos:

* bandas/artistas;
* animes.

Exemplo:

```text
Categoria: Rock
Tipo de tema: Banda
Tema: Iron Maiden
```

ou:

```text
Categoria: Anime
Tipo de tema: Anime
Tema: Naruto
```

---

# 5. Estilo

As camisetas poderão possuir diferentes estilos comerciais.

Inicialmente:

### Loja

Possui a estampa traseira padrão da loja/produto.

### Tour

Possui a estampa correspondente à turnê.

Exemplo:

```text
Nazareth — No Mean City

Estilo Loja
vs.
Estilo Tour
```

O estilo deverá fazer parte da identificação da variação quando gerar um produto fisicamente diferente.

---

# 6. Requisitos Funcionais

## RF-CAT-001 — Cadastrar categorias

O sistema deve permitir cadastrar categorias de produtos.

Exemplos:

* Rock;
* Anime.

---

## RF-CAT-002 — Editar categorias

O sistema deve permitir alterar os dados de uma categoria existente.

---

## RF-CAT-003 — Ativar ou inativar categorias

O sistema deve permitir definir uma categoria como:

* ativa;
* inativa.

Categorias utilizadas no histórico não devem ser removidas definitivamente.

---

## RF-CAT-004 — Cadastrar temas

O sistema deve permitir cadastrar temas associados aos produtos.

Exemplos:

```text
Nazareth
Iron Maiden
Dragon Ball
Naruto
```

---

## RF-CAT-005 — Classificar o tipo de tema

O sistema deve permitir identificar o tipo de tema.

Exemplos:

```text
Banda
Artista
Anime
```

O modelo deverá permitir novos tipos futuramente.

---

## RF-CAT-006 — Associar categoria ao produto

Todo produto comercial deve poder possuir uma categoria.

Exemplo:

```text
Camiseta Iron Maiden
Categoria: Rock
```

---

## RF-CAT-007 — Associar tema ao produto

O sistema deve permitir associar um produto a um tema.

Exemplo:

```text
Produto: Camiseta No Mean City
Tema: Nazareth
```

---

# 7. Cadastro de produtos

## RF-PROD-001 — Cadastrar produto

O sistema deve permitir cadastrar um produto comercial.

O cadastro deverá possuir, no mínimo:

* nome;
* categoria;
* tema, quando aplicável;
* status.

---

## RF-PROD-002 — Editar produto

O sistema deve permitir alterar os dados cadastrais de um produto.

---

## RF-PROD-003 — Ativar ou inativar produto

Um produto deverá possuir pelo menos os estados:

```text
Ativo
Inativo
```

Produtos inativos deverão permanecer armazenados no sistema para preservar históricos de:

* compras;
* produção;
* estoque;
* vendas;
* custos;
* relatórios.

---

## RF-PROD-004 — Não excluir produtos com histórico

O sistema não deve permitir a remoção definitiva de um produto que possua registros históricos associados.

---

# 8. Variações

## RF-PROD-005 — Criar variações

O sistema deve permitir criar múltiplas variações para um mesmo produto.

---

## RF-PROD-006 — Definir tamanho

Cada variação deve poder possuir um tamanho.

Exemplos:

```text
P
M
G
GG
```

O sistema não deverá ficar limitado apenas a esses tamanhos.

---

## RF-PROD-007 — Definir cor

Cada variação deve poder possuir uma cor.

Exemplos:

```text
Preta
Vinho
Branca
```

---

## RF-PROD-008 — Definir modelo

Cada variação deve poder possuir um modelo.

Exemplos:

```text
Tradicional
Baby Look
Oversized
```

O cadastro não deverá limitar o sistema somente ao modelo Tradicional.

---

## RF-PROD-009 — Definir estilo

Cada variação deve poder possuir um estilo comercial.

Inicialmente:

```text
Loja
Tour
```

---

## RF-PROD-010 — Diferenciar produtos semelhantes

O sistema deve considerar como variações diferentes produtos que apresentem diferenças em atributos relevantes.

Exemplo:

```text
Nazareth
No Mean City
Preta
G
Tradicional
Loja
```

é diferente de:

```text
Nazareth
No Mean City
Preta
G
Tradicional
Tour
```

---

# 9. Estampas

## RF-EST-001 — Cadastrar estampas

O sistema deve permitir cadastrar estampas independentemente dos produtos finais.

---

## RF-EST-002 — Associar estampa a produtos

Uma mesma estampa deve poder ser utilizada por diversas variações de produto.

Exemplo:

```text
Estampa: No Mean City

→ Preta P
→ Preta M
→ Preta G
→ Vinho P
→ Vinho M
→ Vinho G
```

---

## RF-EST-003 — Identificar posição da estampa

O sistema deve permitir identificar onde uma estampa é aplicada.

Possibilidades iniciais:

* frontal;
* traseira.

Uma camiseta poderá possuir:

* somente estampa frontal;
* somente estampa traseira;
* estampa frontal e traseira.

---

## RF-EST-004 — Associar múltiplas estampas

Uma camiseta deve poder possuir mais de uma estampa.

Exemplo:

```text
Frente:
Logo Nazareth

Costas:
Brazil Hits Tour 2026
```

---

## RF-EST-005 — Registrar custo da estampa

O ERP deve permitir calcular ou registrar o custo de produção de uma estampa.

Esse custo poderá considerar componentes como:

* tinta;
* emulsão;
* tela;
* papel/fotolito;
* DTF;
* energia;
* mão de obra;
* outros materiais.

A composição exata desse cálculo será definida no levantamento do módulo de Produção.

---

## RF-EST-006 — Consultar quantidade produzida por estampa

O sistema deve permitir saber quantos produtos foram fabricados utilizando uma determinada estampa.

Exemplo:

```text
Estampa: Nazareth — No Mean City
Produzidas: 57 unidades
```

---

# 10. Camisetas lisas

## RF-MAT-001 — Cadastrar camisetas lisas

O sistema deve permitir cadastrar camisetas sem estampa utilizadas como matéria-prima.

---

## RF-MAT-002 — Definir características da camiseta lisa

O cadastro deverá permitir registrar:

* tecido;
* fornecedor;
* custo;
* tamanho;
* modelo.

---

## RF-MAT-003 — Diferenciar camisetas equivalentes de origens diferentes

Camisetas com tamanho e aparência semelhantes poderão ser tratadas separadamente caso apresentem diferenças relevantes.

Exemplo:

```text
Fornecedor A
Malha fria
Preta
G
```

e:

```text
Fornecedor B
Algodão
Preta
G
```

deverão poder possuir controles independentes.

---

## RF-MAT-004 — Permitir múltiplos fornecedores

O sistema deve suportar que camisetas lisas sejam adquiridas de diferentes fornecedores, mesmo que atualmente exista apenas um fornecedor principal.

---

## RF-MAT-005 — Restringir camiseta lisa à produção

No escopo atual, camisetas lisas não serão produtos destinados à venda.

Elas deverão ser tratadas como itens utilizados no processo produtivo.

---

# 11. Fornecedores

## RF-FORN-001 — Cadastrar fornecedor

O sistema deve permitir cadastrar fornecedores.

---

## RF-FORN-002 — Associar fornecedor ao item adquirido

Materiais e produtos adquiridos devem poder manter referência ao fornecedor responsável.

---

## RF-FORN-003 — Suportar fornecedores distintos

O mesmo tipo de material deverá poder ser adquirido de mais de um fornecedor.

---

# 12. Origem dos produtos

## RF-ORIG-001 — Registrar produção interna

O sistema deve permitir identificar unidades produzidas internamente pela Zé do Rock.

---

## RF-ORIG-002 — Registrar produtos comprados prontos

O sistema deve permitir registrar camisetas que já foram adquiridas estampadas e prontas para venda.

---

## RF-ORIG-003 — Permitir múltiplas origens para o mesmo produto

Uma mesma variação comercial poderá possuir unidades:

* produzidas internamente;
* adquiridas prontas.

Exemplo:

```text
Nazareth / No Mean City / Preta / G

10 unidades produzidas internamente
5 unidades compradas prontas
```

Para o consumidor, todas poderão representar o mesmo produto comercial.

---

# 13. Custos

## RF-CUST-001 — Registrar custo de aquisição

O ERP deve permitir registrar o custo dos itens adquiridos.

---

## RF-CUST-002 — Registrar custos diferentes para o mesmo produto

O sistema deverá suportar unidades do mesmo produto adquiridas ou produzidas por custos diferentes.

Exemplo:

```text
10 unidades → R$ 18,00
5 unidades  → R$ 25,00
```

---

## RF-CUST-003 — Registrar custo de produção

Produtos fabricados internamente deverão possuir um custo calculável a partir dos recursos utilizados na produção.

A fórmula será detalhada no módulo de Produção e Financeiro.

---

## RF-CUST-004 — Preservar histórico de custos

Alterar o custo atual de um item não deverá modificar retroativamente o custo de operações passadas.

---

# 14. Preços

## RF-PRECO-001 — Definir preço no produto

O sistema deve permitir cadastrar um preço de venda padrão para um produto.

---

## RF-PRECO-002 — Definir preço na variação

O sistema deve permitir que determinada variação sobrescreva o preço padrão do produto.

Exemplo:

```text
Produto:
R$ 49,90

P: R$ 49,90
M: R$ 49,90
G: R$ 49,90
GG: R$ 54,90
```

---

## RF-PRECO-003 — Priorizar preço específico

Quando houver preço específico na variação, ele deverá prevalecer sobre o preço padrão do produto.

---

# 15. SKU

## RF-SKU-001 — Possuir SKU próprio

Cada variação comercial deverá possuir um SKU único.

---

## RF-SKU-002 — Gerar SKU

O ERP deve permitir gerar um SKU seguindo um padrão definido pela empresa.

Exemplo conceitual:

```text
ZDR-NAZ-NMC-TRD-PT-G-TOUR
```

O padrão definitivo será especificado posteriormente.

---

## RF-SKU-003 — Garantir unicidade

Dois itens comercialmente distintos não poderão possuir o mesmo SKU.

---

## RF-SKU-004 — Buscar por SKU

O sistema deve permitir localizar rapidamente um produto ou variação pelo SKU.

---

## RF-SKU-005 — Preparar identificação física

A arquitetura de identificação deve permitir futuramente associar o SKU a:

* código de barras;
* QR Code;
* etiqueta de estoque;
* etiquetas de produtos.

---

# 16. Consultas e pesquisa

## RF-BUSCA-001 — Buscar pelo nome

O administrador deve conseguir localizar produtos pelo nome.

---

## RF-BUSCA-002 — Buscar por SKU

O administrador deve conseguir localizar itens utilizando o SKU.

---

## RF-BUSCA-003 — Filtrar por categoria

O sistema deve permitir consultas como:

```text
Todos os produtos de Rock
Todos os produtos de Anime
```

---

## RF-BUSCA-004 — Filtrar por tema

O sistema deve permitir consultas por banda, anime ou outro tema.

Exemplo:

```text
Todos os produtos do Nazareth
```

---

## RF-BUSCA-005 — Filtrar por tamanho

Deve ser possível consultar produtos por tamanho.

---

## RF-BUSCA-006 — Filtrar por modelo

Deve ser possível consultar produtos por modelo.

Exemplo:

```text
Tradicional
Baby Look
Oversized
```

---

## RF-BUSCA-007 — Filtrar por estilo

Deve ser possível consultar:

```text
Loja
Tour
```

---

## RF-BUSCA-008 — Combinar filtros

O sistema deverá permitir utilizar múltiplos filtros simultaneamente.

Exemplo:

```text
Categoria: Rock
Tema: Nazareth
Modelo: Tradicional
Cor: Preta
Tamanho: G
Estilo: Tour
```

---

# 17. Histórico

## RF-HIST-001 — Preservar produtos antigos

Produtos inativos deverão continuar disponíveis em registros históricos.

---

## RF-HIST-002 — Preservar variações utilizadas

Variações utilizadas em:

* compras;
* estoque;
* produção;
* vendas;

não deverão desaparecer dos registros históricos.

---

## RF-HIST-003 — Preservar informações históricas

Alterações futuras em:

* nome;
* custo;
* preço;
* fornecedor;
* categoria;

não deverão tornar relatórios históricos inconsistentes.

A estratégia técnica será definida posteriormente.

---

# 18. Requisitos Não Funcionais

## RNF-001 — Usabilidade

O sistema deve permitir que as principais operações de cadastro e consulta sejam realizadas de forma simples e com pouca navegação.

O usuário não deverá precisar conhecer detalhes técnicos do ERP.

---

## RNF-002 — Responsividade

A interface deverá funcionar adequadamente em:

* computadores;
* notebooks;
* tablets;
* smartphones.

O foco principal inicial poderá ser desktop, sem impedir o uso móvel.

---

## RNF-003 — Desempenho

Listagens e pesquisas comuns deverão apresentar resposta suficientemente rápida para não prejudicar a operação diária.

Consultas deverão utilizar paginação quando o volume de registros justificar.

---

## RNF-004 — Integridade dos dados

O sistema deverá impedir estados inconsistentes, incluindo:

* SKUs duplicados;
* referências inválidas;
* variações duplicadas quando não permitidas;
* relacionamentos com registros inexistentes.

---

## RNF-005 — Persistência histórica

Operações já realizadas não poderão ser alteradas indiretamente por mudanças posteriores no cadastro mestre.

---

## RNF-006 — Segurança

Somente usuários autenticados e autorizados deverão acessar funcionalidades administrativas do ERP.

---

## RNF-007 — Autorização no backend

Permissões não poderão depender apenas da interface.

Toda operação protegida deverá possuir validação de autorização no servidor.

---

## RNF-008 — Validação de entrada

Todos os dados fornecidos pelo usuário deverão ser validados no backend, independentemente das validações realizadas no frontend.

---

## RNF-009 — Auditoria

A arquitetura deverá permitir identificar alterações relevantes realizadas no sistema.

No mínimo operações críticas deverão poder registrar:

* ação;
* data e hora;
* usuário responsável;
* registro afetado.

O nível de auditoria será refinado posteriormente.

---

## RNF-010 — Manutenibilidade

O software deverá ser desenvolvido com separação clara entre os domínios do negócio.

A implementação deverá evitar acoplamento desnecessário entre:

* catálogo;
* estoque;
* compras;
* produção;
* vendas;
* financeiro.

---

## RNF-011 — Extensibilidade

O sistema não poderá pressupor que todos os produtos estejam relacionados a bandas.

A estrutura deverá suportar novas categorias e temas sem exigir alteração estrutural relevante.

Exemplos futuros:

```text
Anime
Filmes
Games
Séries
Cultura Pop
```

---

## RNF-012 — Extensibilidade de modelos

O sistema deverá permitir cadastrar novos modelos de camiseta sem alteração estrutural de código.

Exemplo:

```text
Tradicional
Baby Look
Oversized
```

---

## RNF-013 — Extensibilidade de tamanhos

Novos tamanhos deverão poder ser adicionados sem alterar a estrutura principal do sistema.

---

## RNF-014 — Extensibilidade de fornecedores

O sistema deverá funcionar com múltiplos fornecedores.

---

## RNF-015 — Independência dos marketplaces

O funcionamento básico do catálogo não poderá depender da disponibilidade de Shopee, Mercado Livre ou outro marketplace.

---

## RNF-016 — Preparação para integrações

A arquitetura deverá permitir futuramente associar um produto interno a identificadores externos de marketplaces.

Exemplo conceitual:

```text
SKU interno
      ↓
Shopee
Mercado Livre
Site próprio
```

---

## RNF-017 — Confiabilidade

Uma falha em uma operação não deverá gerar registros parciais que deixem catálogo, produção ou estoque em situação inconsistente.

Operações críticas deverão utilizar mecanismos transacionais quando necessário.

---

## RNF-018 — Backup

Os dados do catálogo deverão fazer parte da estratégia geral de backup do ERP.

---

## RNF-019 — Testabilidade

As regras de negócio deverão ser estruturadas de forma que possam ser verificadas por testes automatizados.

---

## RNF-020 — Documentação

As principais decisões relacionadas ao modelo de produtos, variações, SKU e custos deverão ser documentadas.

---

# 19. Regras preliminares identificadas

Ainda criaremos um documento específico de regras de negócio, porém algumas já foram identificadas.

### RN-PROD-001

Uma camiseta lisa não poderá ser vendida diretamente no escopo inicial.

---

### RN-PROD-002

Uma camiseta lisa deverá ser consumida por um processo de produção antes de se tornar produto final produzido internamente.

---

### RN-PROD-003

Uma mesma estampa poderá ser aplicada a múltiplas variações.

---

### RN-PROD-004

Um mesmo produto poderá possuir diferentes:

* cores;
* tamanhos;
* modelos;
* estilos.

---

### RN-PROD-005

Produtos com estilos Loja e Tour deverão ser identificáveis separadamente quando representarem itens físicos diferentes.

---

### RN-PROD-006

Um produto final poderá ser produzido internamente ou adquirido pronto.

---

### RN-PROD-007

Unidades do mesmo produto poderão possuir custos de origem diferentes.

---

### RN-PROD-008

Todo SKU deverá ser único.

---

### RN-PROD-009

Um produto utilizado em operações passadas não poderá ser simplesmente apagado.

---

### RN-PROD-010

Preço específico da variação prevalecerá sobre o preço padrão do produto.

---

# 20. Fora do escopo deste módulo

Este documento não especifica ainda:

* quantidade física em estoque;
* reserva de estoque;
* entrada e saída;
* inventário;
* perdas;
* defeitos;
* transferência entre locais;
* produção detalhada;
* consumo de materiais;
* cálculo definitivo do custo de fabricação;
* vendas;
* devoluções;
* cancelamentos;
* sincronização Shopee;
* sincronização Mercado Livre;
* financeiro;
* relatórios.

Esses assuntos serão levantados em módulos próprios.

---

# 21. Pontos ainda em aberto

Os seguintes pontos não bloqueiam esta versão dos requisitos, mas deverão ser definidos antes da modelagem final.

### 1. Estrutura de SKU

Definir o padrão oficial.

Exemplo:

```text
ZDR-NAZ-NMC-TRD-PT-G-TOUR
```

ou uma estrutura mais curta.

---

### 2. Cor da camiseta lisa

A cor é claramente necessária para a operação, embora não tenha aparecido na lista final de atributos da camiseta lisa.

Deverá ser validado no levantamento de estoque/produção.

---

### 3. Estrutura dos temas

Definir se:

```text
Banda
Anime
Artista
```

serão tipos de uma mesma entidade conceitual ou estruturas distintas.

Essa decisão será tomada na modelagem de domínio, não nesta etapa.

---

### 4. Custo de produção

Ainda precisaremos definir como materiais indiretos serão rateados.

Exemplo:

```text
tinta
emulsão
energia
tela
mão de obra
```

---

### 5. Histórico de preços

Ainda precisamos decidir se o ERP deverá manter um histórico formal de todos os preços de venda ou apenas preservar os preços efetivamente utilizados nas vendas.

---

# 22. Critério de conclusão desta etapa

O levantamento de Catálogo e Produtos poderá ser considerado concluído quando o ERP possuir requisitos suficientes para representar:

```text
Categoria
        ↓
Tema
        ↓
Produto
        ↓
Estampa(s)
        ↓
Variação
 ┌──────┼────────┬─────────┐
Cor   Tamanho   Modelo   Estilo
        ↓
       SKU
```

e também:

```text
Camiseta lisa
      ↓
Produção
      ↓
Produto final
```

ou:

```text
Fornecedor
      ↓
Produto pronto
      ↓
Produto final
```

sem perder a origem e o custo de cada operação.
