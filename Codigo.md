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
`import cv2`<br>
`import numpy as np`<br>
`# Configuración del modelo YOLOv3`<br>
`config = "model/yolov3.cfg"`<br>
`weights = "model/yolov3.weights"`<br>
`LABELS = open("model/coco.names").read().split("\n")  # Cargar etiquetas de clases`<br>
`colors = np.random.randint(0, 255, size=(len(LABELS), 3), dtype="uint8")  # Colores para las clases`<br>

`# Cargar el modelo YOLOv3`<br>
`net = cv2.dnn.readNetFromDarknet(config, weights)`<br>

`# Leer la imagen y obtener dimensiones`<br>
`image = cv2.imread("Images/imagen_0005.jpg")`<br>
`height, width, _ = image.shape`<br>

`# Preprocesamiento de la imagen para el modelo`<br>
`blob = cv2.dnn.blobFromImage(image, 1 / 255.0, (416, 416), swapRB=True, crop=False)`<br>

`# Detección de objetos`<br>
`ln = net.getLayerNames()  # Obtener nombres de capas del modelo`<br>
`ln = [ln[i - 1] for i in net.getUnconnectedOutLayers()]  # Obtener capas de salida`<br>
`net.setInput(blob)  # Establecer la imagen como entrada al modelo`<br>
`outputs = net.forward(ln)  # Obtener salidas del modelo`<br>

`# Listas para almacenar detecciones`<br>
`boxes = []`<br>
`confidences = []`<br>
`classIDs = []`<br>

`# Procesar las salidas del modelo para obtener detecciones`<br>
`for output in outputs:`<br>
    `for detection in output:`<br>
        `scores = detection[5:]  # Obtener puntajes de confianza para las clases`<br>
        `classID = np.argmax(scores)  # Obtener la clase con mayor puntaje`<br>
        `confidence = scores[classID]  # Obtener confianza de la clase`<br>

        `if confidence > 0.5:  # Filtrar detecciones con confianza alta`<br>
            `box = detection[:4] * np.array([width, height, width, height])  # Obtener caja delimitadora`<br>
            `(x_center, y_center, w, h) = box.astype("int")`<br>
            `x = int(x_center - (w / 2))  # Calcular coordenadas x e y de la esquina superior izquierda`<br>
            `y = int(y_center - (h / 2))`<br>

            `# Almacenar cajas, confianzas y clases`<br>
            `boxes.append([x, y, w, h])`<br>
            `confidences.append(float(confidence))`<br>
            `classIDs.append(classID)`<br>

`# Aplicar Non-Maximum Suppression para eliminar detecciones superpuestas`<br>
`idx = cv2.dnn.NMSBoxes(boxes, confidences, 0.5, 0.5)`<br>

`# Dibujar las detecciones sobre la imagen`<br>
`if len(idx) > 0:`<br>
    `for i in idx:`<br>
        `(x, y, w, h) = (boxes[i][0], boxes[i][1], boxes[i][2], boxes[i][3])`<br>
        `color = colors[classIDs[i]].tolist()  # Color correspondiente a la clase`<br>
        `text = "{}: {:.3f}".format(LABELS[classIDs[i]], confidences[i])  # Texto con clase y confianza`<br>

        `# Dibujar caja delimitadora y texto sobre la imagen`<br>
        `cv2.rectangle(image, (x, y), (x + w, y + h), color, 2)`<br>
        `cv2.putText(image, text, (x, y - 5), cv2.FONT_HERSHEY_SIMPLEX,`<br>
                    `0.5, color, 2)`

`# Mostrar la imagen con las detecciones`<br>
`cv2.imshow("Image", image)`<br>
`cv2.waitKey(0)`<br>
`cv2.destroyAllWindows()`<br>
