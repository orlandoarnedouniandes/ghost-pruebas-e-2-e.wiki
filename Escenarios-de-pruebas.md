|ID|Escenario|Descripción|Funcionalidades|Responsable|
|---|---|---|---|---|
|E1|El usuario editor quiere crear un nuevo post|  **Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta la creación de posts, **Cuando** ingreso nuevos datos como título y contenido al post, lo guardo y navego a la lista de posts, **Entonces** debería ver el post en la lista de post en estado DRAFT|F043,F001,F046,F005|Helvert|
|E2|El usuario editor quiere publicar un post que había creado previamente| **Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta el listado de post y busco un post en estado Draft, **Cuando** hago uso de la funcionalidad publicar, y voy al home del sitio **Entonces** el post debe quedar publicado y ser visible para cualquier usuario|F001,F002,F046,F006,F043|Helvert|
|E3|El usuario editor quiere cambiar el título de un post que había publicado anteriormente| **Dado** que soy un usuario administrador e ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero editar, **Cuando** cambio el título del post, guardo y luego voy al home del sitio, **Entonces** el post debe haber cambiado su título|F001,F002,F046,F006,F043|Helvert|
|E4|El usuario editor quiere despublicar un post para que no esté más visible en el home del sitio| **Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero despublicar, **Cuando** despublico el post y vuelvo a la página home del sitio **Entonces** el post no debe estar visible|F001,F002,F006,F046,F043|Helvert|
|E5|El usuario editor quiere eliminar un post que había publicado anteriormente|**Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero eliminar, **Cuando** elimino el post y vuelvo a la página home del sitio **Entonces** el post no debe estar visible |F001,F002,F0076,F046,F043|Helvert|
|E6|Crear página| ||karen|
|E7|Publicar Página| ||karen|
|E8|Despublicar Página|||karen|
|E9|Actualizar  página| ||karen|
|E10|Eliminar Página|  ||karen|
|E11|Crear Tag|||andres|
|E12|Usar tag en un post o en una pagina|||andres|
|E13|Editar Tag|||andres|
|E14|Eliminar tag|||andres|
|E15|Profile Actualizar slug|||orlando|
|E16|Profile Actualizar nombre|||orlando|
|E17|general Actualizar titulo del sitio|||orlando|
|E18|general Actualizar descripcion del sitio|||andres|
|E19|general- navigation add link|||orlando
|E20|general- navigation delete link|||orlando|

