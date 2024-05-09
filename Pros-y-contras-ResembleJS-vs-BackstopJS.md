## Resemble JS

| Pros  | Contras |
| ----- | ------- |
|Se pueden configurar parametros aceptables en las diferencias encontradas, con el fin de reducir la identificación de falsas positivos en las pruebas de regresión visual. | De no configurarse adecuadamente tiene una gran sensibilidad a cambios de poca importancia, es decir muy minimos.|
|Las comparaciones entre los screenchops pueden darse entre imagenes de diferentes formatos y tamaños, esto debido a que permite generar imagenes de las diferencias identificadas para un mayor entendimiento de las diferencias encontradas.|La comparación para la regresión visual solo es posible realizarla entre dos capturas de pantalla, lo cual limita si se requiere realizar pruebas mas extensas. |
|Permite identificar de forma rápida y precisa si han presentado cambios en en front de la apliacación bajo pruebas.|Las imagenes arrojadas por la herramientas no son de muy buena calidad|
|La herramienta genera un informe detallado en HTML en el cual se identifican las diferencias entre las imagene.|Condiciones como la resolución de la pantalla y el navegador usado, podrian afectar la replicabilidad de las pruebas|
|Su integración con herramientas de automatización de pruebas tales como Kraken se pueden realizar de forma facil|




## Backstop JS
| Pros  | Contras |
| ----- | ------- |
|Genera reportes en HTML de las pruebas realizadas, el cual permite la identificación de la diferencias visuales|La comparación de imagenes es un proceso lento, lo cual puede tomar un tiempo considerable si se desea implementar en proyectos de gran tamaño|
|La herramienta es facil de configurar y usar lo cual permite tener una curva de aprendizaje corta|La comparación de las capturas de pantallas es más precisa en comparación con la herramienta ResembleJS| 
|Tiene la opción de emmascaramiento que permite a los usuarios prescindir de elementos o componentes especificos en las imagenes comparadas| Al igual que la herramientas ResembleJs las condiciones como la resolución de la pantalla y el navegador usado, podrian afectar la replicabilidad de las pruebas|
