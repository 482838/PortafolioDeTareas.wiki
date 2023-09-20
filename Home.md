## Clase 1:

Presentación de la materia
Rubrica
Dinámica de clase


## Clase 2:

Hardware y software (El hardware es la parte física de un sistema informático. El software es el conjunto de programas y datos informáticos.)

Partes de una computadora (Periféricos: Pantalla, teclado, mouse.  Hardware: Placa base, microprocesador (CPU), memoria RAM, unidades de almacenamiento(ssd, hdd), tarjetas y ranuras de expansión(tarjeta gráfica, tarjeta de sonido), fuente de poder.  Software:  sistema operativo, programas. 
Dispositivos de entrada: Teclado, mouse.  Dispositivo de salida: Pantalla)

¿Qué es una workstation?: Una workstation es una computadora de alto rendimiento diseñada para profesionales que requieren un alto rendimiento para cargas de trabajo exigentes. Estas computadoras suelen tener características avanzadas que las hacen más adecuadas para tareas intensivas.

¿Qué es un servidor?: Un servidor es una computadora o conjunto de computadoras diseñadas para atender las solicitudes de otros dispositivos y devolverles una respuesta en consecuencia.

Muestra de la raspberry pi, sniffercat, huntercat

Definición de lo que es una computadora: Es una maquina que es programable para ejecutar una serie de comandos para procesar los datos.

## Clase 3:

Sistema numérico binario: Pueden ser números o palabras codificadas para que la computadora las interprete.

Sistema numérico decimal: Son números que van desde el 0 al 9.

Conversión binario decimal: El método más fácil para mi es el de notación posicional que consiste en colocar el número binario y poner las potencias de 2 de derecha a izquierda empezando por 2 a la 0 que da 1 y asi sucesivamente y al final sumas todo.

Conversión decimal a binario: El método es similar al anterior, solo que empiezas a escribir de izquierda a derecha y siempre empieza por un número más  pequeño que el que tenemos. Un dato para saber si el número es par o impar es que termine en 1 o 0 siendo 1 impar y 0 par.

¿Qué es una palabra en el CPU?: Es una cadena finita de bits y el número de bits se define por el tamaño de la palabra.


## Clase 4:

Introducción rápida a Python.

Asignación

Control de flujo

Manejo de datos

Funciones

Lenguajes de programación compilados e interpretados


## Clase 5:

Repaso de conversión de decimal a binario, con método de cociente y residuo.

Hardcode: Cuando encuentras una variable con un numero fijo, se dice que es harcodeado.

Scrypt: En lenguaje de programación (interpretado), conjunto de instrucciones que se van a pasar a la computadora.

Estructuras de control de flujo (ambas son condiciones): for, while

Código que hicimos en clase:

decimal = int(input())
resultado = ""
cociente = decimal
while cociente != 1:
    residuo = cociente % 2
    cociente = cociente // 2
    resultado = resultado + str(residuo)
resultado = resultado + str(cociente)
resultado = resultado[::-1]
print(resultado)

Algebra Booleana: Es una rama especial del álgebra que se usa principalmente en electrónica digital. El álgebra booleana fue inventada en el año 1854 por el matemático inglés George Boole. Este es un método para simplificar los circuitos lógicos (o a veces llamados circuitos de conmutación lógica) en electrónica digital.

Operadores Lógicos:

AND Empleado para asociar dos términos o frases, validando que ambos valores booleanos sean verdaderos.

OR Asocia dos términos o frases, validando que al menos uno de los dos valores sea verdadero.

<html>
<body>
<!--StartFragment-->

Operandos |   | AND | OR
-- | -- | -- | --
V | V | V | V
V | F | F | V
F | V | F | V
F | F | F | F

<!--EndFragment-->
</body>
</html>

V = Verdadero, F = Falso

<html>
<body>
<!--StartFragment--><ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(230, 237, 243); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">XOR</strong><span> </span>La compuerta XOR, también conocida como "OR exclusiva", es una compuerta lógica que tiene dos entradas y una salida. Su función es generar una salida alta (1) cuando las entradas son diferentes, y una salida baja (0) cuando las entradas son iguales.</li></ul>

  |   | XOR
-- | -- | --
F | F | F
F | V | V
V | F | V
V | V | F

<!--EndFragment-->
</body>
</html>


## Clase 6:

Símbolos de OR, AND y NOT
-AND: A ^ B

-OR: A v B

-NOT: ~A

Compuertas Lógicas: Son circuitos electrónicos diseñados para obtener resultados booleanos (0,1) los cuales se obtienen de operaciones lógicas binarias (suma, multiplicación). Dichas compuertas son AND, OR, NOT, NAND, NOR, XOR y XNOR.

Tres propiedades de Algebra de Boole:

Conmutativa: A + B = B + A y A · B = B · A

Asociativas: (A · B) · C = A · ( B · C)

Distributivas: A · (B + C) = (A · B) + (A · C) y A + (B · C) = (A + B) · (A + C)

Circuitos

-AND-OR-NOT

Tablas de Leyes Fundamentales (AND, OR Y NOT):

  OR:

A + 0 = A

A + 1 = 1

A + A = A

A + Ā = A

  AND:

A · 0 = 0

A · 1 = A

A · A = A

A · Ā = 0

Operador AND: Cuenta con una puerta que tiene dos entradas y una salida, que es el resultado de la operación AND.

Operador OR: Al igual que en el caso del AND, cada puerta tiene dos entradas y una salida que representa el resultado de la operación OR.

Operador NOT: Cuenta con una puerta que tiene una sola entrada y una salida que es la inversión de la entrada.


## Clase 7 

<html>
<body>
<!--StartFragment--><ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(230, 237, 243); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">Repaso de las<span> </span><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">tablas de verdad</strong><span> </span>de AND, OR y NOT.</p></li><li style="box-sizing: border-box; margin-top: 0.25em;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">Desarrollo de la tabla de verdad de esta expresión<span> </span><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">(A + B)C + (ABC)</strong><span> </span>:</p></li></ul>

A | B | C | A + B | (A+B)C | AB | ABC | S
-- | -- | -- | -- | -- | -- | -- | --
0 | 0 | 0 | 0 | 0 | 0 | 0 | 0
0 | 0 | 1 | 0 | 0 | 0 | 0 | 0
0 | 1 | 0 | 1 | 0 | 0 | 0 | 0
0 | 1 | 1 | 1 | 1 | 0 | 0 | 1
1 | 0 | 0 | 1 | 0 | 0 | 0 | 0
1 | 0 | 1 | 1 | 1 | 0 | 0 | 1
1 | 1 | 0 | 1 | 0 | 1 | 0 | 0
1 | 1 | 1 | 1 | 1 | 1 | 1 | 1

<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(230, 237, 243); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;"><p style="box-sizing: border-box; margin-top: 16px; margin-bottom: 16px;">Se realizo el<span> </span><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">circuito</strong><span> </span>completo de la expresión<span> </span><kbd style="box-sizing: border-box; font: 11px / 10px ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; display: inline-block; padding: 3px 5px; color: var(--fgColor-default, var(--color-fg-default)); vertical-align: middle; background-color: var(--bgColor-muted, var(--color-canvas-subtle)); border-top-color: ; border-top-style: ; border-top-width: ; border-right-color: ; border-right-style: ; border-right-width: ; border-bottom-style: ; border-bottom-width: ; border-left-color: ; border-left-style: ; border-left-width: ; border-image-source: ; border-image-slice: ; border-image-width: ; border-image-outset: ; border-image-repeat: ; border-bottom-color: var(--borderColor-neutral-muted, var(--color-neutral-muted)); border-radius: 6px; box-shadow: inset 0 -1px 0 var(--borderColor-neutral-muted, var(--color-neutral-muted));">A+B+CD</kbd><span> </span><em style="box-sizing: border-box;">(cuenta con línea recta arriba)</em><span> </span>, apunte en la libreta.</p></li></ul><!--EndFragment-->
</body>
</html>


## Clase 8

Repaso general de la tarea de la anterior clase

Lectura de los flyers de Github

El componente 7485 permite introducir 4 dígitos

Tarea para la próxima clase: Sumador de 4 bits (dígitos) en el protoboard, con compuertas lógicas básicas.


## Clase 9

Se realizo un Kahoot con fines de hacer una evaluación al grupo


## Clase 10

No hubo clases porque el profe estaba malito


## Clase 11

En clase, el profesor trajo 2 protoboards físicas para trabajar en grupo, se observaron y ambos LEDS prendieron.


## Clase 12

Hubo evaluación del parcial en un kahoot