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
`

[codigo de ejemplo 3](https://github.com/LautaroMolinagthb/yolophyton/blob/main/preuba.py)
Con este codigo se puede usar la camara de nuestra laptop para relizar la deteccion de los objetos, usa las librerias de opencv y numpy<br>
pip install opencv-python<br>
pip install numpy<br>
