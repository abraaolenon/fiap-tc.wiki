**OBJETIVO DO TECH CHALLENGE**

   O objetivo é criar um sistema modular onde cada microsserviço desempenha um papel no gerenciamento de pedidos. Este sistema não apenas facilitará a gestão eficiente de pedidos, mas também servirá como um exemplo prático do uso de tecnologias de ponta em um cenário realista de desenvolvimento de software.
        
**Descrição Funcional e Técnica**

1. **Microsserviço de Gerenciamento de Clientes:** Este serviço será responsável por todas as operações relacionadas aos clientes, incluindo a criação, leitura, atualização e exclusão de registros de clientes (CRUD).

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/452f25b5-0b5c-4558-841d-2e91fe91dfb5)



2. **Microsserviço de Catálogo de Produtos:**  Este microsserviço gerenciará o catálogo de produtos, incluindo informações detalhadas dos produtos e o controle de estoque. Uma característica chave será a funcionalidade de carga de produtos, permitindo a importação em massa de informações de produtos para o sistema. Esta funcionalidade específica permitirá a importação em massa de dados de produtos, incluindo descrições, preços e quantidades em estoque.

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/a2905dfa-5947-4295-ab52-6142d2e135bb)

A funcionalidade de carga de produtos (csv-job) executa automaticamente ao iniciar o batch:
![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/f0315e9a-4f28-42a9-91af-6778dd153564)

E também é possível executar manualmente ao realizar a chamada no recurso:
![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/e2fa3eb6-c918-48af-8746-9d09db3187ce)

O batch irá realizar o carregamento dos dados que estão no csv "src/main/resources/produtos.csv"

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/c5cbb9c5-422e-477b-b6e5-0fbfe170f7a7)



3. **Microsserviço de Gestão de Pedidos:**  Centralizará o processamento de todos os pedidos, desde a criação até a conclusão. Isso inclui receber pedidos dos clientes, processar pagamentos (se aplicável), e coordenar com o microsserviço de logística de entrega para garantir a entrega eficiente dos produtos.

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/dc44ef1d-9055-43cd-8241-3e73141c4c78)


4. **Microsserviço de Logística de Entrega:**  Este serviço cuidará de toda a logística relacionada à entrega de pedidos, desde a atribuição de entregadores até o rastreamento das entregas em tempo real. A função inclui calcular as rotas mais eficientes, estimar tempos de entrega e fornecer atualizações de status aos clientes.

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/6d471494-db32-44fe-a6d2-274276063e94)



**ENTREGÁVEIS**

   1. Link do Github com código-fonte dos serviços desenvolvidos.
> **_Resposta: Acesse as pastas no repositório https://github.com/abraaolenon/fiap-tc_**
> * 1.1. Microsserviço de Gerenciamento de Clientes: /clientes.
> * 1.2. Microsserviço de Catálogo de Produtos: /produto.
> * 1.3. Microsserviço de Gestão de Pedidos: /pedido. 
> * 1.4. Microsserviço de Logística de Entrega: /entrega.


   2. Documentação técnica.
> **_Resposta: A documentação do Swagger está disponível em cada microsserviço no endpoint http://localhost:8080/swagger-ui/index.html._**


>
> _API criada com:_
> * Spring Boot 3.1.5
> * Spring Batch
> * Java 17
> * Banco H2
> * Swagger
> * Lombok
> * SonarLint
