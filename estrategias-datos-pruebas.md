# Descripción de estrategias para generación de datos para los escenarios de pruebas

Para la generación de los 120 escenarios de pruebas, se realizó la siguiente distribución

* 40 Casos con pool de datos a priori
* 40 Casos con pool de datos pseudoaleatorios
* 40 Casos con datos aleatorios

Los escenarios incluyeron las siguientes funcionalidades:

* Creación de posts
* Creación de tags
* Creación de miembros
* Edición de miembros

### Generación de datos

* Los datos a priori se generaron en un archivo .JSON con la herramienta Mockaroo
* Los datos pseudoaleatorios se obtiene a través de un API Rest generada con la herramienta Mockaroo, esta API es consumida justo antes de iniciar la ejecución de los escenarios
* Los datos aleatorios se generaron en cada ejecución de los escenarios haciendo uso de la herramienta Faker

