# ERP Zé do Rock — Processos de Negócio

| Informação | Definição |
| --- | --- |
| Projeto | ERP Zé do Rock |
| Empresa inicial | Zé do Rock |
| Responsável pelo negócio | Luan Ferreira Lima |
| Versão | 0.2 |
| Status | Em construção e validação |
| Documento relacionado | `requirements-analysis.md` |

> [!IMPORTANT]
> Este documento descreve como a operação deverá funcionar antes de definir telas, banco de dados, APIs ou código. Como a empresa ainda não iniciou as vendas, os processos são fluxos **TO-BE preliminares** e deverão ser validados no uso real.

---

## 1. Convenções do documento

Cada processo será documentado com:

- objetivo;
- responsável;
- evento que inicia o processo;
- condições necessárias antes do início;
- informações necessárias;
- etapas do fluxo principal;
- regras de negócio;
- erros e exceções;
- resultado esperado;
- critérios de conclusão;
- documentos ou comprovantes;
- decisões pendentes.

### 1.1 Termos utilizados

| Termo | Significado |
| --- | --- |
| AS-IS | Processo executado atualmente pela empresa |
| TO-BE | Processo planejado para ser executado no futuro |
| Fluxo principal | Sequência esperada quando não há erros ou exceções |
| Exceção | Situação que exige uma decisão ou um caminho diferente |
| Critério de conclusão | Evidência de que o processo terminou corretamente |

---

## 2. Entrada de materiais de produção

### 2.1 Entrada de camisetas sem estampa

| Informação | Definição |
| --- | --- |
| Tipo | Entrada de material de produção |
| Situação | TO-BE preliminar aprovado |
| Responsável | Luan |
| Frequência | Sempre que uma compra futura for recebida |
| Aplicação no estoque inicial | Não se aplica, pois atualmente não existem camisetas sem estampa em estoque |

#### Objetivo

Receber e registrar corretamente camisetas sem estampa compradas diretamente de fornecedor, preservando sua origem, quantidade, modelo, cor, tamanho, condição física e custo de aquisição.

As camisetas sem estampa serão consideradas materiais porque não serão comercializadas antes da produção.

#### Evento que inicia o processo

O processo começa com o recebimento físico de uma compra de camisetas sem estampa.

O pagamento ou a realização do pedido ao fornecedor, isoladamente, não gera entrada no estoque físico.

#### Condições necessárias antes do início

- compra realizada diretamente com o fornecedor;
- materiais fisicamente recebidos;
- responsável disponível para contar e inspecionar os itens;
- comprovante da compra solicitado ao fornecedor.

> [!NOTE]
> Compras anteriores nem sempre possuem comprovante. A partir das próximas aquisições, Luan solicitará e preservará o comprovante da compra.

#### Informações necessárias

- fornecedor;
- data da compra;
- data do recebimento;
- modelo da camiseta;
- cor;
- tamanho;
- quantidade comprada;
- quantidade recebida;
- valor unitário ou total;
- desconto recebido;
- frete e outros custos da aquisição;
- número ou referência do comprovante, quando disponível;
- condição dos itens;
- divergências encontradas;
- observações relevantes.

#### Fluxo principal

1. Receber as camisetas entregues pelo fornecedor.
2. Localizar o pedido e o comprovante da compra, quando disponíveis.
3. Separar as camisetas por modelo, cor e tamanho.
4. Contar a quantidade recebida de cada combinação.
5. Inspecionar as condições físicas dos itens.
6. Comparar os itens recebidos com a compra realizada.
7. Separar itens incorretos, excedentes, faltantes ou defeituosos.
8. Registrar as divergências encontradas.
9. Calcular o custo de aquisição das quantidades aceitas.
10. Registrar a entrada das quantidades aceitas no estoque físico.
11. Vincular a entrada ao fornecedor e à compra ou ao comprovante disponível.
12. Armazenar as camisetas separadamente por modelo, cor e tamanho.
13. Conferir o saldo registrado com uma nova contagem física.

#### Custo de aquisição

O custo unitário deverá considerar o preço dos itens e os custos necessários para que eles cheguem à empresa:

\[
\text{Custo total da aquisição}
=
\text{valor dos itens}
-
\text{descontos}
+
\text{frete}
+
\text{outros custos da compra}
\]

Quando todos os itens possuírem o mesmo valor:

\[
\text{Custo unitário}
=
\frac{\text{custo total da aquisição}}{\text{quantidade aceita}}
\]

Se a compra contiver itens com preços diferentes, a regra de distribuição dos custos adicionais será definida no processo de custeio.

#### Regras de negócio

1. Cada combinação de modelo, cor e tamanho deverá ser contada e registrada separadamente.
2. Somente itens fisicamente recebidos e aceitos aumentarão o estoque físico.
3. A realização ou o pagamento da compra não aumentará o estoque físico.
4. A quantidade registrada deverá representar o que foi efetivamente recebido, e não apenas o que consta no pedido.
5. Frete, descontos e outros custos da aquisição participarão do custo unitário.
6. Toda entrada deverá preservar sua origem.
7. Uma mesma entrada não poderá ser registrada duas vezes.
8. Camisetas sem estampa não serão cadastradas como produtos prontos para venda.
9. Itens defeituosos não entrarão no saldo normal disponível para produção comercial.
10. O estoque será organizado fisicamente por modelo, cor e tamanho.

#### Tratamento de camisetas defeituosas

Como Luan está aprendendo serigrafia, camisetas recebidas com defeito poderão ser utilizadas em testes de produção.

O tratamento será:

1. identificar o defeito durante a inspeção;
2. separar fisicamente a camiseta dos materiais próprios para produção comercial;
3. registrar sua condição como material para testes;
4. preservar o custo de aquisição;
5. impedir que ela seja considerada disponível para a produção de um produto vendável;
6. registrar posteriormente seu consumo no teste ou treinamento.

O uso para testes não transforma a avaria em consumo normal da produção comercial e não apaga a ocorrência original.

#### Possíveis erros e exceções

| Situação | Tratamento preliminar |
| --- | --- |
| Quantidade recebida menor que a comprada | Registrar somente a quantidade recebida e acompanhar a divergência com o fornecedor |
| Quantidade recebida maior que a comprada | Separar o excedente e confirmar sua origem antes da entrada |
| Modelo, cor ou tamanho incorreto | Separar e decidir com o fornecedor se haverá troca ou aceite |
| Camiseta defeituosa | Separar e registrar como material para testes |
| Compra sem comprovante | Registrar a ausência e solicitar um comprovante ao fornecedor |
| Custo ainda desconhecido | Registrar a entrada com custo pendente e impedir que a pendência passe despercebida |
| Entrada registrada duas vezes | Corrigir por movimentação justificada, preservando o histórico |
| Itens misturados | Separar e contar novamente antes do registro |

#### Resultado esperado

- camisetas aceitas armazenadas por modelo, cor e tamanho;
- quantidade física igual à quantidade registrada;
- custo unitário conhecido ou explicitamente pendente;
- entrada vinculada à sua origem;
- divergências registradas;
- camisetas defeituosas separadas do material comercial e identificadas para testes.

#### Critérios de conclusão

O processo estará concluído quando:

- todas as camisetas recebidas tiverem sido contadas;
- modelo, cor e tamanho tiverem sido conferidos;
- os itens defeituosos estiverem separados;
- as divergências estiverem registradas;
- somente a quantidade aceita tiver entrado no estoque físico;
- o saldo registrado corresponder à contagem física;
- o custo ou sua pendência estiver identificado;
- o comprovante ou a ausência dele estiver registrado;
- os materiais estiverem armazenados no local correto.

#### Documentos ou comprovantes

- comprovante fornecido pelo fornecedor;
- nota fiscal, quando emitida;
- recibo, quando emitido;
- comprovante de pagamento;
- comprovante de frete;
- registro fotográfico de defeitos ou divergências, quando necessário.

#### Decisões pendentes

- definir como os custos adicionais serão distribuídos quando a compra tiver itens com preços diferentes;
- definir por quanto tempo comprovantes e registros fotográficos serão preservados;
- definir a identificação física das áreas de materiais comerciais e materiais para testes.

---

## 3. Entrada inicial de produtos prontos

### 3.1 Camisetas estampadas existentes

| Informação | Definição |
| --- | --- |
| Tipo | Inventário e entrada inicial de produtos prontos |
| Situação | TO-BE preliminar aprovado |
| Responsável | Luan |
| Frequência | Uma vez, durante a implantação inicial do ERP |
| Local de armazenamento | Único local |

#### Objetivo

Contar, identificar e registrar todas as camisetas estampadas que já pertencem à Zé do Rock, formando um saldo inicial confiável de produtos prontos para venda.

O processo deverá preservar a origem e o custo conhecido de cada quantidade, distinguindo camisetas produzidas internamente de camisetas compradas prontas para revenda.

#### Evento que inicia o processo

O processo começa com a definição de uma data para realizar o inventário físico inicial dos produtos prontos.

#### Condições necessárias antes do início

- reunir todas as camisetas estampadas no local de armazenamento;
- interromper temporariamente qualquer retirada, venda ou movimentação durante a contagem;
- preparar um registro provisório para anotar as quantidades conferidas;
- separar informações de custo e origem conhecidas;
- definir uma pessoa responsável pela contagem e conferência.

#### Informações necessárias

- estampa ou arte;
- modelo;
- cor;
- tamanho;
- quantidade física;
- origem: produção própria ou compra para revenda;
- custo unitário conhecido;
- condição do produto;
- local de armazenamento;
- data da contagem;
- observações sobre divergências ou incertezas.

> [!NOTE]
> No estoque atual, todas as camisetas estão prontas para venda, são do modelo tradicional e estão em um único local. A empresa pretende trabalhar futuramente também com os modelos baby look e oversized.

#### Preparação da contagem

Antes de iniciar os registros:

1. reunir todas as camisetas estampadas;
2. organizar primeiro por estampa;
3. dentro de cada estampa, separar por modelo;
4. depois separar por cor;
5. por último, separar por tamanho;
6. manter as peças já contadas fisicamente separadas das peças ainda não contadas.

Essa ordem reduz o risco de contar a mesma camiseta duas vezes ou agrupar variações diferentes.

#### Fluxo principal

1. Definir a data e o horário de corte do inventário inicial.
2. Interromper temporariamente as movimentações de camisetas estampadas.
3. Reunir e organizar todos os produtos conforme estampa, modelo, cor e tamanho.
4. Inspecionar a condição de cada peça.
5. Contar fisicamente cada combinação comercializável.
6. Identificar se cada quantidade teve origem em produção própria ou compra para revenda.
7. Informar o custo conhecido de cada origem.
8. Registrar separadamente as entradas iniciais de cada origem.
9. Associar as entradas à mesma variação quando as camisetas forem comercialmente idênticas.
10. Calcular o custo médio gerencial da variação quando houver custos diferentes.
11. Registrar a quantidade total como estoque físico inicial.
12. Realizar uma segunda contagem de conferência.
13. Comparar a contagem física com o saldo registrado.
14. Corrigir divergências por meio de uma movimentação justificada.
15. Encerrar o inventário e liberar novamente as movimentações.

#### Identificação das variações

Cada combinação de **estampa, modelo, cor e tamanho** representa uma variação comercial diferente.

Exemplo:

| Estampa | Modelo | Cor | Tamanho | Variação |
| --- | --- | --- | --- | --- |
| Iron Maiden | Tradicional | Preta | M | Variação 1 |
| Iron Maiden | Tradicional | Preta | G | Variação 2 |
| Iron Maiden | Baby look | Preta | M | Variação 3 |

O modelo tradicional será utilizado no inventário atual. Baby look e oversized somente serão registrados quando existirem fisicamente ou forem preparados para venda.

As camisetas ainda não possuem etiquetas, códigos ou SKUs. A ausência desses identificadores não impedirá a contagem inicial, mas o padrão de SKU deverá ser definido antes do cadastro definitivo do catálogo.

#### Origem e identidade comercial

A origem não altera automaticamente a identidade do produto vendido.

Se duas camisetas possuírem a mesma estampa, modelo, cor, tamanho, qualidade e apresentação comercial, elas poderão pertencer à mesma variação, mesmo quando uma for produzida internamente e a outra for comprada pronta.

Entretanto, cada entrada deverá manter:

- sua origem;
- sua quantidade;
- seu custo;
- sua data;
- sua referência de produção ou compra, quando existente.

Se houver diferença de qualidade, tecido, modelagem, acabamento, marca ou apresentação percebida pelo cliente, os itens deverão ser tratados como produtos ou variações diferentes.

#### Custo inicial

Como os custos das camisetas existentes são conhecidos, cada entrada inicial deverá registrar o custo correspondente à sua origem.

Quando quantidades comercialmente idênticas possuírem custos unitários diferentes, o MVP utilizará preliminarmente o custo médio ponderado móvel para fins gerenciais:

\[
\text{Custo médio}
=
\frac{(Q_1 \times C_1) + (Q_2 \times C_2) + \ldots + (Q_n \times C_n)}{Q_1 + Q_2 + \ldots + Q_n}
\]

Em que:

- \(Q\) representa a quantidade de uma entrada;
- \(C\) representa o custo unitário daquela entrada.

Exemplo:

- 5 camisetas produzidas internamente a R$ 20,00 cada;
- 5 camisetas compradas prontas a R$ 30,00 cada.

\[
\text{Custo médio}
=
\frac{(5 \times 20) + (5 \times 30)}{10}
=
R\$ 25,00
\]

Essa regra servirá à análise gerencial do MVP e deverá ser validada com a contabilidade antes de qualquer uso fiscal ou contábil.

#### Regras de negócio

1. Somente camisetas fisicamente existentes serão incluídas no estoque inicial.
2. Cada combinação de estampa, modelo, cor e tamanho será contada separadamente.
3. Todas as camisetas atuais serão inicialmente classificadas como prontas para venda.
4. O estoque inicial será registrado com uma data de corte definida.
5. Não poderá haver movimentação física durante a contagem sem que ela seja identificada.
6. A origem de cada quantidade deverá ser preservada sempre que conhecida.
7. Produção própria e compra para revenda gerarão entradas distintas.
8. Itens comercialmente idênticos poderão compartilhar a mesma variação.
9. Diferenças percebidas pelo cliente exigirão produtos ou variações distintas.
10. O custo informado deverá corresponder à origem da quantidade.
11. O saldo inicial não poderá ser alterado silenciosamente após sua confirmação.
12. Correções posteriores deverão ser registradas como ajustes de inventário justificados.
13. Produtos futuros nos modelos baby look e oversized não serão cadastrados como estoque enquanto não existirem fisicamente.

#### Possíveis erros e exceções

| Situação | Tratamento preliminar |
| --- | --- |
| Mesma camiseta contada duas vezes | Repetir a contagem e corrigir por ajuste justificado se o inventário já tiver sido confirmado |
| Tamanhos agrupados | Separar fisicamente e refazer a contagem por tamanho |
| Origem desconhecida | Registrar a origem como pendente, sem inventar informação |
| Custo conhecido, mas sem comprovante | Registrar o custo informado e marcar a ausência de comprovante |
| Custo desconhecido | Registrar a quantidade com custo pendente e incluir o produto no relatório de custos ausentes |
| Dúvida entre duas estampas semelhantes | Suspender o registro até identificar corretamente a arte |
| Diferença de qualidade na mesma combinação | Separar os itens e avaliar uma identificação comercial distinta |
| Produto encontrado após o encerramento | Registrar uma entrada ou ajuste posterior com justificativa e data real |
| Produto deixa de estar próprio para venda | Retirar do disponível por movimentação justificada, preservando o histórico |

#### Resultado esperado

- todas as camisetas estampadas existentes identificadas;
- variações separadas por estampa, modelo, cor e tamanho;
- quantidades físicas registradas corretamente;
- origem e custo preservados;
- saldo inicial disponível para venda;
- inexistência de peças contadas duas vezes;
- divergências e informações pendentes visíveis.

#### Critérios de conclusão

O processo estará concluído quando:

- todas as camisetas estampadas tiverem sido organizadas e contadas;
- uma segunda contagem tiver sido realizada;
- cada combinação comercializável estiver identificada separadamente;
- todas as quantidades estiverem classificadas por origem conhecida ou pendente;
- todos os custos estiverem registrados ou explicitamente marcados como pendentes;
- o estoque físico corresponder ao saldo inicial registrado;
- nenhuma movimentação realizada durante a contagem estiver sem registro;
- o inventário inicial estiver confirmado pelo responsável.

#### Documentos ou evidências

- registro da contagem física;
- comprovantes de compras, quando existentes;
- informações das produções realizadas;
- registros de custos conhecidos;
- fotografias para identificação das estampas, quando necessário;
- registro final de confirmação do inventário.

#### Modelo para a contagem inicial

| Estampa | Modelo | Cor | Tamanho | Quantidade | Origem | Custo unitário | Condição | Observação |
| --- | --- | --- | --- | ---: | --- | ---: | --- | --- |
| A preencher | Tradicional | A preencher | A preencher | 0 | Produção própria ou revenda | R$ 0,00 | Pronta para venda | — |

#### Decisões pendentes

- definir o padrão de SKU das variações;
- confirmar com a contabilidade o método de avaliação do estoque;
- definir como comprovar custos antigos sem documento;
- avaliar se produtos de origens diferentes possuem exatamente a mesma qualidade e apresentação comercial;
- definir o procedimento de etiquetagem e identificação física dos produtos.
