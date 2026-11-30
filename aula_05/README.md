## Aula 05 - Funções de Busca, Referência e Lógica

Prática de integração de dados entre múltiplas tabelas utilizando funções de busca, referência, cálculos e testes lógicos no Excel.

### O que foi trabalhado

#### Importação e preparação dos dados

- Utilização de uma base já disponível em formato `.xlsx`.
- Trabalho com as tabelas **Orçamento**, **Passaporte**, **Pedidos**, **Cardápio** e **Descontos**.
- Duplicação das tabelas para preservar os dados originais.
- Ajuste dos tipos de dados das colunas para garantir análises corretas.

#### Formatação da planilha

- Aplicação de cores de fundo.
- Padronização de fontes, cores e tamanhos.
- Ajuste de largura das colunas e altura das linhas.
- Conversão dos intervalos em **Tabelas do Excel**.
- Aplicação de estilos visuais utilizando os modelos da própria ferramenta.

#### Estrutura das tabelas

**Orçamento**

- Pedido
- Solicitante
- Código
- Quantidade

**Passaporte**

- Transação
- id_aluno
- Tipo
- Valor (R$)
- Classificação

**Pedidos**

- Pedido
- Fornecedor
- Data do pedido
- Prazo de entrega
- Valor (R$)
- Status

**Cardápio**

- Produto
- Categoria
- Código
- Preço

**Descontos**

- Quantidade mínima
- 1
- 20
- 50
- 100

#### Funções praticadas

**Busca e referência**

- **CORRESP**
  - Procura a posição de um valor em um intervalo.
  - Retorna o número da posição encontrada.

- **ÍNDICE**
  - Retorna um valor localizado em uma posição específica.
  - Geralmente utilizada em conjunto com `CORRESP`.

- **PROCV**
  - Procura um valor na primeira coluna de uma tabela.
  - Retorna informações de outra coluna da mesma linha.

- **PROCH**
  - Procura um valor na primeira linha de uma tabela.
  - Retorna informações de outra linha da mesma coluna.

**Cálculos**

- Multiplicação de quantidade por preço.
  - Utilizada para calcular valores brutos de pedidos.

- Aplicação de descontos.
  - Utilizada para calcular valores finais após redução percentual.

**Funções lógicas**

- **SE**
  - Executa um teste lógico.
  - Retorna um resultado quando a condição é verdadeira e outro quando é falsa.

- **E**
  - Verifica se todas as condições são verdadeiras.
  - Retorna VERDADEIRO ou FALSO.

- **OU**
  - Verifica se pelo menos uma condição é verdadeira.
  - Retorna VERDADEIRO ou FALSO.

**Funções condicionais de análise**

- **CONT.SE**
  - Conta quantos registros atendem a um critério.
  - Retorna a quantidade de ocorrências encontradas.

- **SOMASE**
  - Soma valores que atendem a um critério específico.
  - Retorna o total acumulado dos registros selecionados.

- **MÉDIASE**
  - Calcula a média dos valores que atendem a um critério.
  - Retorna o valor médio do grupo selecionado.

**Participação percentual**

- Cálculo de participação sobre o total.
  - Utilizado para identificar a representatividade de cada classificação em relação ao total analisado.

### Objetivo da aula

Praticar a integração de informações entre tabelas, utilizando funções de busca, referência, cálculos e lógica condicional para enriquecer dados e apoiar análises no Excel.
