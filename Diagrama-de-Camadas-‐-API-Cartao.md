![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/bf3bedf6-8e91-4cfc-8969-f4a6e1cc907d)


**Front End:** Aplicação Web da intranet que irá consumir as rotas disponibilizadas.
**Rotas:** 


Método | Rota | Descrição
-- | -- | --
GET | /v1/cartoes/limites/clientes | Lista todos os clientes com cadastro na api de cartões.
GET | /v1/cartoes/limites/clientes/{id} | Consulta o parecer do limite de cartão para um cliente específico ao enviar o id.


**Camada V1:**
Essa camada tem como função ser a fachada para o acesso ao serviço, caso haja a necessidade de no futuro criar um nova versão e precise manter a compatibilidade com a versão antiga, será criada uma nova fachada (V2). Esse padrão auxilia na organização e manutenção de várias versões.

**Camada Controller:**
Dentro de cada versão teremos um camada de controller que irá receber a requisição e repassar para próxima camada que irá realizar a lógica de negócio.
Nessa camada também temos um handler que irá gerenciar a exceções de forma devida (ControllerExceptionHandler).

**Camada DTO:**
Foi adotado o padrão de Data Transfer Object (DTO), com isso será criado um DTO para transferir os dados por entre as camadas. Da camada de Service até a fachada.

**Camada CORE:**
Essa camada tem como objetivo abrigar os Services, Entidades e Repositórios.

**Camada Service:**
A camada Service guarda a lógica de negócio que está descrita na seção Levantamento de Requisitos.

**Camada Entity:**
Nesta camada temos as entidades que fazem o mapeamento das tabelas do banco de dados relacional com as classes java, criando um mapeamento objeto relacional.

**Camada Repository:**
Nesta camada temos a utilização do padrão Repository, no caso é usado para o acesso a camada de persistência.

**Banco de Dados:**
O Banco de dados é o H2, um banco em memória que irá guardar os dados carregados do cadastro do cliente para análise.
