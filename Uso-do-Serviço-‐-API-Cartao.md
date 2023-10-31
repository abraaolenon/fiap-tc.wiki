
### O Projeto "Cartao" é uma API que realiza uma análise do perfil do cadastro do cliente e a partir das seguintes regras, define se o cliente tem o limite de cartão de crédito liberado e qual o valor.

***

**Para listar os clientes cadastrados, acesse o recurso abaixo:**

http://localhost:8080/v1/cartoes/limites/clientes

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/57be02e4-ee6b-4cae-819d-95f2d4d5e6db)

***

**Regra de Negócio 1 - Cliente com cadastro negativado não tem limite de cartão de crédito liberado.**

Acesse: http://localhost:8080/v1/cartoes/limites/clientes/1  

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/40a57910-9c60-4332-a15c-8cf06c46b9d9)



***

**Regra de Negócio 2 - Cliente com menos de um ano de cadastro, o limite liberado será de 10% porcento da renda.**

Acesse: http://localhost:8080/v1/cartoes/limites/clientes/2

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/f0e18425-ca9a-48c1-b11b-c1ca8b31864e)

  

***

**Regra de Negócio 3 - Cliente com mais de um ano de cadastro, o limite liberado será de 30% porcento da renda.**

Acesse: http://localhost:8080/v1/cartoes/limites/clientes/3

![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/b7d0780d-3e13-4ebb-a880-8d9cd6c1576f)



**API criada com:**

* Spring Boot 3.1.5
* Java 17 
* Testes Unitários
* Banco H2