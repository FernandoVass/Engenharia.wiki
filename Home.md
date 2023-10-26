## UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ

<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td>
<img
src=https://github.com/FernandoVass/Engenharia/blob/main/BRASAO_UNO_AZUL.png align=right
width="70"
height="85"/>
</td>
</tr>
<tr>
</tbody>

## ESCOLA POLITÉCNICA
## ENGENHARIA DE SOFTAWRARE

# Título: "SISTEMA DE CONTROLE DE ESTOQUE DE FERRAMENTAS - SCEF"

## Equipe: 
**Fernando Vassoler Nunes**

## Chapecó, 04 de Outubro de 2023

***

# 1. Introdução
## 1.1 Resumo do Projeto (Descrição textual)
**1.1.1(Descrição textual)**
O sistema se inicia quando chega os produtos para o estoque. O estoquista registra os produtos no sistema. Após a chegada do cliente o caixa tem 2 opções, passar a compra do cliente ou 
consultar o estoque do sistema para algum pedido que o cliente não encontre na loja. Caso não tenha o produto na loja mas tenha no estoque o caixa pede para o estoquista buscar o produto.
Após a compra o sistema encerra o procedimento de baixas. E o cliente sai com sua compra.

**1.1.2 Características gerais do "Sistema de Estoque de Ferramentas - SCEF".**
   Sistema de:
 - Controle de mercadorias;
 - Vendas totais;
 - Produtos mais ou menos vendidos;
 - Produtos em estoque;
 - Alerta de reposição de mercadorias;

## 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de
software)
**JavaScript:**
> IDE: Visual Studio Code.
> Frameworks: React para desenvolvimento de interfaces de usuário interativas.
> Gerenciador de pacotes: npm (Node Package Manager) para gerenciar dependências.
> Banco de dados: MySQL.

**Desenvolvedor/es:**
Desenvolvedor Full Stack, Desenvolvedor Mobile, Desenvolvedor de Banco de
Dados, Gerente de Projeto, Engenheiro-Arquiteto de Software, Analista de Testes,
com único desenvolvedor assumindo estes múltiplos papéis.

## 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
1. Operação em Computadores:
> Hardware: Processador Intel Core i5, 8 GB de RAM, disco rígido de 500 GB.
> Sistema Operacional: Windows 10, macOSX, Ubuntu Linux.
> Navegador Web: Google Chrome, Mozilla Firefox, Microsoft Edge.
> Banco de Dados: MySQL.
> Linguagens de Programação: Python, JavaScript, Ruby.
 Frameworks e Bibliotecas: Django (Python), React (JavaScript), Ruby on Rails
(Ruby).
2. Operação para Servidores Web:
> Hardware: Servidores em nuvem.
> Sistema Operacional: Linux Ubuntu Server.
> Servidor Web: Nginx, Apache.
&gt; Banco de Dados: MySQL.
&gt; Linguagens de Programação: Python, JavaScript, Ruby.
&gt; Frameworks e Bibliotecas: Django (Python), Node.js (JavaScript), Ruby on Rails
(Ruby).
A plataforma de operação deve ser suficiente para atender a uma variedade de
dispositivos, garantindo a acessibilidade e a usabilidade do sistema para o maior
número possível de usuários.

## 1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)

## 1.5 Perspectiva do produto

### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)

**Modo de operação baseado em interface gráfica de usuário (GUI):** o sistema é acessado por meio de uma interface gráfica interativa, como botões, menus e janelas.
Exemplo: selecionar itens do menu, passar a compra e visualizar o estoque.

### 1.5.2 Requisitos de adaptação ao ambiente (Aspectos legais para aderência a legislação,
ambiente de operação crítica como indústria, automação, protocolos de comunicação
específicos)

## 1.6 Funções do produto (Funções básicas, R1.1 ..., R1.2 ... No geral, o que o sistema deve fazer?)
 - R1.0 Obter valor total no dia.
 - R1.1 Melhorar eficiência do estoque, evitando falta de produtos ou excesso produtos.
 - R1.2 Consultar produtos retidos no estoque.
 - R1.3 Relatório mensal de vendas, exemplo: produto mais vendido, produto menos vendido, produto em crescimento, produto em descendência.
 - R1.4 Entrada de produtos em estoque.
 - R1.5 Qual funcionário deu entrada no estoque.
 - R1.6 Qual funcionário deu saída do produto.
 - R1.7 Quantidade de produtos que estão na loja.
 - R1.8 Produto em falta no estoque.
 - R1.9 Produtos em excesso no estoque.
 - R1.10 Número de compras feitas.
 - R1.11 Média de compra por cliente.

## 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades
no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
## Principais características dos grupos de usuários esperados:

<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!--
Aplicando Azul Marinho em todo o conteúdo da tabela -->;
<thead style="width: 25%; border: 2px solid black;">
<th style="width: 25%; border: 2px solid black;">
Usuários
</th>
<th style="width: 25%; border: 2px solid black;">
Descrição
</th>
</thead>
<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td style="'Width: 25%; border: 2px solid black;">
Clientes:
</td>
<td style="width: 25%; border: 2px solid black;">
Os usuários finais que acessam o sistema para fazer pedidos de
lanches. Os clientes terão acesso a funcionalidades específicas do sistema, como
visualizar o cardápio, fazer pedidos, acompanhar o status dos pedidos e fazer
pagamentos. Os clientes podem usar o sistema com frequência variável,
dependendo de sua preferência e necessidade de fazer pedidos de lanches.
Podem variar em nível de instrução, desde usuários com nível básico, até usuários
com nível de instrução mais elevado. Conhecimento básico sobre o processo de
fazer pedidos de lanches, como selecionar itens, personalizar pedidos e
acompanhar o status dos pedidos.
</td>
</tr>

<tr>
<td style="width: 25%; border: 2px solid black;">
Atendentes/Cozinheiro/as
</td>
<td style="width: 25%; border: 2px solid black;">
Os funcionários responsáveis por receber os pedidos dos clientes e
gerenciar o processo de preparação e entrega dos lanches. Os atendentes terão
acesso a funcionalidades adicionais, como confirmar pedidos, atualizar o status
dos pedidos e gerenciar o estoque. Os atendentes usarão o sistema de forma
contínua durante o horário de trabalho para gerenciar os pedidos e o fluxo de
trabalho. Nível de instrução médio ou equivalente. Bom conhecimento do processo
de negócio de atendimento de pedidos de lanches e sejam proficientes em
informática para realizar suas tarefas diárias.
</td>
</tr>
</tbody>
</table>

## 1.8 Restrições (Lei Geral de proteção de dados, etc...)
## 1.9 Hipóteses de trabalho (Sistema operacional, versão de ferramentas de software, licenças de
bibliotecas e de sub-sistemas)
# 2 Requisitos específicos
## 2.1 Interfaces externas
### 2.1.1 Visão geral (Tipos de interface, relatórios, gráficos, dashboards)
### 2.1.2 Requisitos para interfaces gráficas de usuário (mokups/wireframes)
## 2.2 Requisitos funcionais
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)

IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements
Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering 
Life cycle processes — Requirements engineering
OBSERVAÇÃO: Os itens deste modelo de especificação, recomendado pela IEEE, poderão ser co
### 2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
#### 2.2.2.1 Caso de Uso expandido "Solicitar Lanche":
#### 2.2.2.2 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Solicitar
Lanche, Item 2.2.2.1:
## 2.3 Requisitos não-funcionais
### 2.3.1 Requisitos de desempenho (Velocidade de banda, tempo de resposta das interfaces e/ou
impressão de relatórios)
### 2.3.2 Requisitos de dados persistentes (Sistemas de gerenciamento de banco de dados e
modelo de persistência)
### 2.3.3 Restrições ao desenho
### 2.3.4 Atributos de Qualidade
## 2.4 Objetos/Classes
### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes, Associações, nomes
das associações, Multiplicidades e Atributos)
### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso
(denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso).
2.4.3 Contratos (das Operações do DSS)
2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das
associações, Multiplicidades, Atributos e Métodos).
3 Análise de UCP
IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes















































































































































































































































































































































































































Welcome to the Engenharia wiki!












































































































































































































































































































































































































