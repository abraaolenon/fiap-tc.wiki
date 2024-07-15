**Descrição Funcional e Técnica**

1. **Microsserviço de Autenticação:** Este serviço será responsável por simular a autenticação, nele foi incluído o Spring Security.
![image](https://github.com/user-attachments/assets/3fe7623a-1f5a-4b1a-a166-332e4b46e952)
Ao clicar no link "Acessar Página Segura", apresenta uma página para o login, foi incluído o usuario padrão "admin" e a senha "admin123".
![image](https://github.com/user-attachments/assets/9817b9b8-232f-46ab-8e2f-2fccc55d5f59)
Caso inclua corretamente, irá direcionar para a página segura.
![image](https://github.com/user-attachments/assets/a1f79661-11d7-4c83-8d11-cd8e9374303c)
Do contrário, irá mostrar uma mensagem de erro.
![image](https://github.com/user-attachments/assets/f9231fd3-9f69-4f71-bfa4-b11f97c903f9)

2. **Microsserviço de Gestão de Itens:** Este serviço será responsável por simular a gestão dos itens.
![image](https://github.com/user-attachments/assets/efa587c5-3713-4ca1-8e43-e21cfa4587fa)

3. **Microsserviço de Carrinho de Compras:** Este serviço será responsável por simular a gestão dos itens de uma compra.
![image](https://github.com/user-attachments/assets/cef95f12-109f-4006-97db-409cba6e2a8b)

4. **Microsserviço de Pagamentos:** Este serviço será responsável por simular as operações de pagamentos.
![image](https://github.com/user-attachments/assets/dc795d5c-95aa-486a-871e-7c1da51dc936)



**ENTREGÁVEIS**

   1. Link do Github com código-fonte dos serviços desenvolvidos.
> **_Resposta: Acesse as pastas no repositório https://github.com/abraaolenon/fiap-tc_**
> * 1.1. Microsserviço de Autenticação: /autenticador.
> * 1.2. Microsserviço de Gestão de Itens: /itens.
> * 1.3. Microsserviço de Carrinho de Compras: /compras. 
> * 1.4. Microsserviço de Pagamentos: /pagamentos.


   2. Documentação técnica.
> **_Resposta: A documentação do Swagger está disponível em cada microsserviço no endpoint http://localhost:8080/swagger-ui/index.html._**


>
> _API criada com:_
> * Spring Boot 3.1.5
> * Spring Security
> * Spring Batch
> * Java 17
> * Banco H2
> * Swagger
> * Lombok
> * SonarLint
