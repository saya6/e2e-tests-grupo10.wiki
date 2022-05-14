# Equipo:
* Andrés Ramírez Restrepo
* Carlos Andrés García Aljure
* Iván Darío Chacón Uribe
* Sebastián Mateo Aya Trejos

# Menu de la entrega:

## Pros y Contras de las herramientas utilizadas:
### Ventajas de Cypress
1. La construcción de pruebas End to End se realizan de manera sencilla.
2. La visualización de cómo la herramienta ejecuta el paso a pasos de las pruebas es una funcionalidad interactiva poderosa.
3. La herramienta genera artefactos como capturas de pantallas o logs, lo que permite identificar el proceso ejecutado.
4. La herramienta facilita la realización de debug a las pruebas, dado que esta almacena cada acción realizada.
5. La documentación de la herramienta es amplia, tanto en teoría como ejemplos prácticos.
6. La herramienta permite optimizar los recursos computacionales, dado que permite ejecutarse en modo headless, es decir que no haya visualización de la interfaz gráfica.
### Desventajas de Cypress
1. La herramienta está muy acoplada con Javascript, por ende, si el tester no conoce el lenguaje, no podrá user Cypress.
2. Dado lo anterior, se requiere una curva de aprendizaje alta.
3. Presenta limitantes a la hora de interactuar con la etiqueta <iframe> de HTML.
4. De acuerdo a la documentación, los navegadores Safari e Internet Explorer no son soportados por la herramienta.

## Kraken
### Ventajas de Kraken
1. Tiene una buena integración con archivos de configuración.
2. Permite interactuar con varias instancias de navegadores o móviles al mismo tiempo.
3. Permite tener una conversación entre desarrollo, QA y el negocio en el mismo idioma.
### Desventajas de Kraken
1. La documentación de la herramienta es poca.
2. La instalación y puesta en marcha de la herramienta no es sencilla.

## Pros y Contras de las herramientas utilizadas (Regresion visual):
### Ventajas de [Resemble.js](https://rsmbl.github.io/Resemble.js/)
1. API facil de usar
2. Permite la ejecucion desde la linea de comandos
3. Brinda una notoria potencia al comparar imágenes
### Desventajas de [Resemble.js](https://rsmbl.github.io/Resemble.js/)
1. Aunque cuenta con documentación, en algunos casos se queda corta, por lo cual, se hace necesario que esta sea más específica y abarque todos los tópicos existentes
2. A nivel de código fuente, el manejo de errores de los scripts ejecutados es complejo, dado que no cuenta con métodos que permiten gestionar los errores

### Ventajas de Backstop
1. Integra la comparación de imágenes de los escenarios ejecutados con la gestión realizada en los navegadores, generando reportes HTML
### Desventajas de Backstop.js
1. Al estar basada en Puppeteer, las automatizaciones realizadas usan solamente Chrome como navegador

