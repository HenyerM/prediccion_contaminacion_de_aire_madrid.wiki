# USO DE LOS NOTEBOOKS EN ESTE TRABAJO DE INVESTIGACIÓN

MITECO

Los datos con relación a los contaminantes utilizados para esta investigación fueron obtenidas a través de la página de ministerio para la transición ecológica y el reto demográfico de España.. Se utilizaron sólo mediciones tomadas por estaciones meteorológicas en Madrid, España entre 2022 y 2023:

https://www.miteco.gob.es/es/calidad-y-evaluacion-ambiental/temas/atmosfera-y-calidad-del-aire/evaluacion-y-datos-de-calidad-del-aire/datos/datos-oficiales-2022.html
https://www.miteco.gob.es/es/calidad-y-evaluacion-ambiental/temas/atmosfera-y-calidad-del-aire/evaluacion-y-datos-de-calidad-del-aire/datos/datos-oficiales-2023.html

Estos links permiten descargar carpetas con archivos csv con distintos contaminantes en distintos años. Para esta investigación sólo usamos las siguientes: PM₂.₅, PM₁₀, NO₂, SO₂, CO y O₃.

Para concatenar todos la data de los contaminantes por año, se uso el notebook "datos_contaminantes_2022_2023_miteco.ipynb", usando como datos de entrada los archivos descargados de los links mostrados anteriormente. Esto dio como resultado los archivos "contaminantes_2022" y "contaminantes_2023".

METEOSTAT

Los datos meteorológicos se obtuvieron usando API Calls a través de Meteostat: https://dev.meteostat.net/api/point/hourly.html endpoint. En donde se utilizaron los datos obtenidos por 5 estaciones de medición de contaminantes atmosféricos en el área de Madrid, España entre 2022 y 2023. El notebook para hacer estadas llamadas API "datos_meteorológicos_madrid_ 2022-2023.ipynb" y concatenar el Excel, tanto como el Excel resultante "datos_madrid_2022_2023_meteostat.csv" se encuentran en este repositorio.

Es muy importante resaltar que para el uso de esta API, se debe registrar en la página de METEOSTAT (https://dev.meteostat.net/api/) para así generar un key y token necesarios para realizar llamadas APi y poder obtener los datos. Así mismo se tuvo que pagar una subscripción debido a que había un número muy bajo disponible de llamadas API gratis al mes y se necesitaron realizar varias llamadas para llegar a tener el resultado final.

CONSOLIDACIÓN DE DATOS Y EXPERIMENTACIÓN

Para concatenar y unir todos los Excels, así como para limpiar los datos, se utilizaron los scripts "creacion_dataset_contaminantes_meteorologicos" y "creacion_dataset_contaminantes_meteorologicos_datos_tratados" con los cuales se obtuvieron los datasets finales para usar en nuestros modelos: "dataset_contaminantes_meteorologicos.csv" y "dataset_tratado_contaminantes_meteorologicos.csv"

Finalmente, por motivos de comparación, se aplicaron distintos modelos en los notebook llamados "Predicción_de_contaminación_de_aire_Madrid_2022_2023" y "Predicción_de_contaminación_de_aire_Madrid_2022_2023_datos_tratados".