### Primer avance
`import cv2
import numpy
cap = cv2.VideoCapture(0)
classesFile = ""
classesNames = []
with open(classesFile, "rt")as f:
    classNames = f.read().rstrip("\n").split("\n")
while True:
    success, img = cap.read()
    cv2.imshow("image",img)
    cv2.waitKey(1)
`
con este codigo logre usar la camara de mi laptop y mostrarla en pantalla.