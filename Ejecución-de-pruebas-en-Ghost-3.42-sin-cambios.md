## Cypress
A continuación se adjuntan captures de la ejecución de los escenarios de pruebas de Cypress en la versión 5.14 y 3.42 de Ghost, y se obtuvo el siguiente resultado

### Ghost 5.14
Pasaron los 20 escenarios de pruebas

![image](https://github.com/orlandoarnedouniandes/ghost-pruebas-e-2-e/assets/142272460/e16142b1-07c9-4ff9-b316-e90388453043)

### Ghost 3.42 
Pasaron 2, y fallaron 18 escenarios de pruebas

![image](https://github.com/orlandoarnedouniandes/ghost-pruebas-e-2-e/assets/142272460/5543eabe-ccbf-4779-a240-b0b420c1b89c)

## Kraken

### Que pruebas fallaron?:
•	La gran mayoría de las pruebas tuvieron que ser editadas debido a los selectores que no pudieron ser encontrados en la versión de esta semana.

### Que tuvimos que cambiar?:
•	Tuvimos que editar los pasos para localizar los elementos de la UI
•	Creamos un proyecto para editar y ejecutar las pruebas de Kraken versión 3.42 y de esta forma no afectar las pruebas de la semana anterior que aplican a una versión diferente 
•	Adicionamos capturas de pantalla para todos los pasos obteniendo un registro del antes y el después de cada paso dentro de la ejecución de las pruebas

### Estrategia para poder generar el reporte VRT:
1.	Adición de capturas de pantalla para todos los pasos dentro del repositorio actual
2.	Creación de una copia del proyecto para ejecutar los cambios pertinentes a la versión 3.42
3.	Ejecución de los escenarios seleccionados en la versión de la semana anterior
4.	Obtener folder de resultados del paso anterior
5.	Ejecución de los escenarios seleccionados en la versión 3.42
6.	Obtener folder de resultados del paso anterior
7.	Comparación de los dos fólderes versión1 Vs version2
8.	Obtener folder de resultados del paso anterior
