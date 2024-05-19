### Como hemos implementado la generación de datos automáticamente en el proyecto de kraken?
1.Para la generación de datos a-priori, pseudo aleatorio y aleatorio.

a. Se adiciona un modulo que contiene cada implementación

![image](https://github.com/orlandoarnedouniandes/ghost-pruebas-e-2-e/assets/142272460/93af7cf8-1e98-4324-b61f-d0a27722ab15)

![image](https://github.com/orlandoarnedouniandes/ghost-pruebas-e-2-e/assets/142272460/d210a748-a7b2-4c85-a481-d8b8a2f06594)

![image](https://github.com/orlandoarnedouniandes/ghost-pruebas-e-2-e/assets/142272460/191b8c7a-5dd7-431b-bc0d-1727b8293ab0)
 
b. Luego se importan los módulos en la implementación que ejecuta los pasos:

![image](https://github.com/orlandoarnedouniandes/ghost-pruebas-e-2-e/assets/142272460/9150d070-dfeb-4e7d-b5e1-0135bae90ac5)

c.	Luego se utilizan los módulos en cada método en donde sea necesario. Asi:

i.	aPrioriData.firstname

ii.	pseudoRandomData.firstname

iii.	generateRandomData().firstname
