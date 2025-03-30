

notebook donde se documentó todo el proceso: 
[Notebook](https://github.com/Mateo-Lopez83/ISIS3301-PROY1-G32/blob/main/Etapa2.ipynb)

# SECCION 1 Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API

##  Construccion del Pipeline
[API Repo(este repositorio)](https://github.com/Mateo-Lopez83/ISIS3301-PROY1-G32.git)

En esta etapa se automatizó completamente el proceso de preparación de datos, construcción del modelo, evaluación y despliegue mediante una API REST. Para la automatización se empleó un Pipeline con componentes para preprocesamiento de texto (limpieza, tokenización, stopwords y stemming), vectorización TF-IDF, y clasificación con un RandomForestClassifier.

## Acceso al Modelo Mediante API

Dentro de la carpeta `api` se generó el archivo `main.py`, el cual es el punto de acceso principal a la interfaz del backend de la aplicación. En estase tienen los endpoints principales:
- `/predict` de tipo POST, el cual recibe un cuerpo en formato JSON que contiene un titulo y una descripcion de una noticia. Este endpoint puede clasificar una noticia individual como verdadera o falsa y dar un porcentaje de seguridad de la predicción.
- `/predict_csv`  recibe un archivo .csv con las columnas Titulo y Descripcion, y retorna una lista de predicciones con sus respectivas probabilidades. Esto para poder predecir varias instancias.
- `/analytics` de tipo GET, la cual provee las métricas del modelo actual, incluyendo los puntajes de precisión, recall, f1-score.
- `/retrain` de tipo POST, el cual recibe un archivo de formato csv, el cual incluye las columnas `ID`,``Label``,``Titulo``,``Descripcion``,``Fecha``. Es importante que tenga la columna de Label, ya que los datos ya tienen que haber sido clasificados previamente para que el modelo pueda usar esos datos para entrenarse con los datos que previamente tenía, sumado a los nuevos. 

Por otro lado, en el frontend, se desarrollaron componentes de react que se encargaran de realizar solicitudes a estos endpoint y renderizar correctamente la información para poder ofrecerle al usuario la mejor experiencia posible de interacción con el modelo creado. Gracias a este front se pueden realizar facilmente tareas como verificar la veracidad de una unica noticia, de varias noticias almacenadas en un csv, reentrenar el modelo con nuevos datos y poder visuaizar de forma amigable con el usuario las metricas de precisión, recall, accuracy, f1-score, etc. del modelo.

## Definicion de distintos reentrenamientos

En el contexto del aprendizaje automático, existen distintas estrategias de reentrenamiento que permiten actualizar un modelo con nueva información. 

- Una de ellas es el reentrenamiento total, que consiste en volver a entrenar el modelo desde cero utilizando el conjunto completo de datos, tanto los originales como los nuevos. Este enfoque garantiza que el modelo mantenga una visión global y balanceada de la información, aunque su principal desventaja es el alto costo computacional y la necesidad de almacenar todos los datos históricos. 

Ventaja: Garantiza una visión integral de los datos, evita sesgos y captura de forma balanceada los patrones de toda la muestra.

Desventaja: Alto costo computacional y necesidad de almacenar grandes volúmenes de datos históricos.

- Otro enfoque es el reentrenamiento incremental, en el cual el modelo se ajusta progresivamente a medida que se incorporan nuevos datos, sin necesidad de reiniciar todo el entrenamiento. Esta estrategia es computacionalmente eficiente y adecuada para flujos de datos continuos, pero puede generar sesgos si los datos recientes dominan la actualización.

Ventaja: Eficiente computacionalmente y permite adaptación continua en entornos con flujo constante de datos.

Desventaja: Riesgo de sobreajuste si los datos recientes dominan el aprendizaje, introduciendo sesgos temporales.


- Finalmente, el reentrenamiento basado en desempeño se activa únicamente cuando se detecta una degradación significativa en la precisión del modelo. Esta estrategia es eficiente en términos de recursos, ya que evita actualizaciones innecesarias, pero su implementación requiere sistemas de monitoreo constantes para identificar cuándo el modelo necesita ser actualizado.

Ventaja: Optimiza recursos evitando actualizaciones innecesarias. Solo se reentrena cuando realmente es necesario.

Desventaja: Requiere una infraestructura de monitoreo robusta y puede ser reactivo (actúa después de que el modelo ya ha fallado).

Fuente utilizada: Nubank. (2022). Reentrenamiento automático para modelos de aprendizaje automático: consejos y lecciones aprendidas. Recuperado de https://building.nubank.com.br/es/reentrenamiento-automatico-para-modelos-de-aprendizaje-automatico-consejos-y-lecciones-aprendidas/

En el caso del algoritmo Random Forest, el reentrenamiento debe realizarse de forma total, es decir, construyendo nuevamente todos los árboles del bosque a partir del conjunto completo de datos (anteriores y nuevos). Esto se debe a que Random Forest es un modelo basado en el conjunto de árboles de decisión entrenados de manera independiente y en paralelo, donde cada árbol aprende a partir de una muestra aleatoria del conjunto de datos. Una vez entrenados, estos árboles no pueden ser modificados de forma incremental ni adaptarse a nuevos datos de manera individual. Por lo tanto, para que el modelo aproveche adecuadamente los nuevos ejemplos y mantenga su coherencia general, es necesario reiniciar el entrenamiento desde cero con todos los datos disponibles. Esta estrategia garantiza que los nuevos patrones se integren de forma equilibrada en toda la estructura del modelo, mejorando su capacidad de generalización sin introducir sesgos hacia los datos más recientes.

# SECCION 2 Desarrollo de la Aplicación y Justificación

[Frontend Repo](https://github.com/ignchap27/ISIS3301-PROY1-G32-FRONT.git)

## 2.1 Descripción del Usuario y Rol Organizacional

La aplicación desarrollada tiene como público objetivo principal tanto a individuos preocupados por evitar sesgos y desinformación en las noticias que consumen diariamente, como también a empresas del sector de medios de comunicación. En particular, esta herramienta es especialmente útil para periodistas, redactores, editores, investigadores de información y analistas de contenido en medios digitales o tradicionales. Estos roles deben asegurarse constantemente de que la información que utilizan y difunden sea auténtica y confiable, pues la credibilidad es un valor crítico en el proceso de generación y distribución de contenidos periodísticos.

## Conexión con el Proceso de Negocio

La aplicación se conecta directamente con los procesos fundamentales de generación, validación y difusión de contenidos informativos. Mediante funcionalidades específicas como:

- Clasificación automatizada de noticias individuales o en lotes como verdaderas o falsas.
- Capacidad de integrar nuevos datos clasificados para reentrenar y mejorar continuamente el modelo predictivo.

Esta herramienta apoya de manera directa los procesos editoriales y de producción de contenidos periodísticos, garantizando que las fuentes primarias empleadas en reportajes y publicaciones sean verificadas y confiables.

## Importancia de la Aplicación para el Rol del Usuario

La existencia de esta aplicación tiene una relevancia significativa para los roles mencionados, ya que les permite mantener altos estándares de calidad y precisión en su trabajo diario. Al ofrecer mecanismos confiables para verificar la autenticidad de la información base utilizada en investigaciones periodísticas o en la generación de contenidos digitales, se reduce considerablemente el riesgo de difundir noticias falsas o imprecisas. Además, gracias al endpoint /retrain, se garantiza que la aplicación permanezca actualizada constantemente, adaptándose al entorno cambiante y mejorando su eficacia predictiva de forma continua. Por último, al automatizar tareas rutinarias de verificación, los usuarios pueden dedicar mayor tiempo a labores más estratégicas, como el análisis profundo, la redacción informada y la supervisión crítica del contenido producido.

## 2.2 


### Entendimiento del Despliegue de la Aplicación

**¿Qué recursos informáticos requiere para entrenar, ejecutar, persistir el modelo analítico y desplegar la aplicación?**

- **Entrenamiento:** Para el entrenamiento del modelo se requiere un procesador con capacidad para modelos tradicionales de machine learning. En caso que se escale el modelo a un modelo con grandes volumenes de datos, se tendria que considerar la posibilidad de tener un procesador moderno con grandes capacidades y posiblemente una o más GPUs. Junto a esto, es escencial tener una memoria con suficiente RAM (8GB o 16GB como lo predeteminado) para poder manejar el preprocesamiento de datos, el entrenamiento y la evaluación del modelo. Finalmente, se recomienda el uso de discos de estado solido (SSD), para agilizar la lectura y escritura de grandes volumenes de datos, tanto durante el entrenamiento como para guardar el modelo entrenado

- **Ejecución y Persistencia:** El backend se ejecuta utilizando FastApi y Python, por lo que es importante tener un ambiente bien configurado con todas las librerias necesarias instaladas. En el archivo ``README.MD`` se tienen instrucciones bastante precisas para crear un ambiente virtual y poder instalar rapidamente todas las librerias necesarias encontradas en el archivo ``requirements.txt``. Con estas librerias instaladas, ya se podrá ejecutar el modelo correctamente y persistirlo.

- **Despliegue:** Para este proyecto se recomienda el enfoque de desliegue en nube, en caso que se desee exponer el servicio a todo el mundo. Esto se sugiere principalmente por la optimización de recursos y capacidad de adaptarse a diferentes escenarios, permitiendo una mejor escalabilidad y flexibilidad para la aplicación. Gracias a estos servicios, se asegura una alta disponibilidad, facilidad para escalar la aplicación horizontal o verticalmente, posibilidad de tener un balanceo de cargas para optimizar el funcionamiento de la aplicación y poder tener un mantenimiento y gestion de los recursos simplificada.

**¿Cómo se integrará la aplicación construida a la organización, estará conectada con algún proceso del negocio o cómo se pondrá a disposición del usuario final?**

Esta aplicación podrá integrarse a flujos de trabajo previemnte establecidos en la organización como sistemas de gestion de infomracion o plataformas de monitoreo que permitan la verificacion de noticias y la obtencion de análisis para poder integrarlo con procesos de toma de decisiones al interior de la organización.

**¿Qué riesgos tiene para el usuario final usar la aplicación construida?**

- **Precisión e Interpretación del Modelo:** A pesar de que el modelo presentado tiene muy buenas metricas, logrando un accuracy aproximadamente del 90%, existe la posibilidad de que el modelo incurra en errores de predicción, lo que podria llevar a clasificar incorrectamente noticias como verdaderas o falsas.

- **Actuaización y Degradación del Modelo(Data Drift):** Con el paso del tiempo, si el modelo no es reentrenado con datos actualizados, su desempeño puede verse afectado debido a cambios en la naturaleza de datos actuales. Esto, conocido como "Data Drift", puede llegar a afectar gravemente las metricas del modelo.

- **Impacto en Procesos de Negocio:** Una mala interpretación de los resultados por parte del usuario, o una sobredependencia de los resultados del modelo podría llegar a afectar procesos de toma de decisiones al interior de la organización. Debe ser fundamental el análisis critico del usuario para poder entender la naturaleza de los resultados y posiblemente complementarlos con otros análisis o verificaciones.


# SECCION 3. Resultados

link del video que explica el funcionamiento, modo de uso, impacto en colombia: https://youtu.be/C7Bm5NPUvjo

# SECCION 4. Trabajo en Equipo

### Roles y Tareas Realizadas

| Integrante             | Rol                                                       | Tareas Realizadas                                                                                                                                                                                                                                                                              | Horas Dedicadas |
| ---------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Mateo Lopez            | Líder del proyecto / Ingeniero de datos                   | Gestión del proyecto (definición de reuniones, pre-entregables y asignación equitativa de tareas). Gestión de la entrega final. Responsable del proceso de automatización del pipeline de datos, incluyendo la recopilación, limpieza, preprocesamiento y calidad de los datos para el modelo. | 25              |
| Ignacio Chaparro       | Ingeniero de software (diseño de aplicación y resultados) | Diseño general de la aplicación, elaboración del wireframe, definición de la interfaz gráfica, coordinación del video demostrativo de los resultados obtenidos, análisis de métricas de rendimiento del modelo, documentación técnica.                                                         | 25              |
| Maria Alejandra Pinzon | Ingeniera de software (desarrollo aplicación final)       | Desarrollo completo de la aplicación final, implementación del backend y frontend, creación del endpoint `/retrain`, integración del modelo entrenado con la aplicación, pruebas unitarias y validaciones funcionales, despliegue del aplicativo en entorno productivo.                        | 30              |

### Algoritmo Utilizado

| Algoritmo Utilizado          | Descripción breve                                                                                                                                                                                 |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Random Forest                | Algoritmo de clasificación basado en árboles de decisión que utiliza un conjunto de múltiples árboles para determinar la clase más probable. Se optimizó mediante ajuste de hiperparámetros y evaluación con métricas de precisión, recall y F1-Score. |

## Retos y Soluciones

| Reto Encontrado                                            | Solución Planteada                                                                                                                                                    |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Calidad y cantidad de los datos de entrenamiento limitadas | Aplicación de técnicas de aumento de datos y recopilación adicional de fuentes confiables para enriquecer el dataset inicial.                                         |
| Baja precisión inicial del modelo                          | Ajuste en hiperparámetros del modelo, incorporación de técnicas avanzadas de preprocesamiento de texto y entrenamiento con dataset ampliado.                           |
| Integración efectiva del modelo con la aplicación final    | Creación de API robusta mediante FastAPI para garantizar la integración fluida y efectiva, y pruebas exhaustivas para asegurar el rendimiento esperado en producción. |

### Distribución de puntos

| Integrante             | Puntaje Asignado |
| ---------------------- | ---------------- |
| Mateo Lopez            | 34               |
| Ignacio Chaparro       | 33               |
| Maria Alejandra Pinzon | 33               |

### Puntos a Mejorar para la Próxima Entrega

- Fortalecer la planificación inicial para evitar ajustes imprevistos en la asignación de tiempos.
- Incrementar la comunicación entre el ingeniero de datos y los ingenieros de software para garantizar una integración más fluida del modelo con la aplicación.
- Implementar reuniones periódicas de revisión más detalladas para identificar oportunamente posibles mejoras en el desarrollo del proyecto.

