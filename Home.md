# Equipo:
* Andrés Ramírez Restrepo
* Carlos Andrés García Aljure
* Iván Darío Chacón Uribe
* Sebastián Mateo Aya Trejos

# Menu de la entrega:

## Pros y Contras de las herramientas utilizadas:

### Ventajas de los monkey test
1. Permite generar e identificar errores que no son fáciles de detectar por los humanos.
2. La construcción de este tipo de pruebas no suelen ser costosas.
3. Este tipo de pruebas permite ahorrar recursos, dado que su ejecución se realiza más rápido en comparación a las pruebas realizadas por humanos.
4. Son pruebas que se pueden correr 24/7, sin un horario pre establecido ya que no son ejecutadas por humanos.

### Desventajas de los monkey test
1. Dada su naturaleza de aleatoriedad, la cantidad de errores encontrados puede ser un número pequeño y está sujeto al tiempo que demore su ejecución
2. Los eventos realizados en la ejecución de la prueba en su mayoría son inválidos, es decir, la prueba hace uso de elementos del sistema que sólo son componentes visuales.
3. Al ejecutar eventos aleatorios, hay una alta probabilidad que la herramienta se quede estancada en campos que solicitan datos idóneos y así no completar su tarea.

### Ventajas de los Rippers
1. Permite establecer la navegación entre las diferentes opciones del sistema, lo que conlleva a ejecutar la exploración de los diferentes elementos visuales y así, validar la correcta interacción de los componentes de la interfaz gráfica.
2. A través de la diversa interacción con los elementos visuales, se pueden detectar fallos que no son fáciles de captar por un humano.
3. Debido a sus características, los rippers generan un menor número de eventos inválidos en el sistema que se está probando, tal como clicks en lugares donde no existen componentes. 

### Desventajas de los Rippers
1. Dependiendo de la complejidad del sistema y del nivel de detalle de la exploración a realizar, la herramienta puede tener una ejecución demorada.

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

