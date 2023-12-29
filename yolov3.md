# Introducción:
YOLO (Yo Only Look Once) es un enfoque de vanguardia en detección de objetos en tiempo real que se centra en la eficiencia y precisión. La tercera versión, YOLOv3, es una mejora significativa en comparación con las versiones anteriores, y ha sido ampliamente adoptada en aplicaciones de visión por computadora y en el campo de la inteligencia artificial.
![](https://appsilon.com/static/84832518cfc9ebbd0e3d2b6d7fa2efd9/predictions.png)
# Características Clave:
1. **Detección en Tiempo Real: YOLOv3 es conocido por su capacidad para detectar objetos en imágenes y videos en tiempo real. Esto lo hace ideal para aplicaciones en tiempo real, como sistemas de seguridad, vehículos autónomos y más.
2. **Detección de Múltiples Clases: Puede detectar una amplia variedad de objetos en una sola pasada, lo que lo convierte en una excelente opción para tareas de detección de múltiples clases.
3. **Mejora de la Precisión: YOLOv3 mejoró significativamente la precisión en comparación con versiones anteriores, lo que lo hace más confiable para aplicaciones críticas.
4. **Detección de Escala Múltiple: YOLOv3 utiliza tres escalas de detección diferentes en lugar de una única escala, lo que mejora la detección de objetos de diferentes tamaños.
5. **Backbone Network: YOLOv3 utiliza una red de convolución más grande como su "backbone" (Darknet-53) para extraer características de las imágenes de entrada.
6. **Uso de Anclajes: La técnica de anclajes se utiliza para mejorar la precisión de la detección al considerar diferentes tamaños y relaciones de aspecto de objetos.
7. **Postprocesamiento: La supresión de no máximos se utiliza para eliminar detecciones duplicadas y mantener solo las detecciones más confiables.
# Rendimiento y Uso:
YOLOv3 es ampliamente utilizado en aplicaciones de visión por computadora y ha demostrado un excelente rendimiento en tareas de detección de objetos. Algunos de los casos de uso comunes incluyen:
-Detección de Peatones y Vehículos en Vehículos Autónomos: YOLOv3 se utiliza para detectar peatones, vehículos y otros objetos en tiempo real, lo que es fundamental para la seguridad en vehículos autónomos.
-Vigilancia y Seguridad: En sistemas de vigilancia y seguridad, YOLOv3 se utiliza para detectar actividades sospechosas o personas no autorizadas en áreas vigiladas.
-Clasificación de Objetos en Imágenes y Videos: Se utiliza en aplicaciones que requieren la identificación y seguimiento de objetos específicos en medios visuales, como en la clasificación de productos en cadenas de producción.
- Reconocimiento de Objetos en Drones: Drones equipados con YOLOv3 pueden identificar objetos de interés en tiempo real, lo que es útil en aplicaciones de búsqueda y rescate, agricultura de precisión y más.
# Limitaciones:
- YOLOv3, si bien es muy eficiente y preciso, puede ser intensivo en recursos computacionales, lo que puede ser un desafío en entornos con recursos limitados.
- La precisión de la detección puede verse afectada en situaciones de baja iluminación o con objetos parcialmente ocultos.
# Pdf oficial
[https://pjreddie.com/media/files/papers/YOLOv3.pdf](https://pjreddie.com/media/files/papers/YOLOv3.pdf)
# IA que usa
 Este algoritmo para Object Detector usa características aprendidas por una CNN profunda (Deep convolutional neural network)
### Deep convolutional neural network
es una arquitectura de red para Deep Learning que aprende directamente a partir de datos. Son particularmente útiles para identificar patrones en imágenes con el fin de reconocer objetos, clases y categorías.
YOLO utiliza únicamente capas convolucionales. Esto lo convierte en una Fully Convolutional Network (FCN).
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fsubscription.packtpub.com%2Fbook%2Fdata%2F9781787128422%2F3%2Fch03lvl1sec24%2Fdeep-convolutional-neural-network-dcnn&psig=AOvVaw1Hi83xBQu4ZdqN-FwDdyJM&ust=1699742037280000&source=images&cd=vfe&opi=89978449&ved=0CBEQjRxqFwoTCJiB6dS-uoIDFQAAAAAdAAAAABAJ)
### Fully Convolutional Network 
una Fully Convolutional Network es un tipo de red neuronal convencional que no tienen capas totalmente conectadas  y son capaces de generar mapas de activacion de la misma resolucion que la entrada.
# Instalacion
Yolov3 usa tres archivos para su funcionamiento, los cuales son:  <br>
-yolo.cfg : Este archivo es el archivo de configuración del modelo YOLO. Contiene la arquitectura de la red neuronal.<br>
-yolo.weights : Este archivo es el que contiene el modelo pre-entrenado de yolo.<br>
-coco.names : Es un archivo el cual es una lista de todas las clases que puede detectar, estas son 80.
Todas estos archivos se pueden encontrar en la pagina oficial del creador.
# Errores que se me presentaron en mi aprendizaje.<br>
-Al momento de probar mi codigo captaba bien los objetos pero el unico problema es que hacia muchas cuadriculas para un solo objeto. Me puse a buscar soluciones y enconntre una en un repositorio que se llama "supresión de no máximos para eliminar detecciones redundantes" y lo agregue al codigo.
`indices = cv2.dnn.NMSBoxes(boxes, confidences, conf_threshold, nms_threshold)

    if len(indices) > 0:
        for i in indices.flatten():
            box = boxes[i]
            x, y, w, h = box
            label = f"{classes[class_ids[i]]}: {confidences[i]:.2f}"
            color = (0, 255, 0)
            cv2.rectangle(frame, (x, y), (x + w, y + h), color, 2)
            cv2.putText(frame, label, (x, y - 5), cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 2)`
# Comparacion con otras camaras o sistemas de vision en computadora
No hay una cámara o sistema de visión por computadora que sea "mejor" en todos los aspectos. La elección depende de las necesidades específicas del proyecto, las capacidades requeridas, la facilidad de integración, la complejidad del desarrollo y otros factores relevantes para la aplicación prevista. Se recomienda evaluar cada opción según los requisitos y objetivos particulares de tu proyecto antes de determinar cuál es la más adecuada en general.
YOLO es recomendado para varios desafíos y aplicaciones que requieren detección de objetos en tiempo real y análisis de imágenes, por ejemplo:<br>
* Detección de objetos en tiempo real<br>
* Vigilancia y seguridad<br>
* Robótica y automatización<br>
* Detección de objetos en deportes<br>
En mi caso elegi yolo ya que yo estoy preparadome para una competencia llamada Robosport y YOLO es eficiente al momento de detectar muchos objetos a la vez y es bastante rapida, lo unico malo es el consumo computacional de yolo.
A continuacion les paso links de repositorios donde tambien usan camaras y vision por computadora, los cuales les pueden servir segun las nesecidades de sus desafios.<br>
[Huskylens](https://github.com/IITADiegoCABJ/HuskyLens-Spike)<br>
[openCV](https://github.com/jose-creator/Documentation)<br>
[openMV](https://github.com/luccaalentino2/IITA_lucca)<br>
# Camaras con las que se puede usar YOLO:<br>
* Pixy CMUcam5<br>
* rasperry pi camera<br>
* OpenMV Cam<br>
* Cámaras USB compatibles<br>
Se puede usar cualquier camara con YOLO siempre y cuando tenga buena calidad para que sea posible la detecccion de los objetos.
# Consumo computacional
Para mejorar la velocidad de ejecución de YOLO con tu webcam, puedes intentar lo siguiente:
* Reducir la resolución del video capturado por la webcam.
* Ajustar los parámetros de configuración de YOLO para simplificar el procesamiento.
* Verificar la capacidad de tu hardware para ejecutar el modelo YOLO de manera eficiente.
* Optimizar el código para asegurar que esté escrito de la manera más eficiente posible.
# Conclusion
Para mi YOLO es bastante completo y rapido para el momento de detectar objetos, también es bastante facil de instalar y de aprender a comparacion de otras visiones por computadora. Es poderosa y efectiva para la detección de objetos en imágenes y videos, pero la selección y la implementación efectiva dependen de las necesidades y requisitos específicos del proyecto. Su capacidad para detectar múltiples objetos con precisión y rapidez lo convierte en una opción atractiva para aplicaciones que requieren análisis de imágenes en tiempo real y detección de objetos con alta precisión, sin embargo, su alto consumo computacional puede ser un desafío significativo en ciertos contextos. Esto puede limitar su aplicabilidad en entornos con recursos limitados, tales como dispositivos embebidos, sistemas de bajo rendimiento o aplicaciones que requieren un procesamiento en tiempo real con hardware menos potente.