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
con este código logre usar la cámara de mi laptop y mostrarla en pantalla.<br>
[codigo de ejemplo 3](https://github.com/LautaroMolinagthb/yolophyton/blob/main/preuba.py)<br>
Con este codigo se puede usar la camara de nuestra laptop para relizar la deteccion de los objetos, usa las librerias de opencv y numpy<br>
pip install opencv-python<br>
pip install numpy<br>
[codigo de ejemplo 4](https://github.com/LautaroMolinagthb/yolophyton/blob/main/yolov3.py)<br>
Con este codigo se puede usar una imagen y reconocer los objetos que se encuentran en la misma, recuerda tener los pesos de yolo y la imagen en una misma carpeta y que la direccion al archivo sea correcta. En mi codigo cree una carpeta que tiene dos subcarpetas llamadas model e images, dentro de ellas puse los pesos (model) y la imagen(images)