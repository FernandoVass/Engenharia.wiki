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
</tbody>

## ESCOLA POLITÉCNICA
## ENGENHARIA DE SOFTWARE

# Título: "SISTEMA DE CONTROLE DE ESTOQUE DE FERRAMENTAS - SCEF"

## Equipe: 
**Fernando Vassoler Nunes**

## Chapecó, 04 de Outubro de 2023

***

# 1. Introdução
## 1.1 Resumo do Projeto (Descrição textual)
**1.1.1(Descrição textual)**
SISTEMA DE CONTROLE DE ESTOQUE DE FERRAMENTAS - SCEF: O sistema se inicia quando chega os produtos para o estoque. O estoquista registra os produtos no sistema. Após a chegada do cliente o caixa tem 2 opções, passar a compra do cliente ou 
consultar o estoque do sistema para algum pedido que o cliente não encontre na loja. Caso não tenha o produto na loja mas tenha no estoque o caixa pede para o estoquista buscar o produto.
Após a compra o sistema dá a baixa no produto e se encerra a operação. E o cliente sai com sua compra.

**1.1.2 Características gerais do "Sistema de Estoque de Ferramentas - SCEF".**
O "Sistema de controle de estoque e ferramentas - SCEF" é uma iniciativa projetada para aprimorar a experiência dos clientes e otimizar a eficiência operacional em estabelecimentos de ferramentas. Este sistema abrangente foi desenvolvido com o intuito de proporcionar uma solução integral que beneficie tanto os clientes finais quanto os funcionários da organização.

O SCEF visa atender a uma ampla gama de clientes, desde aqueles com conhecimento básico de tecnologia até os mais proficientes, assegurando uma experiência de compra acessível e agradável para todos. Os clientes desempenham um papel crucial no processo de compra, e o sistema foi projetado considerando suas necessidades e expectativas.

Os objetivos estabelecidos para o SCEF abrangem diversos aspectos. Em primeiro lugar, o sistema busca melhorar a eficiência e precisão no estoque, garantindo que nenhum produto fique em desfalque ou em excesso. Além disso, visa facilitar a entrada e saída de mercadorias, dando relatórios sobre quais produtos mais vendidos e quais menos vendidos. Por isso o controle de estoque se torna crucial para o sucesso no estabelecimento.

O SCEF desempenha um papel central na realização desses objetivos. Suas funções incluem a consulta do estoque, alerta de produtos em desfalque, comunicação interna eficiente, integração perfeita com a o caixa e o estoque em tempo real. Além disso, o sistema registra informações essenciais sobre a compra de produtos, dando uma visão geral sobre as vendas.

Os atributos não funcionais do SCEF são essenciais para garantir uma experiência do usuário ágil e satisfatória. A velocidade de resposta das interfaces é prioritária, garantindo eficiência no uso do sistema. O modelo de persistência de dados, baseado em sistemas de gerenciamento de banco de dados, armazenará informações críticas de maneira segura. Restrições de design, como regulamentações legais, incluindo a Lei Geral de Proteção de Dados, serão rigorosamente respeitadas. Usabilidade, confiabilidade, segurança e eficiência são atributos de qualidade mantidos para garantir a satisfação dos usuários e o sucesso geral do sistema.

O projeto SCEF é uma iniciativa abrangente que promete melhorar a experiência dos usuários e a eficiência operacional por meio de funções bem definidas e requisitos cuidadosamente considerados. Com objetivos claros e usuários em mente, este sistema é uma solução valiosa que impulsionará a organização para um novo nível de excelência. O SCEF está pronto para transformar a maneira como os estabelecimentos gerenciam seus estoques, proporcionando benefícios significativos para clientes e funcionários.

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

**Modo de operação baseado em interface gráfica de usuário (GUI):** o sistema é acessado por meio de uma interface gráfica interativa, como botões, menus e janelas. Exemplo: selecionar relatórios, fazer pedidos e visualizar produtos faltantes.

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
Caixa(Gerente)
</td>
<td style="width: 25%; border: 2px solid black;">
Os responsáveis pela supervisão e administração do sistema, gerenciando o estoque, preços, relatórios e outras tarefas relacionadas. Os gerentes terão permissões mais amplas, podendo acessar todas as funcionalidades do sistema, incluindo a administração de usuários, relatórios e configurações gerais. Os gerentes usarão o sistema regularmente para monitorar as operações, gerar relatórios e tomar decisões relacionadas ao negócio. Nível de instrução mais elevado, como graduação ou experiência profissional relevante. Proficiência no processo de negócio e proficiência em informática. Amplo conhecimento do processo de negócio, incluindo operações, finanças e relatórios. Devem ter boa proficiência em informática para gerenciar efetivamente o sistema e suas configurações.
</td>
</tr>

<tr>
<td style="width: 25%; border: 2px solid black;">
Atendentes
</td>
<td style="width: 25%; border: 2px solid black;">
Os funcionários responsáveis por receber os pedidos dos clientes passar o produto para o sistema dar baixa no estoque. Os atendentes terão
acesso a funcionalidades adicionais, como visualizar estoque e fazer requerimento de produtos. Os atendentes usarão o sistema de forma
contínua durante o horário de trabalho para gerenciar os produtos e o fluxo de
trabalho. Nível de instrução médio ou equivalente. Bom conhecimento do processo
de estoque e sejam proficientes em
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
<body>
<table>
O sistema se inicia quando o o atendente abre o seu caixa. Caso o cliente ache o produto na loja, ele pega o produto e entrega o produto para o caixa passar. Porém se o cliente não encontrar o produto ele pede ao atendente, que verifica se existe o produto em estoque. Se existir, cliente paga conforme a ferramenta, pega seu produto e vai embora. O sistema da baixa do produto no sistema e envia esses informações para o estoque.

</tr>
<tr>
<td style="width: 25%; border: 2px solid black;">
<img src=https://github.com/FernandoVass/Engenharia/blob/main/CasoDeUsoLoja.png?raw=true align=middle>
</td>
</tr>

<tr>
<td style="width: 25%; border: 2px solid black">

@startuml

top to bottom direction
!define BACKGROUND_COLOR white
skinparam backgroundColor BACKGROUND_COLOR
actor Atendente as Atend
actor Caixa as Caixa
actor Cliente as Cli
Atend <|-- Caixa #orange;line:orange;line.bold;text:orange
rectangle "SISTEMA DE COMPRA DE MATERIA PRIMA - SCMP" as Sistema #white;line:black;line.bold;text:black; {
usecase "Atender Cliente" as At
usecase "Consultar Estoque" as Card
usecase "Solicitar Ferramenta" as Sol
usecase "Aguardar Entrega" as Ag
usecase "Pegar o produto" as Prod
usecase "Entregar Ferramenta" as Ent
usecase/ (Pagar) as Pag
}
Cli -right- Ag #blue;line:blue;line.bold;text:blue
Cli -right- Prod #blue;line:blue;line.bold;text:blue
Cli -right- Pag #blue;line:blue;line.bold;text:blue
Cli -right- Sol #blue;line:blue;line.bold;text:blue
Ag ..> Sol #red;line:red;text:red : <extends>
Atend -right- Card #blue;line:blue;line.bold;text:blue
Atend -left- Ent #blue;line:blue;line.bold;text:blue
(At) <|-- (Ent) #orange;line:orange;line.bold;text:orange
Caixa -left- Pag #blue;line:blue;line.bold;text:blue
Atend -left- At #blue;line:blue;line.bold;text:blue
Sol ..> Card #red;line:red;text:red : <Include>
@enduml
</td>
</tr>
</tbody>
</table>

### 2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)

#### 2.2.2.1 Caso de Uso expandido "Solicitar Ferramenta":
<table role="table"> 
      <thead>
          <tr><th>
              Ação do Ator
          </th>
          <th>
              Resposta do Sistema
          </th>
      </tr></thead>
      <tbody>
          <tr>
              <td>
                  1 - Chegar no balcão para atendimento
              </td>
              <td>
              _                             
              </td>
          </tr>
          <tr>
            <td>
              2 - Solicitar Ferramenta
            </td>
            <td>
              3 - Informar quantidade no estoque
            </td>
         </tr>
         <tr>
            <td>
              -
            </td>
            <td>
              4 - Informar Valor
            </td>
            </tr>
             <tr>
            <td>
               5- Pagar Produto
            </td>
             <td>
               6- Emitir Recibo
            </td>
             </tr>
               <tr>
                <td> 
                  -
                 </td>
                 <td>
                7 - Dar baixa no estoque
                     </td> 
        </tr>
        <tr>
            <td colspan="2">
              Exceções:
            </td>
        </tr>
        <tr>
              <td>
                  6 - No passo 2 e 5 o cliente desiste do pedido.
              </td>
              <td>
              _                             
              </td>
          </tr>
        <tr>
            <td>
              7 - No passo 5 não consegue pagar
            </td>
            <td>
              _                             
            </td>
        </tr>
        <tr>
            <td>
              8 - No passo 3 não tem o produto
            </td>
            <td>
              _                             
            </td>
        </tr>
      </tbody>
  </table>

#### 2.2.2.2 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Solicitar
Ferrmenta, Item 2.2.2.1:
<body>
<table>
<tr>
<td style="width: 25%; border: 2px solid black;">
<img src=https://github.com/FernandoVass/Engenharia/blob/main/CasoDeUsoExpandido.png?raw=true align=middle>
</td>
</tr>

<tr>
<td style="width: 25%; border: 2px solid black">

@startuml
!theme cloudscape-design
<style>
activityDiagram {
FontName arial
FontSize 18
diamond {
BackgroundColor #007FFF
FontColor White
FontName arial
FontSize 25
}
arrow {
FontColor #FF0000
FontName arial
FontSize 15
}
partition {
FontSize 25
RoundCorner 10
BackgroundColor #F8F8FF
}
note {
FontColor #000000
LineColor #20B2AA
BackgroundColor transparent
}
}
document {
LineColor #000000
RoundCorner 30
}
</style>
' --- Diagrama de Atividades ---
|Cliente(ator)|
start
partition SCL-SCMP{
:1 - Chegar no balcão para atendimento;
:2 - Solicitar ferramenta;
|Sistema|
:3 - Informar Estoque;
|Cliente(ator)|
if (Ferramenta em estoque disponível?) then ([Sim])
|Sistema|
:4 - Informar valor do pedido;
|Cliente(ator)|
:5 - Pagar o produto;
if (consegue pagar?) then ([Sim])
|Sistema|
:6 - Fornecer recibo;
:7 - Dar Baixa no Estoque;
else ([Não])
|Cliente(ator)|
stop
note right: Cliente desiste do pedido
endif
else ([Não])
|Cliente(ator)|
stop
note right: Cliente desiste do pedido
endif
}
|Cliente(ator)|
stop
@enduml
</td>
</tr>
</tbody>
</table>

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
<body>
<table>
</tr>
<tr>
<td style="width: 25%; border: 2px solid black;">
<img src=https://github.com/FernandoVass/Engenharia/blob/main/modeloConceitual.png?raw=true align=middle>
</td>
</tr>

<tr>
<td style="width: 25%; border: 2px solid black">

@startuml

!theme carbon-gray

' Definindo as classes

class Loja {
  - endereco: String
  - nome: String
  - bairro: string
}

class Atendente {
  - nome: String
}

class Funcionario {
  - nome: String
  - crachá: Int
  - cargo: String
  - horario: time
}

class Estoque{
  - tamanho: Double
  - produtos: string
}

class Caixa {
  - nome: String
  - setor: String
}

class Pagamento {
  - valor: Double
}

class Cartao {
  - numero: String
  - bandeira: String
}

class Recibo {
  - numero: String
}
Class Dinheiro{
  - Real : Double
}

' Relações de associação com multiplicidades e direções

Atendente "1" -- "*" Funcionario : trabalha>
Atendente "1" -- "*" Loja :>
Funcionario "1" -- "*" Estoque : Produtos>
Caixa "1" -- "*" Pagamento:>
Caixa "1" -- "*" Loja:>
Cartao "1" -- "*" Recibo:>
Dinheiro "1" -- "*" Recibo:>



' Relações de generalização/especialização
Funcionario <|-- Atendente
Funcionario <|-- Caixa
Pagamento "1" <|-- "*" Cartao : utiliza >
Pagamento "1" <|-- "*" Dinheiro : utiliza >

@enduml
</td>
</tr>
</tbody>
</table>

### 2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso
(denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso).
2.4.3 Contratos (das Operações do DSS)
2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das
associações, Multiplicidades, Atributos e Métodos).
3 Análise de UCP
IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes















































































































































































































































































































































































































Welcome to the Engenharia wiki!












































































































































































































































































































































































































