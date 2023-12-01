* **OPERAÇÃO:** Reserva Livro //MODIFICAÇÃO, NOTIFICAÇÃO, CHECAGEM
* **REFERÊNCIA CRUZADA:** Reservar livro - CDU007
* **PRÉ-CONDIÇÕES:**
1. O usuário está logado no sistema
1. A página do livro exibe a opção "Reservar livro"
* **PÓS-CONDIÇÕES:** O livro é marcado como reservado para o usuário que realizou a ação (modificação)

***

* **OPERAÇÃO:** Registra Aluguel
* **REFERÊNCIA CRUZADA:** Aluguel de livro - CDU008
* **PRÉ-CONDIÇÕES:**
1. O administrador está logado no sistema
1. O livro que será alugado está disponível na biblioteca.
1. O administrador possui o identificador único (ID) do livro e o nome de usuário do cliente.
1. O cliente informa sua senha para autenticação
* **PÓS-CONDIÇÕES:**
1. O livro é registrado como alugado para o usuário especificado (modificação)
1. O status do livro é atualizado para refletir que ele está atualmente emprestado (modificação)
1. O histórico de empréstimos do usuário é atualizado para incluir o novo aluguel (modificação)
1. O usuário recebe uma confirmação do aluguel, com informações sobre o livro alugado e a data de devolução. (notificação)

***

* **OPERAÇÃO:** Checar Disponibilidade
* **REFERÊNCIA CRUZADA:** Consultar Disponibilidade de um Livro - CDU010
* **PRÉ-CONDIÇÕES:**
1. O usuário está logado no sistema
1. O livro que está sendo consultado está cadastrado no sistema
* **PÓS-CONDIÇÕES:** O sistema exibe informações sobre a disponibilidade do livro consultado, como a data prevista de chegada ou a data de devolução de outro usuário. (checagem)