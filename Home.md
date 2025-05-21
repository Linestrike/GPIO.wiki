**GPIO**

En esta actividad se explora el uso de los pines de propósito general (GPIO) de la Raspberry Pi, enfocándose en su configuración como salidas digitales. Para ello, se implementa un contador ascendente en formato hexadecimal (de 0 a F), utilizando un display de 7 segmentos de cátodo común. El objetivo es encender los segmentos correspondientes para representar cada dígito, controlando cada uno a través de un pin GPIO.

Esta práctica permite familiarizarse con la programación en Python para hardware, así como con el manejo de señales digitales básicas. También se refuerzan conceptos como el mapeo de pines, la temporización de señales y la conversión de datos a una representación visual. Las transiciones entre los números del contador se programan para que ocurran cada segundo, permitiendo observar claramente el funcionamiento del sistema. Además, se consideran las características eléctricas de la Raspberry Pi, cuya salida máxima por pin es de 3.3V, por lo que se hace uso de resistencias para proteger los componentes conectados.Welcome to the GPIO wiki!

**Materiales**

- Cables jumper tipo macho-hembra

- Raspberry Pi (modelo utilizado: especificar modelo, ej. Raspberry Pi 4)

- Protoboard (placa de pruebas)

- Fuente de alimentación adecuada para la Raspberry Pi (5V, mínimo 2.5A)

**Código**

Este script en Python permite mostrar un contador de 0 a F (hexadecimal) en un display de 7 segmentos utilizando los pines GPIO de la Raspberry Pi.

1. Importación de bibliotecas

`import RPi.GPIO as GPIO`

`import time`

importan las bibliotecas necesarias:
- _RPi.GPIO_: permite controlar los pines GPIO de la Raspberry Pi.
- _time_: permite usar funciones de temporización (como sleep para pausar el programa por un segundo entre números).

2. Configuración de los pines GPIO

`GPIO.setmode(GPIO.BCM)`

`GPIO.setwarnings(False)`

- Se usa el modo BCM, lo que significa que los números de los pines usados corresponden al número GPIO (no al número físico del pin).
- Se desactivan las advertencias por si el script se ejecuta más de una vez sin limpiar los pines.


3. Definición de pines conectados al display

`Led = [17, 27, 22, 5, 6, 26, 23]  # Pines A-G del display`

- Esta lista contiene los 7 pines GPIO que se conectan a los segmentos A-G del display de 7 segmentos.
- Estos pines fueron elegidos arbitrariamente entre los GPIO disponibles en la Raspberry Pi, siempre que no estén en uso por otro periférico. Lo importante es que después se configuren correctamente y que se mantenga la correspondencia con los segmentos físicos del display. 

4. Configuración de cada pin como salida

`for pin in Led:`

    GPIO.setup(pin, GPIO.OUT)

- Se configura cada uno de los pines como salida digital, ya que van a enviar señales al display.

5. Tabla de segmentos para los números 0-F

`segmentos = [`

    [1,1,1,1,1,1,0],  # 0

    ...

    [1,0,0,0,1,1,1],  # F

`]`

- Es una tabla de verdad: cada sublista representa qué segmentos del display deben encenderse (1) o apagarse (0) para formar un número hexadecimal (de 0 a F).

6. Bucle principal

` while True:`

    for i in range(16):

        for j in range(7):

            GPIO.output(Led[j], segmentos[i][j])

        time.sleep(1)

- El programa entra en un bucle infinito (while True) que:
- Muestra cada número hexadecimal del 0 al F encendiendo los segmentos correspondientes. 
- Espera 1 segundo antes de mostrar el siguiente número. 

7. Manejo de interrupción y limpieza

`except KeyboardInterrupt:`

    print("Programa detenido por el usuario")

`finally:`

    GPIO.cleanup()

- Si el usuario presiona Ctrl + C, el programa se detiene de forma segura y libera los pines usados con GPIO.cleanup().

**Metodología**

1. Objetivo

Configurar y controlar los pines GPIO de la Raspberry Pi como salidas digitales para mostrar un contador hexadecimal (de 0 a F) en un display de 7 segmentos, con una transición de un segundo entre cada número.

2. Materiales

- Raspberry Pi (modelo con pines GPIO disponibles)
- Display de 7 segmentos modelo 5161AS (de cátodo común)
- Resistencias (330Ω )
- Jumpers (macho-hembra)
- Protoboard
- Python 3 instalado en la Raspberry Pi
- Librería RPi.GPIO (incluida por defecto en la mayoría de distribuciones) 

3. Conexión de hardware

- Se utilizó un display de 7 segmentos modelo 5161AS, el cual es de cátodo común.
- Se identificaron los 7 segmentos (A-G) del display y se conectaron a los pines GPIO de la Raspberry Pi.
- Los pines GPIO usados fueron 17, 27, 22, 5, 6, 26 y 23, asignados arbitrariamente entre los disponibles en la Raspberry.
- Cada conexión pasó por una resistencia para proteger los LEDs internos del display.
- El pin común del display (cátodo común) fue conectado a GND. 

4. Desarrollo del código

- Se importaron las librerías necesarias: RPi.GPIO para el control de pines y time para manejar los intervalos de tiempo.
- Se configuraron los pines como salidas digitales.
- Se definió una tabla de segmentos con los valores binarios correspondientes para mostrar los dígitos del 0 al F (hexadecimal).
- Se creó un bucle while que muestra cada número durante un segundo en el display.
- Se implementó una interrupción por teclado para detener el programa de forma segura y limpiar los pines. 

5. Ejecución y verificación

- Se ejecutó el script en la Raspberry Pi.
- Se observaron los cambios secuenciales en el display de 0 a F, verificando que cada dígito se mostrara correctamente.
- Se validó que las transiciones entre dígitos ocurrieran cada 1 segundo.
- Al detener el programa con Ctrl+C, los pines GPIO se liberaron correctamente.

**Conclusión**

Esta práctica permitió comprender el funcionamiento básico de los pines GPIO de la Raspberry Pi al configurarlos como salidas digitales para controlar un display de 7 segmentos. A través de la programación en Python, se logró implementar un contador hexadecimal ascendente, lo que facilitó la visualización física del control digital.

Durante el desarrollo se fortalecieron habilidades clave como el mapeo de pines, el uso de bibliotecas específicas para hardware (RPi.GPIO), y la estructuración de código con temporización adecuada. También se destacó la importancia de respetar los niveles de voltaje del sistema (3.3V), y de implementar buenas prácticas de conexión, como el uso de resistencias protectoras.

Esta experiencia refuerza el entendimiento de la interacción entre software y hardware en sistemas embebidos, y sienta las bases para proyectos más complejos que involucren interfaces físicas y procesamiento digital con Raspberry Pi.