## Requisitos Funcionais e  Requisitos Não Funcionais

* Requisitos Funcionais

  RF001: Cadastro de Usuário

  RF002: Visualizar Transações

  RF003: Escolher Forma de Pagamento

  RF004: Realiza Pagamento

  RF005:  Disponibilizar descrição de serviços

  RF006: Permitir a autenticação por meio de login

  RF007: Permitir a recuperação de senha por e-mail
                              
                   
 * Requisitos Não Funcionais

    RNF001: A interface deve se adaptar a qualquer dispositivo.

    RNF002: O sistema usará o banco de dados MYSQL.

    RNF003: O Sistema deverá funcionar em qualquer SO.

    RNF004: O sistema utilizará o padrão API Rest.

    RNF005: O sistema utilizará as tecnologias Java, com Spring Framework.

    RNF006: O sistema estará disponível todos os dias  99,7% do tempo. 

    RNF007: Apenas usuários cadastrados poderão visualizar suas transações.



 **Arquitetura de software utilizada**

Utilizamos a arquitetura cliente-servidor (Client-server) e a arquitetura MVC (Model-view-controller). A arquitetura cliente-servidor é uma estrutura de aplicação distribuída que distribui as tarefas e cargas de trabalho entre os fornecedores de um recurso ou serviço, designados como servidores, e os requerentes dos serviços, designados como clientes.  Geralmente os clientes e servidores se comunicam através de uma rede de computadores em computadores distintos, mas tanto o cliente quanto o servidor podem residir no mesmo computador.
  
O cliente solicita um determinado serviço, através do envio de uma mensagem ao servidor. E o servidor oferece serviços a processos usuários, ou seja, executam a tarefa solicitada e enviam uma resposta ao cliente que se traduz nos dados solicitados.

E utilizamos a arquitetura MVC,  pois é um padrão de arquitetura que organiza o projeto separando a interface do usuário das regras de negócio.

**Descrição detalhada dos serviços que serão disponibilizados pela aplicação**

Foram  desenvolvidas a  disponibilização de três serviços, um para login e outro para o consumo de dados para realizar a compra. 
Primeiro serviço o usuário faz o consumo de dados para login, em uma requisição POST, passando por parâmetros o email e senha, e receberá como resposta um objeto gerado, o token para autenticação do usuário. 

O segundo serviço disponibilizado é o de compras que vai gerar link, o usuário irá informar os dados em uma requisição POST  para a realização da compra passando  por parâmetros o valor do pagamento, data e o id do usuário. Na mesma requisição no Headers, informa a origem e a autenticação token gerada ao fazer login.

O terceiro serviço disponibilizado foi o de salvar um novo usuário  em uma requisição POST, passando por parâmetros o nome, email e senha que vai salvar um novo usuário no banco de dados.


**Funcionalidades do Sistema**

Tela de Login,  usuários poderão fazer seu login para entrar no sistema, ou cadastrar-se no sistema se for novo usuário, poderá também recuperar sua senha caso pelo email. 

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/telaLogin.png)


Ao entrar no sistema a página inicial é exibida, o usuário poderá visualizar seu histórico de pagamentos realizados, e consegue ver seus dados cadastrados no sistema podendo editar se desejar.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/telaHome.png)


Após consumir os dados de login e pagamento corretamente é gerado o link de acesso a tela de pagamento, o usuário poderá escolher a quantidade que deseja de itens, o valor recebido  é somado se acordo com a quantidade de cada item, também poderá escolher  a forma de pagamento Boleto ou Cartão.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/telaPagamento.png)

Se a forma de pagamento escolhida pelo usuário for cartão, o usuário será redimensionado para informar seus dados válidos do cartão de crédito. E só efetuará o pagamento se informar todos os dados e o cartão for validado.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/TelaCartao.png)

Se a forma de pagamento escolhida pelo usuário for boleto, o boleto será gerado com as informações necessárias e disponível para impressão.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/telaPagameto.png)


O usuário poderá ver os detalhes dos seus pagamentos feitos e qual forma de pagamento foi escolhida para realizar o pagamento, poderá ver também a data da compra, quantidade, valor, status do seu pagamento, se a compra for feita no cartão poderá ver a quantidade de parcelas e o valor. Também poderá ver os detalhes do pagamento em visualizar.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/telaDeta.png)

O usuário poderá ver seus dados e fazer alterações se necessário.

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/Teladadosusuario.png)

O usuário poderá recuperar sua senha através do email em caso de esquecimento. Ele receberá um código para ter acesso a sua conta, podendo logar logo em seguida e mudar sua senha para uma que preferir pelo sistema em detalhes do usuário. 

![](https://github.com/cleocardoso/PagamentoWeb/blob/main/IMAGENS/recupSenha.png)









