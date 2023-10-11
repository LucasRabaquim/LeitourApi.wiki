Rota da Controller: ("api/Posts/")

Métodos:
<br>

**GetPosts**
<br>`Objetivo: Retorna todos os posts do sistema`
<br>`Método HTTP: GET`
<br>`Rota: ("")`
<br>`Parâmetros:()`
<br>Possíveis retornos:
* (200) Retorna todos os posts do sistema
* (404) Mensagem de erro: o sistema não possui posts
<br>

**GetPost**
<br>`Objetivo: Retornar o post pelo id`
<br>`Método HTTP: GET`
<br>`Rota: ("{id}")`
<br>`Parâmetros:(`
<br>`url: int id`
<br>`)`
<br>Possíveis retornos:
* (200) Retorna o usuário com o id especificado
* (404) Mensagem de erro: o usuário não existe
<br>

**GetPostsByEmail**
<br>`Objetivo: Retornar os posts feitos pelo usuário com o email especificado`
<br>`Método HTTP: GET`
<br>`Rota: ("email/{email}")`
<br>`Parâmetros:(`
<br>`url: String email`
<br>`)`
<br>Possíveis retornos:
* (200) Retorna os posts do usuário com o email especificado
* (404) Mensagem de erro: o usuário não existe
* (404) Mensagem de erro: o usuário não possui posts
<br>

**PostPost**
<br>`Objetivo: Adicionar um post`
<br>`Método HTTP: POST`
<br>`Rota: ("")`
<br>`Parâmetros:(`
<br>`header:String token`
<br>`body: Objeto post`
<br>`)`
<br>Possíveis retornos:
* (200) Post Criado
* (401) Mensagem de Erro: você não tem permissão
* (400) Mensagem de Erro: usuário está desativado
<br>

**PutPost**
<br>`Objetivo: Atualiza um post`
<br>`Método HTTP: PUT`
<br>`Rota: ("{id}")`
<br>`Parâmetros:(`
<br>`url: int id`
<br>`header: String token`
<br>`body: Objeto post`
<br>`)`
<br>Possíveis retornos:
* (200) Usuário alterado
* (404) Mensagem de Erro: post não existe
* (401) Mensagem de Erro: você não tem permissão
<br>

**DeletePost**
<br>`Objetivo: Atualiza um post`
<br>`Método HTTP: DELETE`
<br>`Rota: ("{id}")`
<br>`Parâmetros:(`
<br>`url: int id`
<br>`header: String token`
<br>`)`
<br>Possíveis retornos:
* (200) Post Deletado
* (401) Mensagem de Erro: você não tem permissão

