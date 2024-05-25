## Resemble JS

| Pros  | Contras |
| ----- | ------- |
|Se pueden configurar parámetros aceptables en las diferencias encontradas, con el fin de reducir la identificación de falsas positivos en las pruebas de regresión visual. | De no configurarse adecuadamente tiene una gran sensibilidad a cambios de poca importancia, es decir muy minimos.|
|Las comparaciones entre los screenshots pueden darse entre imágenes de diferentes formatos y tamaños, esto debido a que permite generar imágenes de las diferencias identificadas para un mayor entendimiento de las diferencias encontradas.|La comparación para la regresión visual solo es posible realizarla entre dos capturas de pantalla, lo cual limita si se requiere realizar pruebas mas extensas. |
|Permite identificar de forma rápida y precisa si han presentado cambios en en front de la aplicación bajo pruebas.|Las imágenes arrojadas por la herramientas no son de muy buena calidad|
|La herramienta genera un informe detallado en HTML en el cual se identifican las diferencias entre las imagene.|Condiciones como la resolución de la pantalla y el navegador usado, podrían afectar la replicabilidad de las pruebas|
|Su integración con herramientas de automatización de pruebas tales como Kraken se pueden realizar de forma facil| Aunque las imágenes de comparación permite identificar diferencias con facilidad que al ojo humano no serian tan obvias, no se identifican cambios en sombras y bordes de los componente, ni la tipografía.




## Backstop JS
| Pros  | Contras |
| ----- | ------- |
|Genera reportes en HTML de las pruebas realizadas, el cual permite la identificación de la diferencias visuales|La comparación de imágenes es un proceso lento, lo cual puede tomar un tiempo considerable si se desea implementar en proyectos de gran tamaño|
|La herramienta es facil de configurar y usar lo cual permite tener una curva de aprendizaje corta|La comparación de las capturas de pantallas es más precisa en comparación con la herramienta ResembleJS| 
|Tiene la opción de enmascaramiento que permite a los usuarios prescindir de elementos o componentes específicos en las imágenes comparadas| Al igual que la herramientas ResembleJs las condiciones como la resolución de la pantalla y el navegador usado, podrían afectar la replicabilidad de las pruebas|
La herramienta backstop no sirve para comparar grupos de imágenes como lo solicita la rubrica. Es necesario montar un servidor local y publicar las imágenes para poder lograr las comparaciones||
