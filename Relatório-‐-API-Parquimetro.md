**OBJETIVO DO TECH CHALLENGE**

   O objetivo principal é refazer uma solução de parquímetros, que atualmente apresenta atrasos e erros na gravação e leitura dos dados. Você deve modernizar o código, implementando uma solução otimizada e eficiente

**REQUISITOS**

Ao refazer a solução, você deve considerar os seguintes requisitos: 

Utilize APIs modernas para melhorar a eficiência do sistema. Por exemplo, utilize as classes e métodos da API de datas e horas do Java para facilitar o cálculo do tempo de estacionamento. 

> **_Resposta: Foi usada a classe LocalDateTime e Duration do pacote java.time._**

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/e51215a1-dab4-474a-bcbf-3e97b18964de)


   Implemente uma estrutura de persistência de dados eficiente. Utilize um banco de dados (pode ser em memória ou físico, SQL ou NoSQL), para armazenar as informações sobre os veículos estacionados. Isso permitirá um acesso rápido e confiável aos dados.


> **_Resposta: Foi usado um banco em memória h2 para esse exemplo._**

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/848a2a3c-0554-41e7-a28f-7d49402c299d)

   Otimize os processos de gravação e leitura dos dados. Utilize técnicas para minimizar a necessidade de acesso frequente ao banco de dados. Isso ajudará a reduzir os atrasos e melhorar o desempenho geral do sistema


> **_Resposta: Primeiramente, para simular um atraso de 5 segundos em uma das consultas, foi incluído o seguinte trecho de código:_**

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/0b2a04b3-71b8-423a-8467-3346c20abaa4)


> **_Em seguida, incluímos a solução de cache, com o intuito de melhorar o desempenho da aplicação na consulta, o que de fato aconteceu._**

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/fccd1f12-04cb-4f88-9ee0-ca5fe9003a80)

   Considere a escalabilidade do sistema. Embora o desafio não exija a implementação de um sistema distribuído, é importante projetar a solução de forma que ela possa lidar com um grande volume de dados e ser facilmente escalável no futuro.


> **_Resposta: O serviço é uma aplicação de exemplo que usa a arquitetura de microservice, não sendo nenhum empecilho a sua escalabilidade.  Duas mudanças poderiam ser feitas: 
Deixar de usar o banco em memória h2, passar a usar uma solução como o mongoDB. 
Deixar de usar o cache, que também está em memória, e passar a usar uma implementação que fosse compartilhada entre os nós desse serviço, usando um banco como o Redis._**


**ENTREGÁVEIS**

   1. Link do Github com código-fonte dos serviços desenvolvidos.
> **_Resposta: Acesse a pasta “parquimetro” no repositório: https://github.com/abraaolenon/fiap-tc_**

   2. Documentação técnica (pode ser em JAVADoc, Swagger, etc.).
> **_Resposta: A documentação se encontra em /swagger-ui/index.html._**

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/6926dbae-74d1-437e-a4ac-f069cd771be4)

   3. Um relatório técnico descrevendo as tecnologias e ferramentas utilizadas, os desafios encontrados durante o desenvolvimento e as soluções implementadas para resolvê-los. 
> **_Resposta: Um desafio que poderia ser encontrado em uma api semelhante seria a demora nas respostas às requisições, a solução implementada para resolver foi a utilização de cache para diminuir o tempo de latência das respostas aos clientes._**
>
> _API criada com:_
> * Spring Boot 3.1.5
> * Java 17
> * Testes Unitários
> * Banco H2
> * Cache
> * Swagger










