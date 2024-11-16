# Escenarios de pruebas de regresión visual

| Id Escenario | Nombre | Descripción | Funcionalidad |
| --- | --- | --- | --- |
| EP-001 | Crear una página nueva y publicarla de inmediato | Se crea una nueva página desde cero y se publica de inmediato, la página debe quedar publicada | Crear una página |
| EP-002 | Crear una página nueva y guardarla como borrador | Se crea una nueva página desde cero pero no se publica, la página debe quedar creada con un borrador sin publicar. | Crear una página |
| EP-004 | Editar título y contenido de una página existente y publicarla | Se edita el título y contenido de la página de una página ya creada, la página debe quedar actualizada con los cambios. | Editar una página |
| EP-005 | Editar página publicada, cambiar a borrador y previsualizar. | Editar una página ya publicada, cambiando su estado a no publicada, la página debe quedar como un borrador | Editar una página |
| EP-006 | Crear un post en el mismo instante | Al intentar crear un post, y ponerle un título y ponerle un subtítulo y dar click en publish y dar click en "continue, final review" y dar click en "publish post, right now" y dar click en la "x" de la ventana emergente, el post debe aparecer como publicado. | Crear un Post |
| EP-007 | Crear un post  y programar fecha de lanzamiento | Al intentar crear un post, y ponerle un título y ponerle un subtítulo y dar click en publish y dar click en "Right now", y dar click en "schedule for later", y dar click en "continue, final review" y dar click en "publish post, on ...", y dar click en la "x" de la ventana emergente,  el post debe aparecer como publicado en un periodo de 10 min.| Crear un Post |
| EP-011 | Visualizar todos los posts | Se accede a la pagina de posts y en el filtro se selecciona ver todos, en la pagina deben aparecer todos los posts del usuario y no debe aparecer ningún filtro | Seguimiento de un post |
| EP-012 | Ver posts para miembros | Al abrir la vista de posts se selecciona el filtro acceso y se selecciona la opción "miembros", ahora los posts que aparecen deben ser a los que solo tienen acceso los miembros, el parámetro aparece en la URL | Seguimiento de un post |
| EP-017 | Guardar miembro nuevo con formulario vacío | Al intentar crear un miembro nuevo y guardar el formulario vacío, el input de email debe mostrar un error de validación del campo que diga "Please enter an email."  | Registro de un miembro |
| EP-018 | Guardar miembro nuevo con email inválido | Al intentar crear un miembro nuevo y guardar el formulario con un email no válido, el input de email debe mostrar un error de validación del campo que diga "Invalid Email." | Registro de un miembro |

