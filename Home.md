# Proyecto Pruebas automatizadas

### Miembros

Angel Yecid Henao Bedoya | <ay.henao@uniandes.edu.co>

Carlos Arturo Rico Salazar | <c.ricos@uniandes.edu.co>

Santiago Gomez Perdomo | <s.gomezp2345@uniandes.edu.co>

Julian Ricardo Villate Torres | <j.villatet@uniandes.edu.co>

### Contenido

- [Funcionalidades](https://github.com/CarlosRicoS/MISW-4103-ABP-W5/wiki/Funcionalidades)
- [Escenarios](https://github.com/CarlosRicoS/MISW-4103-ABP-W5/wiki/Escenarios)
- [Pros y contras](https://github.com/CarlosRicoS/MISW-4103-ABP-W5/wiki/Pros-y-contras-regresión-visual)
- [Video explicativo](https://youtu.be/SWfzMcM4lvQ)
- [Estrategia 1](https://uniandes-my.sharepoint.com/:b:/r/personal/ay_henao_uniandes_edu_co/Documents/Estrategia1-pruebas_w6.pdf?csf=1&web=1&e=odoKer)
- [Estrategia 2](https://uniandes-my.sharepoint.com/:b:/g/personal/j_villatet_uniandes_edu_co/EdC67U3PkhJKu0_ll0ldx_EBl1gAaTJUBml4YMmcW-kwfg?e=4bVd3e)
- [Video semana 6](https://github.com/CarlosRicoS/MISW-4103-ABP-W5/wiki/Funcionalidades)
- [Sistema de incidencias semanas 6 y 7](https://github.com/CarlosRicoS/MISW-4103-ABP/issues)


- [Descripción de generación de 120 escenarios semana 7]()

### Resumen

Debido a las preocupaciones sobre los cambios de la versión RC, se instaló una versión anterior que sirvió como base (versión base) para garantizar la calidad de la aplicación a lo largo del tiempo mediante la ejecución de pruebas de regresión visual (VRT). Para este propósito, se realizaron las siguientes acciones:

Se implementó la toma de capturas de pantalla en las pruebas existentes, tanto en Kraken como en otra herramienta seleccionada. Las capturas se configuraron para realizarse después de cada paso ejecutado, con el objetivo final de permitir la comparación de dichas capturas.

Se ejecutaron los 40 escenarios modificados en la versión actual (versión RC).

Se utilizó la versión 4.5 de la ABP (Ghost) como versión base. Para facilitar el despliegue de las diferentes versiones de la aplicación, se recomendó y empleó Docker siguiendo un tutorial específico.

Se seleccionaron 10 escenarios representativos de distintas funcionalidades para implementarlos y ejecutarlos en la versión base, ejecutándolos en modo de regresión visual a nivel de paso ejecutado.

Se construyeron scripts para las pruebas de regresión visual, capaces de analizar automáticamente los resultados de ejecución a partir de dos carpetas de capturas de pantalla. Los scripts generan un reporte HTML con los pasos ejecutados, las capturas de ambas versiones y las diferencias visuales identificadas.

Se desarrollaron dos scripts, uno para Kraken y otro para la herramienta de elección, utilizando dos herramientas de comparación de imágenes: Pixelmatch y BackstopJS. Cada herramienta fue asignada a una solución específica (Backstop para Kraken y Pixelmatch para la Playwright).

Las diferencias visuales identificadas se registraron en el sistema de incidencias, generando un reporte por cada discrepancia encontrada.

Finalmente, se redactó un resumen de los pros y los contras de cada herramienta utilizada. Este análisis quedó documentado como una página en la wiki del repositorio, accesible para futuras referencias.