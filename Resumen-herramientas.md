# Kraken

## Pros

- Permite realizar pruebas en plataforma móvil y plataforma web
- Utiliza lenguaje Gherkin lo cual facilita la definición de escenarios con stakeholders

## Contras

- Menor cantidad de integración y soporte de la comunidad

# Playwright (Escogida)

## Pros

- Soporte para múltiples navegadores (Chrome, Firefox, WebKit/Safari) y múltiples pestañas.
- Permite automatización en diferentes dispositivos y resoluciones.
- Funciones de aislamiento de contexto para pruebas concurrentes.
- Soporte completo para headless y headful, permitiendo pruebas de visualización y pruebas de rendimiento.
- Buena documentación y comunidad en crecimiento.
- Buen manejo de los tiempos de espera para detectar si un elemento se encuentra disponible para interactuar

## Contras

- Menor enfoque en aplicaciones móviles (no diseñado para pruebas nativas en móviles).

# Cypress
## Pros
- Ideal para pruebas de frontend de aplicaciones web.
- Excelente para pruebas end-to-end en aplicaciones web modernas.
- Gran comunidad y abundante documentación.
- Tiempo de configuración rápido y fácil.
- Informes claros y herramientas de depuración integradas.
## Contras
- Limitado en soporte para múltiples navegadores (funciona mejor en Chrome y Firefox).
- No es adecuado para pruebas de aplicaciones móviles nativas.
- No soporta múltiples pestañas o ventanas. 

# Puppeeter
## Pros
- Desarrollado por Google para la automatización de Chrome.
- Buena integración con Node.js.
- Ideal para scraping y automatización de tareas repetitivas en Chrome.
- Excelente para generar PDFs y capturas de pantalla de páginas web.
- Gran flexibilidad en personalización de scripts.
## Contras
- Limitado principalmente a Chrome (aunque hay soporte experimental para otros navegadores).
- No incluye funcionalidades avanzadas de pruebas como Cypress o Playwright.
- Requiere una curva de aprendizaje en comparación con Cypress, al no ser enfocado en pruebas automatizadas


