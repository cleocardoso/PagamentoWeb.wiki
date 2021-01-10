# Manual de Ambiente

### Pré-requisitos para instalação.

Para o desenvolvimento em Java, independentemente do sistema operacional ou IDE utilizados,  faz-se necessário o **JDK – Java Development Kit** ou * * * **Kit de Desenvolvimento Java**.  

Link para instalação: https://www.java.com/pt-BR/download/manual.jsp 

* Instalação do Eclipse

  Windows  executable installer (64 Bits):  https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release    /2020-12/R/eclipse-jee-2020-12-R-win32-x86_64.zip


  Linux executable installer (64 Bits): 
  https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/2020-12/R/eclipse-jee-2020-12-R-linux-gtk-   x86_64.tar.gz


* Instalação do banco de dados utilizado.

  Instalação do MySQL Workbench: https://www.mysql.com/products/workbench/  para qualquer sistema operacional.



ORIENTAÇÕES PARA EXECUÇÃO DO PROJETO EM UMA MÁQUINA LOCAL

Como é uma aplicação distribuída fez-se necessário o desenvolvimento de dois sistemas para as especificações web e outro para a api.

1- Clonar os projetos no eclipse através do endereço do GitHub: 

 https://github.com/cleocardoso/PagamentoWeb.git

 https://github.com/cleocardoso/PagamentoApi

2- Importar  a aplicação Maven.

3 - Dentro da pasta "resource", edite o arquivo "application.properties" do projeto Pagamento Web nos campos:

* spring.datasource.username= "seu nome de usuário do banco de dados caso tenha (se não tiver entra com root)" 
* spring.datasource.password= "sua senha do banco caso tenha (se não tiver entra vazio)"

4 - Executar primeiramente o Projeto Api, depois o projeto Web,  através da classe principal. 

5- Com a aplicação já rodando, abrir um navegador e acessar o endereço dos links abaixo. 
     
* Visualiza a página inicial da aplicação, retorna a página de login  http://localhost:8080, onde o usuário poderá criar um cadastro caso não tenha, clicando no link cadastre-se.

* Retornar a página cadastre-se onde o usuário vai poder se cadastrar no sistema e logo em seguida fazer login: http://localhost:8080/cadastre-se   para o cadastro será necessário informar o nome, email, senha.

* Após se cadastrar o usuário poderá  ter acesso às funcionalidades do sistema.

6 - Executando o projeto o banco de dados será criado automaticamente no MySQL. Para isso é necessário ter instalado na máquina o MySQL Workbench. As especificações da conexão com o banco de dados se encontram no arquivo application.properties do projeto.

