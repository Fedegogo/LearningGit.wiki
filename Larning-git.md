# 1. Estructura
# 2. Comandos
## 2.1 Comandos de configuracion

Listar las configuraciones:

`git config --global --list`



### 2.1.1 Configurar nombre y email.
Listar el nombre de git desde la consola de comandos:

`git config --global user.name
`

Configurar el nombre:

`git config --global user.name "Nombre"
`

Configurar correo:

`git config --global user.email "email@email.com"
`

### 2.1.2 Configurar colores

`git config --global color.ui true
`

## 2.2 Iniciar un proyecto git

Inicio de un proyecto, git comienza a monitorear los cambios:

`git init`

Estado del proyecto.

`git status`

Añadir archivo que se le hará commit, es decir pasaron de **working direcitry a stage**

`git add`

Para unstage

`git rm --cached <file>`

Guardar los cambios.

`git commit -m "My first commit"`

