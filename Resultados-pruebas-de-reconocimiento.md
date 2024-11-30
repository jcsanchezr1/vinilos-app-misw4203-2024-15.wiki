Para realizar la ejecución de las pruebas de reconocimiento se utilizó la herramienta _Test Lab_ de _Firebase_. Una vez finalizado el desarrollo con todos los temas de accesibilidad, micro optimizaciones y buenas prácticas de desempeño, se generó el archivo apk que posteriormente se cargó en la herramienta _Test Lab_ para que realizara las repesectivas pruebas. A continuación se presentan los resultados obtenidos

## Estadísticas de rastreo

* **Duración:** 5 minutos y 6 segundos
* **Acciones:** 221
* **Actividades:** 6
* **Pantallas:** 37

## Gráfico de rastro

En primer lugar, este fue el gráfico de rastreo generado tras las pruebas, donde se muestra toda la navegación que se llevó a cabo durante las pruebas y como fue el flujo de las mismas.

![image](https://github.com/user-attachments/assets/259986b0-0a3f-4a8b-bf27-9b8584b1344b)

## Video de la prueba

* [Pruebas de reconocimiento en Test Lab](https://drive.google.com/file/d/16DwceEbikb9SJBuO5J1FKj7BAyLe33Wn/view?usp=sharing)

## Rendimiento del aplicativo

_Test Lab_, también da un reporte de desempeño del aplicativo mientras se realizan las pruebas. A destacar podemos observar la gráfica de uso de CPU del aplicativo en la que se puede destacar que el pico más alto de consumo de CPU se vio cuando se navegó al listado de artistas, específicamente en _ArtistFragment_.

![image](https://github.com/user-attachments/assets/34164e59-6f0d-4f3e-8060-d283015ebd3e)

Además, se pudo observar el gráfico correspondiente al consumo de memoria en el que se pudo observar un comportamiento más estable. A resaltar, se puede ver que el pico más alto en el consumo de memoria ocurrió cuando se navegó hacia el detalle del álbum, es decir, cuando se creó el _AlbumDetailActivity_.

![image](https://github.com/user-attachments/assets/431e04c4-8c29-4609-adf8-70c49ed25553)

## Accesibilidad

Por último, se presentó un informe de accesibilidad donde se encontraron algunos asuntos adicionales que no habían sido vistos durante la realización del _test_ de accesibilidad manual del cual se muestran los resultados en esta _wiki_ en la sección de [Accesibilidad](https://github.com/jcsanchezr1/vinilos-app-misw4203-2024-15/wiki/Sprint-3#accesibilidad-de-la-aplicaci%C3%B3n). El informe se divide en categorías según la criticidad de los problemas, encontrando así 3 problemas en la categoría de Advertencias a los cuales se les debería dar mayor prioridad. Estos problemas encontrados, se reportaron como bugs para una próxima etapa del proyecto.

A continuación se muestra un resumen del informe de accesibilidad obtenido en _Test Lab_

![image](https://github.com/user-attachments/assets/0213f178-41fd-4d9c-921e-40cbb02122a1)

Los tres errores más críticos obtenidos en la categoría Advertencias, corresponden al componente date picker nativo de Android. Para este componente se plantea en el informe que existen áreas táctiles muy por debajo de los 48dp recomendados, y que por otra parte, no cuenta con una etiqueta que pueda ser interpretada por los lectores de pantalla.

![image](https://github.com/user-attachments/assets/dac4b5ed-b1ea-4dd6-af9d-91824886c8b3) 
![image](https://github.com/user-attachments/assets/0f888eb8-ae43-40c6-b175-851420576442) 
![image](https://github.com/user-attachments/assets/fcf7acf5-f519-4519-ba02-1dc7754909a3)

## Conclusiones

Finalmente, se puede concluir que luego de las pruebas de reconocimiento realizadas no se encontró ni se reportó ningún error de funcionamiento en el aplicativo. Por otra parte, los problemas obtenidos en accesibilidad con el _date picker_ de Android, se reportó como bug.




