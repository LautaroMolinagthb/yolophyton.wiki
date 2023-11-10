### Primer avance

`import cv2` <br>
`import numpy` <br>
 `cap = cv2.VideoCapture(0)` 
 `classesFile = ""`
 `classesNames = []`
 `with open(classesFile, "rt")as f:`
     `classNames = f.read().rstrip("\n").split("\n")`
 `while True:`
     `success, img = cap.read()`
     `cv2.imshow("image",img)`
     `cv2.waitKey(1)`
con este código logre usar la cámara de mi laptop y mostrarla en pantalla.
### Segundo avance
import cv2
import easyocr
cap = cv2.VideoCapture(0)
reader = easyocr.Reader([en], gpu=False)
while True:
    success, img = cap.read()
    results = reader.readtext(img)
    for (bbox, text, prob) in results:
        (top_left, top_right, bottom_right, bottom_left) = bbox
        top_left = tuple(map(int, top_left))
        bottom_right = tuple(map(int, bottom_right))
        cv2.rectangle(img, top_left, bottom_right, (0, 255, 0), 2)
        cv2.putText(img, text, top_left, cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)
    cv2.imshow("image", img)
    if cv2.waitKey(1) & 0xFF == 27:
        break
cap.release()
cv2.destroyAllWindows()

Con este codigo logre reconocer un objeto(persona) con la camara de una computadora, en la mia no me dejaba ya que no tenia los requisitos necesarios 