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

 **Arquitetura de software utilizada **

Utilizamos a arquitetura cliente-servidor (Client-server) e a arquitetura MVC (Model-view-controller). A arquitetura cliente-servidor é uma estrutura de aplicação distribuída que distribui as tarefas e cargas de trabalho entre os fornecedores de um recurso ou serviço, designados como servidores, e os requerentes dos serviços, designados como clientes.  Geralmente os clientes e servidores se comunicam através de uma rede de computadores em computadores distintos, mas tanto o cliente quanto o servidor podem residir no mesmo computador.
  
     O cliente solicita um determinado serviço, através do envio de uma mensagem ao servidor. E o servidor oferece serviços a processos usuários, ou seja, executam a tarefa solicitada e enviam uma resposta ao cliente que se traduz nos dados solicitados.

    E utilizamos a arquitetura MVC,  pois é um padrão de arquitetura que organiza o projeto separando a interface do usuário das regras de negócio.

