# PHP Token

## REST

### Criar Token para usuario
**URL:** http://endereco/api.php?funcao=criarToken&usuario=nomeUsuario

**Resposta (JSON):**

`{"funcao":"criarToken","erro":"0","resposta":{"token":"nr_token","usuario":"nome_usuario"}}`

### Checa validade do token de usuario
**URL:** http://endereco/api.php?funcao=validarToken&usuario=nomeUsuario&token=valortoken

**Resposta (JSON):**

`{"funcao":"validarToken","erro":"0","resposta":{"token":"nr_token","usuario":"nome_usuario","statusValidacao":true|false}}`

### Destroi todos os tokens
**URL:** http://endereco/api.php?funcao=destroiTodosTokenUsuario&usuario=nomeUsuario

**Resposta (JSON):**

`{"funcao":"destroiTodosTokenUsuario","erro":"0","reposta":{"usuario":"nomeUsuario"}}`

## PHP
* Variável $lifetime é o tempo em segundos da duração do token
* iToken.php é o componente que utilizei (Créditos para Aleksandar Zivanovic)
* token.php é conjunto de funções para validação
* api.php é onde o REST está executando

## Javascript
* index.js é onde ocorre todo processo