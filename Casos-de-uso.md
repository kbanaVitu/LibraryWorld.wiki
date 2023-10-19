# Casos de uso completos
### Login - CDU002
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja utilizar as funcionalidades da aplicação
* **Garantia de sucesso:** Usuário entra na sua conta
* **Fluxo Principal:**
* * Usuário informa seu e-mail e sua senha
* * Sistema verifica se o e-mail existe no sistema
* * Sistema verifica se a senha informada é a mesma senha vinculada aquele e-mail
* * Sistema permite o acesso do usuário a sua conta
* **Fluxo Alternativo:**
* 1. E-mail não existe no sistema
* * * Sistema pede para que o usuário informe um e-mail ou senha válidos
* 2. Senha informada não está vinculada ao e-mail informado
* * * Sistema pede para que o usuário informe um e-mail ou senha válidos

### Edição de conta - CDU003
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja fazer modificações na sua conta
* **Garantia de sucesso:** Usuário modifica suas informações
* **Fluxo Principal:**
* * Usuário acessa a funcionalidade de Edição de conta
* * Usuário informa novo nome para conta
* * Usuário informa novo e-mail para conta
* * Usuário informa nova senha para conta
* * Sistema exige que o usuário informe seu e-mail e senha atual para confirmação
* * Sistema realiza as modificações

### Busca - CDU008
* **Ator principal:** Usuário
* **Interessados:**
* * Usuário deseja pesquisar por um livro ou autor
* **Garantia de sucesso:** Usuário obtém informações do que procurava
* **Fluxo Principal:**
* * A funcionalidade "Busca" é acessada
* * Usuário informa o termo de busca
* * Sistema checa se o termo existe no banco de dados
* * Sistema exibe as informações referentes ao termo buscado
* **Fluxo Alternativo:**
* 1. Termo não existe no banco de dados
* * * Sistema informa que não encontrou nada

### Notificar - CDU008
* **Pré-requisito:** Ter uma conta no sistema
* **Ator principal:** Sistema
* **Interessados:**
* * Usuário deseja receber informações sem ter que entrar no aplicativo
* **Garantia de sucesso**: O aplicativo envia notificação quando algo relacionado ao usuário acontece no sistema
* **Fluxo Principal:**
* * Sistema notifica o usuário dos seguintes ocorridos:
* * * Data de devolução está próxima
* * * Data de devolução expira
* * * Período de reserva chega ao fim
* * * Livro marcado pelo usuário fica disponível

# Casos de uso informais
* ### Visualizar a Lotação da Biblioteca - CDU004
O administrador pode adicionar a situação da biblioteca no sistema, em relação a quantidade de pessoas, para que os usuários possam visualizar como está sua ocupação. 

* ### Consultar Disponibilidade de um Livro - CDU005
Caso um usuário queira saber quais livros estão disponíveis ou quando determinado livro vai chegar à biblioteca, ele pode consultar o sistema e marcar o livro como de seu interesse para que seja notificado quando o livro estiver disponível.

* ### Associação ao Usuário - CDU006
Para que não aconteça de livros serem alugados ou reservados por um usuário e essas requisições entrem na conta de outro usuário, o sistema faz uma associação entre o pedido do usuário e o usuário para evitar que esses erros aconteçam. 

* ### Gerar Relatórios e Análises - CDU007
O sistema, ao fim de cada mês, gera um relatório com análises de todos os livros que foram alugados ou reservados, apresentando o título do livro, data de devolução e nome do usuário que alugou esse livro.

# Casos de uso resumidos
* ### Registrar Usuário - CDU010
1. Usuário informa o e-mail
1. Usuário informa nome completo
1. Usuário informa nome de exibição
1. Usuário informa a senha
1. Usuário informa, novamente, a senha para confirmação
1. Usuário aceita os termos e condições do cadastro
1. Sistema cadastra o usuário

* ### Remoção de conta - CDU011
1. Usuário acessa a opção "Excluir conta".
1. Sistema abre uma janela e pede para que o usuário informe seu e-mail e senha.
1. Sistema exclui a conta do usuário.

* ### Aluguel de livro - CDU001
1. Administrador informa nome do usuário e identificador do livro
1. Usuário informa sua senha
1. Sistema registra o aluguel

* ### Reservar livro - CDU009
1. Usuário seleciona a opção "Reservar livro" na página de um livro
1. Sistema marca o livro como reservado ao usuário por um período de tempo