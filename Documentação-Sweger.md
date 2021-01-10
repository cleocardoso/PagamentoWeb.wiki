**Descrição dos serviços com a realização de testes com a documentação swagger**

Api disponibilizada  para testes com a documentação Swagger.

**usuario-json: Usuario Json**,   para cadastrar um novo usuário, usuário fazer login e detalhes do usuário pelo email.

**pagamento-json : Pagamento Json**,  para retornar todos os pagamentos feitos pelo usuário, gerar o link para acessar a tela pagamento.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/APPIII.PNG)


Em usuario-json : Usuario Json 

Ao fazer login  se as credenciais forem enviadas corretamente ele gerará um token como resposta,  para ser usado como  autenticação do usuário para ter acesso aos demais serviços do sistema, retornando a um status 200. 

Se as credenciais forem enviadas incorretos retornará a um status 404 de erro.






