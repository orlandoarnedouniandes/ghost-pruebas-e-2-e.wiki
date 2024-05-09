## Resemble JS

| Pros  | Contras |
| ----- | ------- |
|Se pueden configurar parametros aceptables de diferencias, con el fin de reducir la identificación de falsas positivos en las pruebas de regresión visual. | De no configurarse adecuadamente tiene una gran sensibilidad a cambios de poca importancia, es decir muy minimos.  |
|Las comparaciones entre los screenchops pueden darse entre imagenes de diferentes formatos y tamaños, esto debido a que permite generar imagenes de las diferencias identificadas para un mayor entendimiento de las diferencias encontradas.|La comparación para la regresión visual solo es posible realizarla entre dos capturas de pantalla, lo cual limita si se requiere una regresión visual más amplia. |
|Permite identificar de forma rápida y precisa si han presentado cambios en en front de la apliacación bajo pruebas.| |



## Backstop JS
| Pros  | Contras |
| ----- | ------- |
| Es facil de aprender y usar, no requiere tanto tiempo para familiriarizarse con la herramienta ya que es facil de entender | No es compatible con todos los navegadores, especialmente aquellos que no son compatibles con la herramienta o que tienen problemas con su implementación.|
| La ejecución de pruebas se realiza de forma rapida y eficiente, lo cual lo hace util para aplicaciones que requieren una gran cantidad de pruebas. | Debido al uso de referencias estaticas tales como nombres de elementos o contenido, si estas cambian puede afectar la pruebas debido a que dejan de funcionar |
|Permite hacer web scrapping por diferentes tipos de navegación, incluyendo navegación porlinks, botones, y eventos, facilitando su uso. | El patron PageObject no es algo nativo de la herramienta, y se tiende a acoplar la interface con los escenarios de prueba. |
| Se pue usar diferentes tipos de interacciones, incluyendo con formularios, botones, y eventos.| De forma nativa no tiene implementado el patrón de Given-When-Then (Dado-Cuando-Entonces) |
| En comparación con Kraken su instalación es sencilla y no tiene tantas dependencias externas, lo cual facilita su uso para usuario expertos e inexpertos.  | En comparación con Kraken la trazabilidad y documentación de las pruebas es pobre, ya que el reporte no proporciona información relevante para el análisis |
| Al ser una herramienta de trayectoria y gran comunidad tiene una amplia documentación disponible|