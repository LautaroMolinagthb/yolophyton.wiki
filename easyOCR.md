# PARÁMETROS

`lang_list (lista): lista de códigos de idioma que desea reconocer, por ejemplo ['ch_sim','en']. La lista de códigos de idiomas admitidos está aquí.`<br>
`gpu (bool, cadena, predeterminado = True) - habilitar GPU`<br>
`model_storage_directory (cadena, predeterminado = Ninguno): ruta al directorio de datos del modelo. Si no se especifica, los modelos se leerán desde un directorio definido por la variable de entorno EASYOCR_MODULE_PATH (preferido), MODULE_PATH (si está definido) o ~/.EasyOCR/.`<br>
`download_enabled (bool, predeterminado = True): habilita la descarga si EasyOCR no puede localizar los archivos del modelo`<br>
`user_network_directory (bool, predeterminado = Ninguno): ruta a la red de reconocimiento definida por el usuario. Si no se especifica, los modelos se leerán desde MODULE_PATH + '/user_network' (~/.EasyOCR/user_network).`<br>
`recog_network (string, default = 'standard'): en lugar del modo estándar, puede elegir su propia red de reconocimiento. --- Se escribirá un tutorial sobre esto.`<br>
`detector (bool, predeterminado = True): carga el modelo de detección en la memoria`<br>
`reconocedor (bool, predeterminado = Verdadero): carga el modelo de reconocimiento en la memoria`<br>
# ATRIBUTO

`lang_char : muestra todos los caracteres disponibles en el modelo actual > MÉTODO DE LECTURA DE TEXTO Método principal para el objeto Reader. Hay 4 grupos de parámetros: General, Contraste, Detección de texto y Fusión de cuadros delimitadores.`
# PARÁMETROS 1: GENERALES

`imagen (cadena, matriz numpy, byte) - Imagen de entrada`<br>
`decodificador (cadena, predeterminado = 'codicioso'): las opciones son 'codicioso', 'beamsearch' y 'wordbeamsearch'.`<br>
`beamWidth (int, predeterminado = 5): cuántos haces conservar cuando decodificador = 'beamsearch' o 'wordbeamsearch'`<br>
`tamaño_lote (int, predeterminado = 1): tamaño_lote>1 hará que EasyOCR sea más rápido pero usará más memoria`<br>
`trabajadores (int, predeterminado = 0): número de hilo utilizado en el cargador de datos`<br>
`Lista de permitidos (cadena): fuerce a EasyOCR a reconocer solo un subconjunto de caracteres. Útil para problemas específicos (por ejemplo, matrícula, etc.)`<br>
`lista de bloqueo (cadena): subconjunto de bloques de caracteres. Este argumento se ignorará si se proporciona la lista de permitidos.`<br>
`detalle (int, predeterminado = 1): establezca esto en 0 para una salida simple`<br>
`párrafo (bool, predeterminado = Falso): combina el resultado en un párrafo`<br>
`min_size (int, predeterminado = 10): filtra el cuadro de texto más pequeño que el valor mínimo en píxeles`<br>
`rotación_info (lista, predeterminada = Ninguno): permite que EasyOCR escriba cada cuadro de texto y devuelva el que tenga la mejor puntuación de confianza. Los valores elegibles son 90, 180 y 270. Por ejemplo, pruebe [90, 180, 270] para todas las orientaciones de texto posibles.`<br>
# PARÁMETROS 2: CONTRASTE

`contrast_ths (flotante, predeterminado = 0,1): el cuadro de texto con un contraste inferior a este valor se pasará al modelo 2 veces. El primero es con la imagen original y el segundo con el contraste ajustado.`
