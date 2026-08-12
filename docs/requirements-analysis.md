# ERP Zé do Rock — Análise de Requisitos do Negócio

| Informação | Definição |
| --- | --- |
| Projeto | ERP Zé do Rock |
| Empresa inicial | Zé do Rock |
| Tipo de operação | Loja virtual de camisetas e produção por serigrafia |
| Fase do negócio | Preparação para o início das vendas |
| Responsável pelo negócio | Luan Ferreira Lima |
| Versão | 1.0 |
| Status | Análise inicial consolidada |
| Data da consolidação | 12 de agosto de 2026 |

> [!IMPORTANT]
> Este documento descreve o negócio, seus processos, objetivos, regras e limites iniciais. Ele não define telas, banco de dados, APIs, classes ou decisões de implementação. Os fluxos operacionais serão detalhados posteriormente em `business-processes.md`.

---

## 1. Contexto da empresa

### 1.1 Identificação

A Zé do Rock é uma loja virtual de camisetas em preparação para o início das vendas. A empresa atuará inicialmente por marketplaces e trabalhará com dois tipos de mercadoria:

- camisetas produzidas internamente por serigrafia;
- camisetas prontas adquiridas para revenda.

O ERP será desenvolvido primeiro para atender à operação real da Zé do Rock. Depois de validado no uso diário, o projeto poderá evoluir para um produto comercial, sem que essa possibilidade aumente o escopo da primeira versão.

### 1.2 Momento do negócio

A empresa ainda não iniciou as vendas. Portanto, o ERP não substituirá um processo comercial consolidado: ele ajudará a criar uma operação inicial organizada, rastreável e preparada para crescer.

As regras descritas neste documento são decisões iniciais. Elas deverão ser avaliadas novamente após os primeiros meses de operação real.

### 1.3 Participantes

| Participante | Papel no negócio | Acesso ao ERP no MVP |
| --- | --- | --- |
| Luan | Administração e execução da operação | Administrador e único usuário |
| Pai de Luan | Investidor | Sem acesso ao sistema |

---

## 2. Operação atual e operação planejada

### 2.1 Operação atual

A empresa está na fase de estruturação. Já existem investimentos, equipamentos, materiais e atividades de preparação da produção, mas ainda não há histórico real de pedidos, vendas, devoluções ou conciliação com marketplaces.

Consequentemente:

- as regras de estoque e produção ainda não foram testadas em volume real;
- os custos dos produtos precisam ser organizados antes das vendas;
- os processos de pedido, envio, devolução e fechamento financeiro serão inicialmente manuais;
- os indicadores comerciais só poderão ser validados depois do início da operação.

### 2.2 Operação planejada

A operação inicial deverá seguir esta sequência geral:

1. cadastrar materiais, produtos, variações e fornecedores;
2. registrar o estoque inicial e a origem de cada quantidade;
3. registrar compras e entradas posteriores;
4. produzir camisetas para estoque ou sob demanda;
5. registrar materiais consumidos, produtos gerados e perdas de produção;
6. anunciar os produtos nos marketplaces;
7. registrar manualmente os pedidos e seus itens;
8. reservar estoque quando o pagamento for aprovado;
9. preparar e enviar os pedidos;
10. reduzir o estoque físico no momento do envio;
11. acompanhar entrega, cancelamento, extravio e devolução;
12. registrar taxas, frete, recebimentos, custos e despesas;
13. conferir estoque e movimentações;
14. realizar o fechamento financeiro mensal;
15. calcular uma proposta de lucro distribuível para confirmação manual.

---

## 3. Problemas atuais

Como as vendas ainda não começaram, os problemas atuais estão relacionados principalmente à preparação da operação:

- ausência de processos operacionais documentados;
- falta de um histórico centralizado de investimentos, compras, materiais, produtos e custos;
- necessidade de critérios claros para diferenciar investimento, equipamento, material, custo, despesa e perda;
- dificuldade para explicar a origem e o destino de cada quantidade em estoque;
- custos de produção e revenda ainda não consolidados por produto;
- inexistência de um procedimento validado para conferência de estoque;
- ausência de histórico real para validar regras financeiras e comerciais.

---

## 4. Riscos previstos

Com o início das vendas, a empresa estará exposta aos seguintes riscos:

- anunciar ou vender um item sem saldo disponível;
- vender a mesma unidade em canais diferentes;
- esquecer de registrar entradas, reservas, saídas, perdas ou devoluções;
- alterar uma quantidade sem preservar o motivo e o histórico;
- confundir estoque físico, reservado e disponível;
- devolver ao estoque disponível um produto retornado sem inspeção;
- tratar consumo normal de produção como perda ou extravio;
- vender produtos sem conhecer seus custos principais;
- calcular resultado sem considerar taxas, fretes, descontos, impostos ou devoluções;
- confundir faturamento, valor a receber, saldo disponível e lucro;
- distribuir recursos ainda não recebidos ou necessários para obrigações futuras;
- depender por tempo indeterminado de controles paralelos;
- considerar regras teóricas como definitivas antes de validá-las na operação real.

---

## 5. Usuários e responsabilidades

### 5.1 Usuário do MVP

Luan será o único usuário do ERP no MVP e acumulará as atividades administrativas, comerciais, operacionais e de conferência.

### 5.2 Responsabilidades iniciais

- cadastrar e manter produtos, variações, materiais e fornecedores;
- registrar compras, investimentos, despesas e custos;
- registrar entradas e movimentações de estoque;
- registrar produção e consumo de materiais;
- cadastrar manualmente pedidos recebidos nos marketplaces;
- atualizar pagamento, preparação, envio, entrega e ocorrências pós-venda;
- inspecionar produtos devolvidos e decidir seu destino;
- realizar conferências físicas de estoque;
- conciliar mensalmente os valores registrados com os marketplaces;
- revisar e confirmar o fechamento mensal.

### 5.3 Limites de acesso

O investidor não precisará acessar o ERP no MVP. Múltiplos usuários, perfis e permissões serão considerados somente quando uma necessidade operacional real surgir.

---

## 6. Processos que precisam ser controlados

| Processo | Finalidade | Prioridade no MVP |
| --- | --- | --- |
| Produtos e variações | Identificar cada item comercializável | Essencial |
| Materiais | Controlar insumos utilizados na produção | Essencial |
| Fornecedores | Identificar a origem das aquisições | Essencial |
| Compras e entradas | Registrar aquisição, custo e entrada de itens | Essencial |
| Estoque | Controlar saldos físico, reservado e disponível | Essencial |
| Movimentações | Explicar toda alteração de quantidade | Essencial |
| Produção | Transformar materiais em produtos prontos com rastreabilidade | Essencial |
| Pedidos | Acompanhar o processo comercial até sua conclusão | Essencial |
| Pagamentos | Diferenciar valores pendentes, aprovados, recebidos e estornados | Essencial |
| Envios | Acompanhar preparação, envio, entrega e extravio | Essencial |
| Cancelamentos | Liberar reservas ou registrar retorno conforme a etapa do pedido | Essencial |
| Devoluções | Acompanhar solicitação, recebimento, inspeção e destino | Essencial |
| Custos | Identificar o custo principal dos produtos e das vendas | Essencial |
| Despesas | Registrar gastos operacionais do período | Essencial |
| Investimentos | Preservar o histórico de recursos aplicados no negócio | Essencial |
| Equipamentos | Registrar bens utilizados na operação e produção | Complementar |
| Fechamento mensal | Apurar resultado, valores a receber e lucro distribuível | Essencial |
| Distribuição de resultado | Apresentar uma proposta para confirmação manual | Complementar |

---

## 7. Informações necessárias

As informações abaixo representam necessidades do negócio. A organização técnica desses dados será decidida somente depois do mapeamento dos processos.

### 7.1 Produtos e variações

- nome e descrição do produto;
- origem: produção própria ou revenda;
- categoria;
- estampa ou arte, quando aplicável;
- modelo, cor e tamanho;
- identificador interno único da variação;
- preço de venda;
- custo principal conhecido;
- situação comercial: ativo ou inativo.

Uma combinação comercializável de tamanho, cor, modelo e estampa deverá ser distinguível das demais.

### 7.2 Materiais

- identificação e categoria do material;
- unidade de medida;
- quantidade física;
- custo de aquisição;
- fornecedor e origem;
- situação de uso.

Camisetas sem estampa serão materiais de produção, pois não serão vendidas dessa forma.

### 7.3 Fornecedores e compras

- fornecedor;
- data da compra;
- itens e quantidades adquiridas;
- valores unitário e total;
- custos adicionais da aquisição;
- situação do pagamento;
- comprovante ou referência de origem, quando existir;
- data de recebimento.

### 7.4 Estoque e movimentações

- item movimentado;
- quantidade e unidade de medida;
- tipo da movimentação;
- motivo;
- data e responsável;
- origem ou processo relacionado;
- saldo resultante;
- observação, quando necessária.

Motivos distintos deverão ser preservados, pelo menos para:

- compra ou entrada inicial;
- consumo normal de produção;
- produção concluída;
- perda de produção;
- avaria;
- extravio;
- envio ao cliente;
- retorno aprovado de devolução;
- descarte;
- ajuste de inventário.

### 7.5 Produção

- produto e variação produzidos;
- quantidade planejada e quantidade concluída;
- finalidade: estoque ou atendimento de pedido;
- materiais utilizados e respectivas quantidades;
- perdas ocorridas e seus motivos;
- datas de início e conclusão;
- custo estimado da produção;
- observações necessárias para rastreabilidade.

### 7.6 Pedidos

- identificação do pedido no canal de venda;
- marketplace de origem;
- datas relevantes;
- itens, variações, quantidades e preços;
- descontos;
- situação geral do pedido;
- situação do pagamento;
- situação do envio;
- dados necessários para entrega;
- ocorrências de cancelamento, extravio ou devolução.

### 7.7 Financeiro

- valor bruto dos produtos;
- frete cobrado do cliente;
- descontos;
- taxas reais cobradas por venda;
- custo do frete suportado pela empresa;
- custo dos produtos vendidos;
- custo de embalagem;
- impostos estimados ou apurados;
- valor líquido previsto;
- valor a receber;
- valor efetivamente recebido;
- data de liberação do valor;
- estornos e reembolsos;
- despesas operacionais;
- perdas do período;
- investimentos e origem dos recursos.

---

## 8. Regras de negócio consolidadas

### 8.1 Produtos, materiais e produção

1. A empresa trabalhará com produção própria e revenda.
2. Camisetas sem estampa serão tratadas como materiais de produção.
3. Tamanho, cor, modelo e estampa identificarão a variação comercializável.
4. A produção poderá ocorrer para formação de estoque ou sob demanda.
5. Materiais e produtos prontos poderão compartilhar o controle de movimentações, mas terão categorias, unidades e comportamentos diferentes.
6. A produção deverá registrar materiais consumidos, produtos concluídos e perdas ocorridas.
7. Consumo normal de material não será classificado como perda.
8. Extravio será apenas um dos motivos possíveis de redução de estoque.

### 8.2 Saldos de estoque

O ERP deverá distinguir:

- **estoque físico:** quantidade realmente armazenada;
- **estoque reservado:** quantidade comprometida com pedidos pagos e ainda não enviados;
- **estoque disponível:** quantidade que ainda pode ser vendida.

A relação inicial será:

\[
\text{Estoque disponível} = \text{Estoque físico} - \text{Estoque reservado}
\]

Haverá apenas um local de armazenamento no MVP.

### 8.3 Reserva e saída

| Evento | Estoque físico | Estoque reservado | Estoque disponível |
| --- | --- | --- | --- |
| Pedido criado sem pagamento aprovado | Não altera | Não altera | Não altera |
| Pagamento aprovado | Não altera | Aumenta | Diminui |
| Pedido enviado | Diminui | Diminui | Não altera |
| Cancelamento antes do envio | Não altera | Diminui | Aumenta |
| Retorno aprovado para revenda | Aumenta | Não altera | Aumenta |

Regras adicionais:

- pedido sem pagamento aprovado não reservará estoque;
- pagamento aprovado reservará os itens;
- o estoque físico será reduzido somente no envio;
- não haverá pagamento na entrega no MVP;
- toda movimentação deverá possuir origem ou justificativa;
- correções de quantidade não poderão apagar o histórico anterior.

### 8.4 Ciclos do pedido

Pedido, pagamento e envio representam processos relacionados, mas diferentes.

| Ciclo | Situações iniciais previstas |
| --- | --- |
| Pedido | Criado, confirmado, em preparação, concluído ou cancelado |
| Pagamento | Pendente, aprovado, recusado, estornado ou reembolsado |
| Envio | Aguardando envio, enviado, entregue, devolvido ou extraviado |

O pedido será considerado uma venda concluída quando a entrega for confirmada. Os nomes e transições exatas serão refinados no mapeamento do processo.

### 8.5 Cancelamentos

- cancelamento antes do envio liberará a reserva, sem criar uma entrada física;
- se o produto já tiver sido enviado, seu retorno deverá ser acompanhado antes de qualquer alteração no estoque disponível;
- reembolso e movimentação física serão tratados separadamente;
- todo cancelamento deverá preservar motivo, data e situação financeira correspondente.

### 8.6 Devoluções

- o processo de devolução começa quando o cliente solicita a devolução no marketplace;
- o estoque não será alterado apenas pela solicitação;
- o recebimento do produto será registrado manualmente;
- todo item devolvido deverá ser inspecionado antes de voltar ao estoque disponível;
- o destino poderá ser revenda, avaria, descarte, reparo, extravio ou análise;
- somente itens aprovados para revenda retornarão ao estoque disponível;
- não haverá devolução parcial de pedido no MVP.

### 8.7 Taxas e frete

- as taxas reais serão registradas por venda;
- a responsabilidade e o custo do frete dependerão do canal e do pedido;
- o ERP deverá distinguir frete cobrado do cliente, frete subsidiado pelo canal e custo efetivamente suportado pela empresa.

### 8.8 Resultado estimado da venda

O resultado estimado de uma venda deverá considerar:

\[
\begin{aligned}
\text{Resultado estimado da venda} ={}&
\text{valor dos produtos} \\
&+ \text{frete cobrado do cliente} \\
&- \text{descontos} \\
&- \text{taxas da venda} \\
&- \text{custo dos produtos} \\
&- \text{embalagem} \\
&- \text{frete pago pela empresa} \\
&- \text{impostos estimados da venda}
\end{aligned}
\]

Esse resultado é uma estimativa gerencial e não substitui o lucro contábil oficial.

### 8.9 Fechamento mensal

O fechamento será mensal e deverá:

1. consolidar as vendas concluídas no período;
2. considerar custos, taxas, descontos, fretes e impostos;
3. considerar despesas operacionais, perdas, cancelamentos e devoluções;
4. conciliar valores previstos e efetivamente recebidos;
5. distinguir valores recebidos, retidos e ainda a liberar;
6. identificar obrigações pendentes;
7. preservar a reserva de caixa definida pela empresa;
8. calcular uma proposta de lucro distribuível;
9. exigir confirmação manual antes de registrar retiradas.

### 8.10 Distribuição de resultados

A distribuição será calculada sobre o lucro distribuível confirmado, nunca sobre o faturamento bruto.

Depois de impostos, despesas, obrigações e reserva de caixa:

- 40% serão destinados ao pai de Luan;
- 40% serão destinados a Luan;
- 20% serão destinados ao reinvestimento no negócio.

O ERP deverá apenas calcular e registrar a proposta e sua confirmação. Não haverá transferência automática de valores no MVP.

---

## 9. Objetivos dos primeiros três meses

O objetivo da primeira fase é preparar e validar uma operação organizada, e não construir um ERP abrangente antes das primeiras vendas.

Ao final dos três primeiros meses de uso, a empresa deverá conseguir:

- identificar todos os produtos ativos e suas variações;
- conhecer a origem das quantidades em estoque;
- distinguir estoque físico, reservado e disponível;
- rastrear as movimentações relevantes de materiais e produtos;
- registrar produção própria e aquisição para revenda;
- registrar manualmente todos os pedidos dos marketplaces;
- identificar os custos principais de cada produto ativo;
- calcular o resultado estimado das vendas;
- executar e conferir um fechamento mensal;
- consultar os quatro relatórios iniciais definidos para o MVP.

---

## 10. Indicadores de sucesso

| Indicador | Meta inicial | Verificação |
| --- | ---: | --- |
| Produtos ativos cadastrados corretamente | 100% | Comparação com os produtos anunciados e disponíveis |
| Variações ativas com identificador único | 100% | Verificação do catálogo |
| Estoque com origem registrada | 100% | Conferência das entradas e movimentações |
| Vendas registradas | 100% | Comparação com os pedidos dos marketplaces |
| Produtos ativos com custo principal conhecido | 100% | Relatório de produtos sem custo |
| Movimentações relevantes sem justificativa | 0 | Consulta ao histórico de movimentações |
| Diferença entre estoque físico e registrado | 0 unidade | Inventário físico periódico |
| Divergências financeiras sem explicação | 0 | Conciliação mensal |
| Fechamentos mensais conferidos | 100% | Confirmação do fechamento |
| Tempo para registrar uma venda manual | Medir no primeiro mês | Cronometrar amostras reais e definir meta posterior |

---

## 11. Escopo do MVP

O MVP compreenderá o controle manual e centralizado de:

1. produtos e variações;
2. materiais de produção;
3. fornecedores;
4. compras e entradas;
5. estoque físico, reservado e disponível;
6. movimentações e ajustes rastreáveis;
7. produção para estoque e sob demanda;
8. pedidos e itens vendidos;
9. pagamentos, envios, cancelamentos e devoluções;
10. taxas e fretes por venda;
11. custos principais dos produtos;
12. despesas operacionais;
13. investimentos;
14. fechamento financeiro mensal;
15. proposta manual de distribuição do lucro;
16. relatórios iniciais definidos neste documento.

### 11.1 Premissas do MVP

- uma única empresa;
- um único usuário administrador;
- um único local de armazenamento;
- vendas realizadas somente por marketplaces;
- lançamentos e atualizações inseridos manualmente;
- ausência de pagamento na entrega;
- ausência de devolução parcial;
- conferência humana para estoque, devoluções e fechamento financeiro;
- uso gerencial, sem substituir sistemas fiscais, contábeis ou dos marketplaces.

### 11.2 Relatórios iniciais

| Relatório | Pergunta respondida |
| --- | --- |
| Posição atual do estoque | O que existe fisicamente, o que está reservado e o que pode ser vendido? |
| Histórico de movimentações | Por que e quando cada quantidade foi alterada? |
| Produtos sem custo definido | Quais produtos ainda não possuem custo principal confiável? |
| Resumo de investimentos | Quanto foi aplicado no negócio e qual foi a finalidade? |

---

## 12. Fora do escopo

Não pertencem ao MVP:

- integração automática com Shopee, Mercado Livre ou outros marketplaces;
- sincronização automática de anúncios ou estoque;
- importação automática de pedidos;
- emissão de nota fiscal;
- cálculo tributário completo;
- escrituração ou integração contábil;
- aplicativo mobile nativo;
- múltiplas empresas;
- múltiplos depósitos;
- múltiplos usuários e permissões avançadas;
- pagamento na entrega;
- devolução parcial de pedido;
- automação logística;
- previsão de demanda;
- produção industrial avançada;
- depreciação contábil de equipamentos;
- transferência ou distribuição automática de valores;
- módulo contábil completo de contas a pagar e a receber;
- recursos definidos apenas para uma futura comercialização do ERP.

---

## 13. Glossário do negócio

| Termo | Definição adotada pela Zé do Rock |
| --- | --- |
| Produto | Item que a empresa oferece para venda ao cliente. Pode ser produzido internamente ou adquirido para revenda. |
| Variação | Combinação comercializável de características como tamanho, cor, modelo e estampa. |
| SKU | Identificador interno único de uma variação comercializável. O padrão de composição ainda será definido. |
| Material | Insumo utilizado na produção e não vendido diretamente nessa forma, como camiseta sem estampa, tinta ou embalagem. |
| Produto pronto | Item concluído e apto a ser vendido, sujeito à disponibilidade em estoque. |
| Ferramenta | Item de apoio utilizado no trabalho e não incorporado ao produto vendido. |
| Equipamento | Bem utilizado na operação ou produção por um período prolongado. |
| Investimento | Recurso aplicado para estruturar, manter capacidade futura ou ampliar o negócio. |
| Compra | Aquisição de materiais, produtos, equipamentos ou outros itens de um fornecedor. |
| Estoque físico | Quantidade realmente existente no local de armazenamento. |
| Estoque reservado | Quantidade comprometida com pedidos cujo pagamento foi aprovado e que ainda não foram enviados. |
| Estoque disponível | Quantidade física ainda livre para venda. |
| Movimentação de estoque | Registro rastreável de um acontecimento que altera ou explica uma quantidade. |
| Entrada | Movimentação que acrescenta quantidade física ao estoque. |
| Saída | Movimentação que reduz a quantidade física do estoque. |
| Ajuste de inventário | Correção justificada de uma divergência entre a quantidade física e a registrada, sem apagar o histórico. |
| Consumo de produção | Uso normal de um material para produzir um item. Não representa uma perda. |
| Perda de produção | Material ou produto inutilizado por falha durante a fabricação. |
| Avaria | Dano que impede ou limita a venda normal de um item. |
| Extravio | Desaparecimento de um item durante armazenamento, movimentação ou transporte. |
| Pedido | Processo comercial recebido de um marketplace, desde seu registro até conclusão ou cancelamento. |
| Venda concluída | Pedido cuja entrega ao cliente foi confirmada. |
| Cancelamento | Interrupção do pedido antes de sua conclusão, com efeitos determinados pela etapa do pagamento e do envio. |
| Devolução | Processo iniciado pela solicitação do cliente e concluído após retorno, inspeção e definição do destino do item. |
| Receita | Valor gerado pelas vendas, recebido ou a receber. |
| Faturamento bruto | Soma dos valores brutos das vendas reconhecidas em determinado período. |
| Valor a receber | Valor que o marketplace ainda deverá liberar para a empresa. |
| Valor recebido | Recurso efetivamente recebido pela empresa. |
| Custo | Gasto relacionado à aquisição, produção ou realização de uma venda. |
| Despesa | Gasto necessário à operação, sem vínculo direto obrigatório com um produto específico. |
| Resultado estimado da venda | Receita da venda menos custos, descontos, taxas, frete e impostos considerados pelo ERP. |
| Resultado do período | Resultado das vendas menos despesas, perdas e demais ajustes do período. |
| Reserva de caixa | Valor preservado para obrigações, devoluções, despesas e imprevistos antes de qualquer distribuição. |
| Lucro distribuível | Parcela confirmada do resultado que pode ser distribuída depois das obrigações e da reserva de caixa. |
| Reinvestimento | Parcela do lucro distribuível mantida no negócio para financiar seu desenvolvimento. |
| Canal de venda | Marketplace onde o pedido foi realizado. |
| Conciliação | Comparação entre pedidos, taxas, valores previstos e valores efetivamente liberados pelo marketplace. |

---

## 14. Decisões pendentes

As questões abaixo não impedem o início do mapeamento dos processos, mas deverão ser resolvidas antes da implementação dos recursos correspondentes.

| Tema | Decisão pendente | Momento recomendado |
| --- | --- | --- |
| SKU | Definir o padrão de identificação das variações | Durante o processo de cadastro de produtos |
| Unidades de medida | Definir quais unidades serão aceitas para cada tipo de material | Durante o processo de entrada de materiais |
| Consumo de tinta | Definir se o consumo será real, estimado por produção ou incorporado por ficha técnica | Durante o processo de produção |
| Situações do pedido | Confirmar nomes, transições e exceções do ciclo completo | Durante o processo de venda |
| Custos | Definir critérios de rateio de custos indiretos e perdas de produção | Durante o processo de custeio |
| Impostos | Definir como estimar e depois conciliar impostos | Com orientação contábil, antes do fechamento financeiro |
| Reserva de caixa | Definir valor mínimo ou regra de cálculo | Antes da primeira distribuição de resultado |
| Prejuízo | Definir como resultados negativos afetam meses seguintes | Antes da primeira distribuição de resultado |
| Prazo pós-venda | Definir quando uma venda deixa de ser considerada sujeita a devolução para fins de distribuição | Antes da primeira distribuição de resultado |
| Backup | Definir frequência, retenção e procedimento de restauração | Antes do uso do ERP como fonte principal |

> [!NOTE]
> Decisões financeiras e tributárias deverão ser validadas com um profissional de contabilidade antes de serem tratadas como regras definitivas da empresa.

---

## 15. Critérios para encerrar os controles paralelos

O ERP poderá se tornar a fonte principal de controle depois que todos os critérios abaixo forem atendidos:

- um mês completo de operação registrado;
- 100% das vendas do período registradas;
- 100% das movimentações relevantes identificadas;
- nenhum produto ativo sem custo principal conhecido;
- estoque físico igual ao estoque registrado;
- fechamento mensal conferido com os marketplaces;
- nenhuma divergência financeira sem explicação;
- backup e restauração testados com sucesso.

O atendimento desses critérios representa validação inicial do ERP, não o encerramento de sua evolução.

---

## 16. Próxima etapa

A próxima entrega será o arquivo `business-processes.md`.

O primeiro processo a ser detalhado será **entrada inicial de estoque**, em dois cenários:

1. entrada de camisetas sem estampa, tratadas como materiais de produção;
2. entrada de camisetas prontas adquiridas para revenda.

Cada processo deverá registrar:

- objetivo;
- responsável;
- evento que inicia o processo;
- informações necessárias;
- etapas executadas;
- possíveis erros e exceções;
- resultado esperado;
- forma de conferência;
- documentos ou comprovantes envolvidos;
- dúvidas ainda existentes.

Somente depois do mapeamento dos processos serão definidos requisitos funcionais, critérios de aceite e decisões técnicas de implementação.
