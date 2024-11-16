# Pixelmatch

## Pros

- Permite realizar pruebas en plataforma móvil y plataforma web
- Utiliza lenguaje Gherkin lo cual facilita la definición de escenarios con stakeholders

## Contras

- Menor cantidad de integración y soporte de la comunidad

# Backstop

## Pros

- Configuración flexible y personalizable: Permite definir escenarios de prueba detallados con parámetros como resoluciones, rutas específicas, y configuraciones de navegación.

- Visualización de resultados clara: Genera reportes HTML intuitivos que muestran las capturas comparadas, resaltando diferencias visuales en forma de superposiciones o imágenes en paralelo.

- Integración con pipelines CI/CD: Es compatible con sistemas de integración continua como Jenkins, GitHub Actions o GitLab CI, permitiendo incorporar pruebas de regresión visual en los flujos de desarrollo.

## Contras

- Dependencia de navegadores modernos: Requiere navegadores basados en Chromium o Firefox, lo que puede limitar pruebas en navegadores más antiguos o menos comunes.

- Configuración inicial puede ser tediosa: Aunque la configuración es sencilla, definir adecuadamente escenarios detallados puede tomar tiempo, especialmente en aplicaciones complejas.

- Diferencias mínimas pueden generar alertas: Cambios menores (como sombras, renders en diferentes GPU o anti-aliasing) pueden ser detectados como errores, lo que aumenta el ruido en los reportes si no se afinan los parámetros de sensibilidad.