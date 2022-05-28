# Descripción de estrategias para generación de datos para los escenarios de pruebas

Para la generación de los escenarios de pruebas, se realizó la siguiente distribución

* 10 Casos con pool de datos a priori
* 10 Casos con pool de datos pseudoaleatorios
* 10 Casos con datos aleatorios

Los escenarios incluyeron las siguientes funcionalidades:

* Creación de posts

### Generación de datos

* Los datos a priori se generaron en un archivo .JSON con la herramienta Mockaroo
* Los datos pseudoaleatorios se obtiene a través de un API Rest generada con la herramienta Mockaroo, esta API es consumida justo antes de iniciar la ejecución de los escenarios
* Los datos aleatorios se generaron en cada ejecución de los escenarios haciendo uso de la herramienta Faker

