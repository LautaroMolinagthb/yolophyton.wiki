### Primer avance

`import cv2` <br>
`import numpy` <br>
 `cap = cv2.VideoCapture(0)`<br>
 `classesFile = ""`<br>
 `classesNames = []`<br>
 `with open(classesFile, "rt")as f:`<br>
     `classNames = f.read().rstrip("\n").split("\n")`<br>
 `while True:`<br>
     `success, img = cap.read()`<br>
     `cv2.imshow("image",img)`<br>
     `cv2.waitKey(1)`<br>
con este código logre usar la cámara de mi laptop y mostrarla en pantalla.
### Segundo avance
`import cv2`<br>
`import easyocr`<br>
`cap = cv2.VideoCapture(0)`<br>
`reader = easyocr.Reader([en], gpu=False)`<br>
`while True:`<br>
`    success, img = cap.read()`<br>
`    results = reader.readtext(img)`<br>
`    for (bbox, text, prob) in results:`<br>
`        (top_left, top_right, bottom_right, bottom_left) = bbox`<br>
`        top_left = tuple(map(int, top_left))`<br>
`        bottom_right = tuple(map(int, bottom_right))`<br>
`        cv2.rectangle(img, top_left, bottom_right, (0, 255, 0), 2)`<br>
`        cv2.putText(img, text, top_left, cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)`<br>
`    cv2.imshow("image", img)`<br>
`    if cv2.waitKey`(1) & 0xFF == 27:<br>
`        break`<br>
`cap.release()`<br>
`cv2.destroyAllWindows()`<br>

Con este codigo logre reconocer un objeto(persona) con la camara de una computadora, en la mia no me dejaba ya que no tenia los requisitos necesarios 
`import cv2
import numpy as np
# Configuración del modelo YOLOv3
config = "model/yolov3.cfg"
weights = "model/yolov3.weights"
LABELS = open("model/coco.names").read().split("\n")  # Cargar etiquetas de clases
colors = np.random.randint(0, 255, size=(len(LABELS), 3), dtype="uint8")  # Colores para las clases

# Cargar el modelo YOLOv3
net = cv2.dnn.readNetFromDarknet(config, weights)

# Leer la imagen y obtener dimensiones
image = cv2.imread("Images/imagen_0005.jpg")
height, width, _ = image.shape

# Preprocesamiento de la imagen para el modelo
blob = cv2.dnn.blobFromImage(image, 1 / 255.0, (416, 416), swapRB=True, crop=False)

# Detección de objetos
ln = net.getLayerNames()  # Obtener nombres de capas del modelo
ln = [ln[i - 1] for i in net.getUnconnectedOutLayers()]  # Obtener capas de salida
net.setInput(blob)  # Establecer la imagen como entrada al modelo
outputs = net.forward(ln)  # Obtener salidas del modelo

# Listas para almacenar detecciones
boxes = []
confidences = []
classIDs = []

# Procesar las salidas del modelo para obtener detecciones
for output in outputs:
    for detection in output:
        scores = detection[5:]  # Obtener puntajes de confianza para las clases
        classID = np.argmax(scores)  # Obtener la clase con mayor puntaje
        confidence = scores[classID]  # Obtener confianza de la clase

        if confidence > 0.5:  # Filtrar detecciones con confianza alta
            box = detection[:4] * np.array([width, height, width, height])  # Obtener caja delimitadora
            (x_center, y_center, w, h) = box.astype("int")
            x = int(x_center - (w / 2))  # Calcular coordenadas x e y de la esquina superior izquierda
            y = int(y_center - (h / 2))

            # Almacenar cajas, confianzas y clases
            boxes.append([x, y, w, h])
            confidences.append(float(confidence))
            classIDs.append(classID)

# Aplicar Non-Maximum Suppression para eliminar detecciones superpuestas
idx = cv2.dnn.NMSBoxes(boxes, confidences, 0.5, 0.5)

# Dibujar las detecciones sobre la imagen
if len(idx) > 0:
    for i in idx:
        (x, y, w, h) = (boxes[i][0], boxes[i][1], boxes[i][2], boxes[i][3])
        color = colors[classIDs[i]].tolist()  # Color correspondiente a la clase
        text = "{}: {:.3f}".format(LABELS[classIDs[i]], confidences[i])  # Texto con clase y confianza

        # Dibujar caja delimitadora y texto sobre la imagen
        cv2.rectangle(image, (x, y), (x + w, y + h), color, 2)
        cv2.putText(image, text, (x, y - 5), cv2.FONT_HERSHEY_SIMPLEX,
                    0.5, color, 2)

# Mostrar la imagen con las detecciones
cv2.imshow("Image", image)
cv2.waitKey(0)
cv2.destroyAllWindows()`
