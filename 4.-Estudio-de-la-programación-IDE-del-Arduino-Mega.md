Arduino dispone de dos tipos de eventos en los que definir interrupciones. Por un lado tenemos las interrupciones de timers. Por otro lado, tenemos las interrupciones de hardware, que responden a eventos ocurridos en ciertos pines físicos.

Dentro de las interrupciones de hardware, que son las que nos ocupan en esta entrada, Arduino es capaz de detectar los siguientes eventos:

* `RISING`, ocurre en el flanco de subida de `LOW` a `HIGH`.
* `FALLING`, ocurre en el flanco de bajada de `HIGH` a `LOW `.
* `CHANGING`, ocurre cuando el pin cambia de estado (`rising` + `falling`)
* `LOW`, se ejecuta continuamente mientras está en estado `LOW`.

Los pines susceptibles de generar interrupciones varían en función del modelo de Arduino. El Arduino Mega 2560 dispone de 6 interrupciones, en los pines 2, 3, 21, 20, 19 y 18 respectivamente.

<p align="center">
<img src="https://github.com/user-attachments/assets/f010aa3b-ab0f-4f4c-bba4-5fd6604493bb" alt="Arduino-Mega-Pinout" width="700"/>
<img src="https://github.com/user-attachments/assets/7a1aa8af-6413-42d4-9da1-ab5a1161969c" alt="Captura de pantalla 2024-09-20 115055" width="300"/>
</p>

## Función ISR
La función asociada a una interrupción se denomina ISR (Interruption Service Routines) y, por definición, tiene que ser una función que no recibe nada y no devuelva nada.
Dos ISR no pueden ejecutarse de forma simultánea. En caso de dispararse otra interrupción mientras se ejecuta una ISR, la función ISR se ejecuta una a continuación de otra. Al diseñar una ISR debemos mantener el menor tiempo de ejecución posible.
Frecuentemente la función de la ISR se limitará a activar un flag, incrementar un contador, o modificar una variable. Esta modificación será atendida posteriormente en el hilo principal, cuando sea oportuno.

Para poder modificar una variable externa a la ISR dentro de la misma debemos declararla como “volatile”. El indicador “volatile” indica al compilador que la variable tiene que ser consultada siempre antes de ser usada, dado que puede haber sido modificada de forma ajena al flujo normal del programa.

Las interrupciones tienen efectos en la medición del tiempo de Arduino, tanto fuera como dentro de la ISR, porque Arduino emplea interrupciones de tipo Timer para actualizar la medición del tiempo.
Durante la ejecución de una interrupción, Arduino no actualiza el valor de la función `millis` y `micros`.

Dentro de la ISR el resto de interrupciones están desactivadas. Esto supone:
* La función `millis()` no actualiza su valor, por lo que no podemos utilizarla para medir el tiempo dentro de la ISR. 
* Como consecuencia, la función `delay()` no funciona, ya que basa su funcionamiento en la función `millis()`.
* La función `micros()` actualiza su valor dentro de una ISR, pero empieza a dar mediciones de tiempo inexactas pasado el rango de 500us.
* En consecuencia, la función `delayMicroseconds()` funciona en ese rango de tiempo, aunque debemos evitar su uso porque no deberíamos introducir esperas dentro de una ISR.

## Creación de interrupciones en Arduino
Para definir una interrupción en Arduino usamos la función:
`attachInterrupt(interrupt, ISR, mode);`

Donde interrupt es el número de la interrupción que estamos definiendo, ISR la función de callback asociada, y mode una de las opciones disponibles (FALLING, RISING, CHANGE y LOW).
No obstante, es más limpio emplear la función `digitalPinToInterrupt()`, que convierte un Pin a la interrupción equivalente.
`attachInterrupt(digitalPinToInterrupt(pin), ISR, mode);`

Otras funcionas interesantes para la gestión de interrupciones son:
* `DetachInterrupt(interrupt)`, anula la interrupción.
* `NoInterrupts()`, desactiva la ejecución de interrupciones hasta nueva orden.
* `Interrupts()`, reactiva las interrupciones.


## Estudios previos para el desarrollo del código
### Estudio del Arduino Mega 2560 para su programación con Simulink
#### Lectura, escritura y análisis de datos de los sensores de Arduino
El [paquete de soporte de MATLAB para Arduino](https://es.mathworks.com/hardware-support/arduino.html) permite escribir programas de MATLAB que leen y escriben datos en los dispositivos Arduino y otros dispositivos conectados, tales como Adafruit Motor Shield, I2C y SPI.

Ventajas del uso de MATLAB para la programación en Arduino:
* Lectura y escritura de datos de sensor de forma interactiva sin necesidad de esperar a la compilación del código
* [Análisis](https://es.mathworks.com/products/matlab/data-analysis.html) de los datos de sensor mediante miles de funciones prediseñadas para el procesamiento de señales, el [aprendizaje automático](https://es.mathworks.com/solutions/machine-learning.html), el [modelado matemático](https://es.mathworks.com/solutions/mathematical-modeling.html), etc.
* Visualización rápida de los datos gracias a la amplia gama de [tipos de gráficos](https://es.mathworks.com/products/matlab/plot-gallery.html) de MATLAB

Con Simulink Support Package for Arduino, puede desarrollar el algoritmo en Simulink y desplegar en Arduino con generación de código automática. Luego, el procesamiento se realiza en el dispositivo Arduino.

Ventajas del uso de Simulink para la programación en Arduino:

* [Desarrollo y simulación de los algoritmos en Simulink](https://es.mathworks.com/products/simulink.html) y uso de la generación automática de código para ejecutarlos en el dispositivo
* Incorporación de rutinas de procesamiento de señales, [diseño de control](https://es.mathworks.com/discovery/control-design-software.html), [lógica de estados](https://es.mathworks.com/products/stateflow.html) y otras rutinas avanzadas de matemáticas e ingenierí­a en los proyectos de hardware
* Ajuste y optimización interactivos de parámetros mientras el algoritmo se ejecuta en el dispositivo
* Modificación fácil de algoritmos para su ejecución en otras plataformas de hardware comerciales de bajo coste

<br><br>
### Programación en Arduino Mediante Matlab y Simulink
Para empezar a operar nuestro Arduino en el software de Matlab deberemos instalarnos dos paquetes de soporte. Para ello realizaremos los tres siguientes pasos:
1. Abriremos el software Matlab
2. Accederemos a “Home”  > "Adds-Ons" > "Get Adds-Ons"
3. Instalamos los dos siguientes Adds-Ons:

<p align="center">
<img src="https://github.com/user-attachments/assets/93e0f456-99da-4a42-b864-97f34a10600c" alt="imagen" width="1100"/>
</p>

 
Una vez instalados, separaremos la configuración de nuestro Arduino dependiendo de si utilizamos Matlab o Simulink.
Para establecer la conexión entre Matlab y nuestra placa deberemos poner el siguiente comando:

`a = arduino()`. Se utilizará si hemos conectado al ordenador un hardware Arduino oficial

`a = arduino('COM3','Uno')`. Se utilizara si el hardware no es oficial. “COM3” es el puerto del ordenador y “Uno” es el modelo del hardware.
 
<br><br>
### Simmulink
Para establecer la conexión entre Simulink y nuestra placa deberemos pulsar el botón “Model Configuration Parameters Button”
 
Una vez dentro, accedemos a la pestaña “Hardware Implementation” y rellenamos el hueco de “Hardware Board” con el nombre de nuestra placa. Además, debemos ajustar los baudios, todas las opciones a 115200.

Para simular nuestro proyecto en Simulink deberemos elegir el modo de simulación externo (para ejecutar nuestro programa en el hardware Arduino). Deberemos poner también el tiempo de simulación en infinito.
 
Para transferir nuestro código a la placa Arduino (evitando la necesidad de que la placa no tenga que estar siempre conectada a Simulink) hay que pulsar el botón de "Build, Deploy & start".
<p align="center">
<img src="https://github.com/user-attachments/assets/b7f81aff-8a07-4cd5-a936-d2518e8590bf" alt="imagen" width="300"/>
</p>