Rota da Controller: ("api/User/")

Métodos:
<br>
**Authenticate**
<br>`Objetivo: Logar no Sistema`
<br>`Método HTTP: POST`
<br>`Rota: ("login")`
<br>`Parâmetros:(`
<br>`body: Objeto Usuario`
<br>`)`
<br>Possíveis retornos:
* Usuário com Token de autenticação
* Mensagem de Erro: usuário não existe
* Mensagem de Erro: usuário está desativado
* Mensagem de Erro: Senha incorreta
<br>

**AddUser**
<br>`Objetivo: Registrar um novo usuário no sozinho`
<br>`Método HTTP: POST`
<br>`Rota: ("register")`
<br>`Parâmetros:(`
<br>`body: Objeto Usuario`
<br>`)`
<br>Possíveis retornos:
* Usuário com Token de autenticação
* Mensagem de Erro: usuário já existe
<br>

**GetUsers**
<br>`Objetivo: Retorna todos os usuários do sistema`
<br>`Método HTTP: GET`
<br>`Rota: ("")`
<br>`Parâmetros:()`
<br>Possíveis retornos:
* Retorna todos os usuários do sistema
<br>

**GetUser**
<br>`Objetivo: Retornar o usuário pelo id`
<br>`Método HTTP: GET`
<br>`Rota: ("{id}")`
<br>`Parâmetros:(`
<br>`url: int id`
<br>`)`
<br>Possíveis retornos:
* Retorna o usuário com o id especificado
* Mensagem de erro: o usuário não existe
<br>

**GetUserByEmail**
<br>`Objetivo: Retornar o usuário pelo email`
<br>`Método HTTP: GET`
<br>`Rota: ("email/{email}")`
<br>`Parâmetros:(`
<br>`url: String email`
<br>`)`
<br>Possíveis retornos:
* Retorna o usuário com o email especificado
* Mensagem de erro: o usuário não existe
<br>

**PutUser**
<br>`Objetivo: Editar o usuário`
<br>`Método HTTP: PUT`
<br>`Rota: ("alter")`
<br>`Parâmetros:(`
<br>`header:String token`
<br>`body: Objeto Usuario`
<br>`)`
<br>Possíveis retornos:
* Usuário alterado
* Mensagem de Erro: usuário não existe
* Mensagem de Erro: usuário está desativado
* Mensagem de Erro: você não tem permissão
<br>

**DeactivateUser**
<br>`Objetivo: Desativar o usuário`
<br>`Método HTTP: DELETE`
<br>`Rota: ("deactivate")`
<br>`Parâmetros:(`
<br>`header:String token`
<br>`)`
<br>Possíveis retornos:
* Usuário alterado
* Mensagem de Erro: usuário não existe
* Mensagem de Erro: usuário está desativado
* Mensagem de Erro: você não tem permissão

