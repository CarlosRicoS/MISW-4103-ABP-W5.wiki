# Escenarios de pruebas

| Id Escenario | Nombre | Descripción | Funcionalidad |
| --- | --- | --- | --- |
| EP-001 | Crear una página nueva y publicarla de inmediato | Se crea una nueva página desde cero y se publica de inmediato, la página debe quedar publicada | Crear una página |
| EP-002 | Crear una página nueva y guardarla como borrador | Se crea una nueva página desde cero pero no se publica, la página debe quedar creada con un borrador sin publicar. | Crear una página |
| EP-003 | Crear una página nueva y previsualizar la publicación | Se crea una página nueva y se valida que sea posible previsualizarla antes de ser publicada. | Crear una página |
| EP-004 | Editar título y contenido de una página existente y publicarla | Se edita el título y contenido de la página de una página ya creada, la página debe quedar actualizada con los cambios. | Editar una página |
| EP-005 | Editar página publicada, cambiar a borrador y previsualizar. | Editar una página ya publicada, cambiando su estado a no publicada, la página debe quedar como un borrador | Editar una página |
| EP-006 | Crear un post en el mismo instante desde 0 | Al intentar crear un post, y ponerle un título y ponerle un subtítulo y dar click en publish y dar click en "continue, final review" y dar click en "publish post, right now" y dar click en la "x" de la ventana emergente, el post debe aparecer como publicado. | Crear un Post |
| EP-007 | Crear un post  y programar fecha de lanzamiento | Al intentar crear un post, y ponerle un título y ponerle un subtítulo y dar click en publish y dar click en "Right now", y dar click en "schedule for later", y dar click en "continue, final review" y dar click en "publish post, on ...", y dar click en la "x" de la ventana emergente,  el post debe aparecer como publicado en un periodo de 10 min.| Crear un Post |
| EP-008 | Guardar un post en la seccion de borradores y luego crearlo | Al intentar crear un post, y ponerle un título y ponerle un subtítulo y dar click en "< Posts", y darle click en Drafts, y darle click en el primer borrador que aparezca, y dar click en publish y dar click en "continue, final review" y dar click en "publish post, right now" y dar click en la "x" de la ventana emergente, el post debe aparecer como publicado.  | Crear un Post |
| EP-009 | Actualizar un post ya publicado | Al intentar dar click en "published", y dar click en el primer post, y cambiar el título, y cambiar el subtítulo, y dar click en publish y dar click en "continue, final review" y dar click en "publish post, right now" y dar click en la "x" de la ventana emergente, el post debe aparecer como publicado.| Crear un post |
| EP-010 | Eliminar un post desde los borradores | Al intentar crear un post, y ponerle un título y ponerle un subtítulo y dar click en "< Posts", y darle click en Drafts, y darle click en el primer borrador que aparezca, y dar click en "settings", y dar click en "delete post", y dar click en "delete", el post debe quedar eliminado | Crear un Post |
| EP-011 | Prueba acceso credenciales invalidas... | ... | Seguimiento de un post |
| EP-012 | Prueba acceso credenciales invalidas... | ... | Seguimiento de un post |
| EP-013 | Prueba acceso credenciales invalidas... | ... | Seguimiento de un post |
| EP-014 | Prueba acceso credenciales invalidas... | ... | Seguimiento de un post |
| EP-015 | Prueba acceso credenciales invalidas... | ... | Seguimiento de un post |
| EP-016 | Editar una página asignando un tag | Se edita una página asignando un tag, se valida que la página aparezca con el tag | Editar Página|
| EP-017 | Guardar miembro nuevo con formulario vacío | Al intentar crear un miembro nuevo y guardar el formulario vacío, el input de email debe mostrar un error de validación del campo que diga "Please enter an email."  | Registro de un miembro |
| EP-018 | Guardar miembro nuevo con email inválido | Al intentar crear un miembro nuevo y guardar el formulario con un email no válido, el input de email debe mostrar un error de validación del campo que diga "Invalid Email." | Registro de un miembro |
| EP-019 | Mostrar advertencia al intentar salir de formulario de creación de miembro | Al intentar salir del formulario de creación del miembro se debería mostrar un popup de advertencia | Registro de un miembro |
| EP-020 | Guardar nuevo miembro exitoso | Al diligenciar el formulario con los campos requeridos debería permitir crear un nuevo miembro | Registro de un miembro |