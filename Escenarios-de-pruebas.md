|ID|Escenario|Descripción|Funcionalidades|Responsable|
|---|---|---|---|---|
|E1|El usuario editor quiere crear un nuevo post|  **Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta la creación de posts, **Cuando** ingreso nuevos datos como título y contenido al post, lo guardo y navego a la lista de posts, **Entonces** debería ver el post en la lista de post en estado DRAFT|F043,F001,F046,F005|Helvert|
|E2|El usuario editor quiere publicar un post que había creado previamente| **Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta el listado de post y busco un post en estado Draft, **Cuando** hago uso de la funcionalidad publicar, y voy al home del sitio **Entonces** el post debe quedar publicado y ser visible para cualquier usuario|F001,F002,F046,F006,F043|Helvert|
|E3|El usuario editor quiere cambiar el título de un post que había publicado anteriormente| **Dado** que soy un usuario administrador e ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero editar, **Cuando** cambio el título del post, guardo y luego voy al home del sitio, **Entonces** el post debe haber cambiado su título|F001,F002,F046,F006,F043|Helvert|
|E4|El usuario editor quiere despublicar un post para que no esté más visible en el home del sitio| **Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero despublicar, **Cuando** despublico el post y vuelvo a la página home del sitio **Entonces** el post no debe estar visible|F001,F002,F006,F046,F043|Helvert|
|E5|El usuario editor quiere eliminar un post que había publicado anteriormente|**Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero eliminar, **Cuando** elimino el post y vuelvo a la página home del sitio **Entonces** el post no debe estar visible |F001,F002,F007,F046,F043|Helvert|
|E6|El usuario crea una página| **Dado** que como soy usuario administrador requiero la creación de una nueva pagina y navego hasta creacion de paginas, **Cuando** al ingresar, diligencio una nueva pagina ingresando titulo y contenido, al finalizar navego a lista de paginas, **Entonces** debería ver la pagina en la lista de paginas en estado DRAFT |F043,F001,F046,F005|karen|
|E7|El usuario publica una página| **Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores, navego hasta el listado de paginas y busco una pagina en estado DRAFT, **Cuando** hago uso de la funcionalidad publicar, y voy al home del listado de paginas, **Entonces** la pagina debe quedar en estado PUBLISHED y ser visible para cualquier usuario |F001,F002,F046,F006,F043|karen|
|E8|El usuario actualiza una página|**Dado** que soy un usuario administrador e ingreso a la página de administradores y navego hasta el listado de paginas y busco la pagina que quiero actualizar, **Cuando** al ingesar actualizo la pagina, guardo y luego voy al home del listado de paginas, **Entonces** la pagina debe haber actualizado su información|F001,F002,F046,F006,F043|karen|
|E9|El usuario despublica una página| **Dado** que soy un usuario administrador ingreso a la página de administradores y navego hasta el listado de paginas y busco la pagina que quiero despublicar, **Cuando** despublico la pagina y vuelvo al home del listado de paginas, **Entonces** la pagina debe estar en estado DRAFT|F001,F002,F006,F046,F043|karen|
|E10|El usuario elimina una página| **Dado** que soy un usuario administrador ingreso a la página de administradores, navego hasta el listado de paginas, ingreso a la pagina que quiero eliminar, navego hasta settings y elimino la pagina, **Cuando** elimino la pagina y vuelvo al home del listado de paginas, **Entonces** la pagina no debe estar visible|F001,F002,F007,F046,F043|karen|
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

