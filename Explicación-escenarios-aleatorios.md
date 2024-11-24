
# Código

Para la generación de escenarios decidimos usar playwright con mockaroo y faker. Para mockaroo creamos una conexión a la API que nos permite obtener los datos para cada escenario. 

### Pool de datos pseudoaleatorio - Mockaroo

Para la generación de datos pseudoaleatorios decidimos usar Mockaroo ya que este nos permite generar datos pseudoaleatorios que se ajustan a un esquema predefinido.

![image](https://github.com/user-attachments/assets/c3ef3fa2-26c3-4dcf-ade1-9e72cf7b768d)

_Conexión a mockaroo_


![image](https://github.com/user-attachments/assets/7813ca4f-c717-4df7-ba4d-a9b1d3729540)

_APIs_

### Pool de datos a priori
Los datos a priori se almacenan en un JSON en el que se encuentra un esquema de datos que incluye todas las entidades, estos datos se generaron definiendo su estructura para cada escenario


![image](https://github.com/user-attachments/assets/009a4e76-78cd-48e8-8833-f85bae01e540)

![image](https://github.com/user-attachments/assets/ea98587d-cc1a-47a0-a002-59e00202f3e5)

_data-models\priori-db.json_


### Escenario aleatorio - Random

Para la generación de datos aleatorios se utiliza faker, se crea una clase Data generator que retorna el objeto faker y con este se generan los datos dinámicamente en cada escenario en tiempo de ejecución.

![image](https://github.com/user-attachments/assets/fbed6423-fb44-4d63-ad7b-49df4d4b2f96)


## Data generator

Esta conexión a los datos se maneja desde una clase abstracta que nos permite manejar como las pruebas obtienen los datos, esta clase se llama data-generator-abstract. Esta implementación se hace por dtos que retornan los campos que se van pidiendo en tiempo de ejecución.

![image](https://github.com/user-attachments/assets/4dd0b3d6-ec24-4af8-87ab-080d94f4dd0f)

![image](https://github.com/user-attachments/assets/32c9dbbd-8d0d-48c7-a832-c87ac6daddf6)

_data-models\data-generator.abstract.js_

En esa clase se hace el manejo de los datos de acuerdo al tipo de pruebas que se estan ejecutando. Por cada entidad se implementó un data generator:

![image](https://github.com/user-attachments/assets/22d7f01b-65a6-4d2c-8e41-3c55dcce1c98)

_data-models\data-generator.abstract.js_


En las pruebas se decidió usar playwright ya que este era mas versátil para generar escenarios dinámicamente sin escribirlos a mano. Por cada feature generamos escenarios que se ejecutan 4 veces por cada tipo de generación de datos usada. Esto lo podemos ver en el archivo playwright-tests\data-generation\data-generation.spec.js.

![image](https://github.com/user-attachments/assets/4c2f8dd7-f455-4bd9-a5a3-7d7f8a899a65)

_Cantidad de escenarios_

Ahora, para los escenarios se van obteniendo datos del datapool según el índice del objeto para asegurar que sean datos diferentes, en caso de que el datapool esta vacío quiere decir que estamos en rand por lo que el DataGenerator se retorna como faker y lo usamos para generar los datos

![image](https://github.com/user-attachments/assets/ccf83be7-5f9f-46fb-a186-1763c44f3f7f)


# Comandos

Los comandos los cuales se encuentran en el package.json ejecutan las pruebas en la carpeta seleccionada(playwright-tests\data-generation\data-generation.spec.js) y definen la variable de entorno que dicta como van a generar los datos los data generators

![image](https://github.com/user-attachments/assets/d1ab130b-0d04-4b65-8496-427108f86fa6)

_package.json_