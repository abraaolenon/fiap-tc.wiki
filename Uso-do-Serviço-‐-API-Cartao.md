
### O Projeto "Cartao" é uma API que realiza uma análise do perfil do cadastro do cliente e a partir das seguintes regras, define se o cliente tem o limite de cartão de crédito liberado e qual o valor.

***

**Regra de Negócio 1 - Cliente com cadastro negativado não tem limite de cartão de crédito liberado.**

Acesse: http://localhost:8080/v1/cartoes/limite/cliente/1  

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/16ec17a3-d55c-48f3-bf4e-1aa338a2b48d)


***

**Regra de Negócio 2 - Cliente com menos de um ano de cadastro, o limite liberado será de 10% porcento da renda.**

Acesse: http://localhost:8080/v1/cartoes/limite/cliente/2


![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/6bfe0061-4531-4b6a-a96f-b4b9a6b879e9)
  

***

**Regra de Negócio 3 - Cliente com mais de um ano de cadastro, o limite liberado será de 30% porcento da renda.**

Acesse: http://localhost:8080/v1/cartoes/limite/cliente/3


![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/a6d80f54-3505-48a0-b41e-6bc5fa0c3500)



API criada com: 
* Spring Boot 3.1.5
* Java 17 
* Testes Unitários
* Banco H2