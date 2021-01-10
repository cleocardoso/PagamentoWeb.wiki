**Descrição dos serviços com a realização de testes com a documentação swagger**

Api disponibilizada  para testes com a documentação Swagger.

**usuario-json: Usuario Json**,   para cadastrar um novo usuário, usuário fazer login e detalhes do usuário pelo email.

**pagamento-json : Pagamento Json**,  para retornar todos os pagamentos feitos pelo usuário, gerar o link para acessar a tela pagamento.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/APPIII.PNG)


**Em usuario-json : Usuario Json **

Ao fazer login  se as credenciais forem enviadas corretamente ele gerará um token como resposta,  para ser usado como  autenticação do usuário para ter acesso aos demais serviços do sistema, retornando a um status 200. 

Se as credenciais forem enviadas incorretos retornará a um status 404 de erro.
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/loginSWA.png)
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/loginSWAA.png)

O usuário poderá criar um novo usuário no banco de dados informando as credenciais como nome, email e senha.
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/saveSwagger.png)
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/salvarSwagger.png)


O usuário poderá alterar seus dados pelo sistema informando o nome, email e senha, para realizar a atualização.
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/updateSwagger.png)
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/updateSw.png)


O usuário poderá alterar sua senha pelo e-mail caso necessite, informará o email e receberá um código de acesso.
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/trocasenhaSw.png)
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/trocasenhaSwee.png)


O usuário poderá ver seus dados pessoais informando o email e o token gerado ao fazer login.
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/detalhesPagSWW.png)
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/detalhesUsuarioSw.png)


Em **pagamento-json : Pagamento Json**;

Para realizar um pagamento o usuário precisará ter feito login e informará o valor do pagamento, data, o id do usuário, a origem de onde está vindo a requisição e a autenticação que é o token que foi gerado ao fazer login antecedido da palavra Bearer.  Após fazer isso, se os dados forem enviados corretamente retornará um status 200, mostrando o endereço do link como resposta, para ter acesso a tela web de compra e escolher a forma de pagamento desejada. 

Se algum dado for passado incorreto retornará a um status 404 de erro.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/LINKSWW.png)
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/LINK.png)

O usuário poderá ver os detalhes de todos os seus pagamentos realizados passando o email e o token gerado no login. 
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/EmailSww.png)
![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/detalhesUsuarioSw.png)










