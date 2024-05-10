## Escenarios usando Resemble JS

|ID|Escenario|Descripción|Funcionalidades|
|---|---|---|---|
|E4|El usuario editor quiere despublicar un post para que no esté más visible en el home del sitio| **Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero despublicar, **Cuando** despublico el post y vuelvo a la página home del sitio **Entonces** el post no debe estar visible|F001,F002,F006,F046,F043|
|E5|El usuario editor quiere eliminar un post que había publicado anteriormente|**Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero eliminar, **Cuando** elimino el post y vuelvo a la página home del sitio **Entonces** el post no debe estar visible |F001,F002,F007,F046,F043|
|E9|El usuario despublica una página| **Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de páginas y busco la página que quiero despublicar, **Cuando** despublico la página y vuelvo al home del listado de páginas, **Entonces** la página debe estar en estado DRAFT|F001,F002,F006,F046,F043|
|E11|El usuario crea un tag|**Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta la creación de tags, **Cuando** ingreso nuevo tag indico nombre, color, slug y descripción, lo guardo y navego a la lista de tags, **Entonces** debería ver el tag en la lista|F001,F018,F045|
|E12|Usar tag en un post o en una página|**Dado** que soy un usuario administrador e ingreso a la página de administradores y navego hasta el listado de tags y busco el tag que quiero usar, **Cuando** reo un nuevo post, uso el tag en la creación del post, voy al home del sitio y navego hacia el post  **Entonces** el tag debe existir dentro de los tags de la publicación  |F001,F002,F005,F046,F043|
|E13|El usuario edita un tag|**Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta la lista de tags, **Cuando** ingreso a un tag de la lista para editarlo, cambio el nombre del tag **Entonces** debería ver el tag en la lista con el nuevo nombre asignado|F001,F019,F045|
|E14|El usuario elimina un tag|**Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta la lista de tags, **Cuando** ingreso a un tag de la lista para eliminarlo, doy clic en el botón el eliminar y confirmo su eliminación **Entonces** debería desaparecer el tag de la lista|F001,F020,F045|
|E15|El usuario actualiza su pagina de autor|**Dado** que soy un administrador del sistema e ingreso a la página de inicio de sesión, **cuando** inicio sesión, y navego hasta mi perfil para modificar el slug de usuario, y guardo los cambios, **entonces** debería ver el nuevo slug o nombre de usuario en el perfil actualizado y disponible para navegar en el sitio|F001,F031|
|E16|Profile Actualizar nombre|**Dado** que soy un administrador del sistema e ingreso a la página de inicio de sesión, **cuando** inicio sesión, y navego hasta mi perfil para modificar el nombre completo, y guardo los cambios, **entonces** debería ver el nuevo nombre completo en el perfil actualizado|F001,F031|


## Escenarios usando BackStop JS

|ID|Escenario|Descripción|Funcionalidades|
|---|---|---|---|
|E4|El usuario editor quiere despublicar un post para que no esté más visible en el home del sitio| **Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero despublicar, **Cuando** despublico el post y vuelvo a la página home del sitio **Entonces** el post no debe estar visible|F001,F002,F006,F046,F043|



