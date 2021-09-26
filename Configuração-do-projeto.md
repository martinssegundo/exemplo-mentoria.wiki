# Clonar no github

Clone esse repositório com em uma pasta dentro do seu computador, para isto basta usar o comando abaixo:

**git clone https://github.com/martinssegudo/exemplo-mentoria.git**


# Configurando no IntelliJ

1. Abra o seu IntelliJ e vá em File -> Open
2. Escolha a pasta exemplo-mentoria
3. Novamente no IntelliJ acesse a aba maven, geralmente localizada no canto direito da tela
4. Localize o nome do projeto "exemplo-mentoria" expanda na seta e expanda também a opção lifecycle
5. Segure ctrl e escolha as opções "clean" e "install"
6. Aperte o play ao lado do "+" ainda na aba do mavem
7. Quando finalizar o passo anterior expanda o projeto e localize o arquivo "MentoriaSkeletonJavaApplication"
8. Click com o botão direito no arquivo e escolha a opção "Run"


# Acessando o swagger do projeto

Abra o browser e coloque e acesse o endereço: 

[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

Se o projeto estiver rodando normalmente o swagger com todas as opções estará disponível na sua tela.


# Acessando o banco

Em uma outra aba coloque o endereço abaixo:

[http://localhost:8080/h2-console](http://localhost:8080/h2-console)

No campo "JDBC URL:" verifique se esta com o valor abaixo:

**jdbc:h2:mem:testdb**

O login e senha é a seguinte

login: sa

senha: 

Não existe senha definida para o H2 (Banco de dados), então não precisa preencher nada.






