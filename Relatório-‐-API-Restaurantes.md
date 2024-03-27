**OBJETIVO DO TECH CHALLENGE**

   Criar um sistema de Reserva e Avaliação de Restaurantes.

**Funcionalidades Básicas**

1. **Cadastro de Restaurantes:**  Os restaurantes podem se cadastrar no sistema, fornecendo informações como nome, localização, tipo de cozinha, horários de funcionamento e capacidade.

2. **Reserva de Mesas:**   Os usuários podem fazer reservas para datas e horários específicos.

3. **Avaliações e Comentários:**   Após a visita, os usuários podem avaliar o restaurante e deixar comentários sobre sua experiência.

4. **Busca de Restaurantes:**    Os usuários podem buscar restaurantes por nome, localização ou tipo de cozinha.

5. **Gerenciamento de Reservas:**     Os restaurantes podem gerenciar as reservas, visualizando e atualizando o status das mesas.

> **_Resposta: Foram criadas na api, rotas para os recursos de "/restaurantes", "/reserva-mesa" e "/avaliacoes", de modo a prover as funcionalidades requeridas._**

**QUALIDADE DE SOFTWARE**

> **_Resposta: Nessa api foram feitos testes unitários com JUnit 5._** 


![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/a7c6340c-b199-4aea-995b-75ad0dfa15a2)


> **_A cobertura foi acompanhada pelo relatório do JaCoCo._** 


![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/5ef1900d-5f0e-4495-b524-0772cc481ec6)
 

> **_Durante o processo de desenvolvimento foi usado o SonarLint para ajuste na qualidade do código._**


![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/8ffb0ca4-a090-48a3-996f-9cdf01801325)
 


**DEPLOY**
> **_Resposta: O deploy foi feito por meio de uma imagem do Docker com a aplicação e disponibilizada no serviço ["render.com"](https://render.com/)._**


![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/ee1b5ac6-777b-4166-9ed0-56eac4568623)


**ENTREGÁVEIS**

   1. Link do Github com código-fonte dos serviços desenvolvidos.
> **_Resposta: Acesse a pasta “restaurante” no repositório https://github.com/abraaolenon/fiap-tc_**

   2. Documentação técnica (pode ser em JAVADoc, Swagger, etc.).
> **_Resposta: A documentação do Swagger está disponível em ["fiap-tc-iii.onrender.com/swagger-ui"](https://fiap-tc-iii.onrender.com/swagger-ui/index.html)._**


![image](https://github.com/abraaolenon/fiap-tc/assets/20337844/fc97020b-f4ff-4e39-8ffa-1237c3895b94)


>
> _API criada com:_
> * Spring Boot 3.1.5
> * Docker
> * Java 17
> * Testes Unitários - JUnit 5
> * SonarLint
> * Banco H2
> * Swagger
> * Lombok
