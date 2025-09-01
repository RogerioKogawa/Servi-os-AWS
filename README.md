**RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS**

DATA: 30/08/2025

EMPRESA: Abstergo Industries

AUTOR: Rogério Kogawa de Moraes

**INTRODUÇÃO**

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Rogério Kogawa de Moraes. O objetivo do projeto foi apresentar a Amazon S3, Amazon Redshift e Amazon Lambda, com a finalidade de realizar diminuição de custos imediatos.

### ETAPA 1 - Amazon S3

**O que faz:**  
Serviço de armazenamento de arquivos e dados na nuvem, altamente escalável e seguro.

**Foco da ferramenta:**  
-  Armazena informações sobre estoque, pedidos e fornecedores de forma centralizada.  
-  Permite integração com sistemas de análise de dados (Redshift).

**Caso de uso:**  
A distribuidora pode ter todos os dados de estoque de medicamentos armazenados e acessíveis para ter um controle do quanto comprar de cada produto, eliminando a necessidade de um servidor local.

### ETAPA 2 - Amazon Redshift

**O que faz:**  
Serviço que analisa uma grande quantidade de dados.

**Foco da ferramenta:**  
- Armazena informações para análises a longo prazo.

**Caso de uso:**  
A distribuidora pode construir gráficos, gerar relatórios e painéis interativos (Power BI) com ferramentas de análise de dados para prever qual o melhor momento de vender um produto ou retirar produtos que não vendem muito.

### ETAPA 3 - Amazon Lambda

**O que faz:**  
Serviço de computação serverless que executa códigos sob demanda sem precisar gerenciar servidores.

**Foco da ferramenta:**  
-  Automatiza processos como envio de relatórios diários, enviando status de estoque, produtos mais vendidos em um período de tempo, recibos, etc.

**Caso de uso:**  
-  Quando o estoque ficar em nível mínimo, é possível automatizar a compra do produto.  
-  Integrando com uma API que monitora o preço de mercado dos produtos vendidos por outras empresas e a demanda, seria possível automatizar a decisão de venda dos produtos pelo melhor preço.
