# Estudio de las Partes del Robot PIERO: Dispositivos y Cableado

###  En esta etapa inicial de la investigación sobre el robot PIERO, nos hemos dedicado a explorar de manera detallada los elementos fundamentales y la instalación del cableado requerido para ensamblar y operar el robot. Me impresionó especialmente cómo cada dispositivo es crucial para el movimiento y la interacción del robot con su entorno, y cómo, a pesar de su aparente complejidad con el robot visto en clase, su cableado y conexión son bastante sencillos.

## Componentes Principales del Robot PIERO
![motor con rueda](https://github.com/user-attachments/assets/fc06e6f1-2265-43b0-b6dc-e3e6b4f56709)

**-Motores con Ruedas (x2)**: Los motores son de corriente continua de 12V y 170 RPM. Estos motores son fundamentales para el desplazamiento del robot y conforman la base de su sistema de movimiento. Elegir los motores apropiados es crucial, ya que cualquier cambio en el voltaje o la velocidad puede impactar en el funcionamiento del robot. El ensamblaje de los motores con ruedas garantiza tracción y estabilidad, a pesar de eso, en nuestro caso añadiremos ruedas caster o locas para aumentar la estabilidad aún más.

![lca1010a](https://github.com/user-attachments/assets/0c6cc2c1-5139-4d9e-a8e4-08744dde88be)

**-Arduino Mega 2560**: Funciona como el cerebro del robot. La característica más destacada del Arduino Mega 2560 es su habilidad para controlar numerosas entradas y salidas gracias a gran abanico de pines. Esto posibilita la conexión sin dificultades de múltiples sensores y actuadores. Lo importante a la hora de comprarlo es fijarse en el chip de comunicaciones, que tiene que ser cuadrado según las especificaciones, ya que algunos chips de modelos diferentes podrían no ser compatibles con ciertas librerías o programas.


![driver](https://github.com/user-attachments/assets/97a91e1a-5f60-451e-8ca8-12479732a0c2)

**-Driver de Potencia L298N**: Este elemento tiene la responsabilidad de manejar los motores. Actúa como un puente H que proporciona control de velocidad y rotación del motor mediante PWM (modulación de ancho de pulso).He leido que lo recomendable es comprar packs de cinco porque salen más económicos y tienes de repuesto por si se estropea por el uso, que al parecer suele ser un caso muy frecuente. En nuestro caso no creo que sea necesario.


![sensor ultrasonidos](https://github.com/user-attachments/assets/48ce2882-181b-4222-862f-62d08f6ef41d)
![sensor de distancia laser](https://github.com/user-attachments/assets/0381ffe2-8f17-41a1-b2cb-b42ef269cf76)


**-Sensores de Distancia (Láser y Ultrasonidos)**: Los sensores de distancia son esenciales para detectar obstáculos y prevenir colisiones durante el desplazamiento del robot. Los sensores de láser, como el VL53L0X, son altamente precisos y tienen un alcance de detección corto pero preciso. Por otro lado, los sensores de ultrasonido ofrecen una mayor cobertura pero menos precisión que los de láser. Tanto los sensores láser como los ultrasonidos se conectan a los pines digitales del Arduino, lo cual hace que la integración sea más sencilla, y al juntar ambos tipos, como planeamos hacer, se logra un equilibrio entre precisión y alcance.

![pack-de-2-baterias-li-ion-18650-2400mah-37v](https://github.com/user-attachments/assets/630676de-b5b8-4d26-be37-59a526c30c9f)

**-Baterías y Porta Baterías**: Para el suministro de energía, se emplean baterías del tipo 18650, las cuales son recargables y presentan una adecuada combinación entre capacidad y tamaño. El soporte de baterías facilita una instalación segura y organizada, conectándose al Arduino mediante un interruptor para regular el encendido y apagado del sistema.

![voltimetro](https://github.com/user-attachments/assets/1efdb843-4632-4274-a111-10ac87f57a30)

**-Voltímetro**: Es un elemento pequeño pero imprescindible para supervisar la descarga de la batería en tiempo real. Al anticipar el momento de recargar las baterías, se evita que el robot se quede sin energía mientras está en funcionamiento.

![cables-dupont-macho-macho-40-cm-40-unidades](https://github.com/user-attachments/assets/2c65bff1-1a82-42d9-8c63-773507afdd6f)

**-Cables Du Pont y Conexiones**: El cableado correcto es esencial en el proceso de montaje. El uso de cables Du Pont hace que sea más fácil conectar los diferentes módulos al Arduino. Durante la investigación, noté la importancia de reducir las interferencias eléctricas en el cableado del robot, especialmente al manipular señales y datos de control. El uso de cables de longitud adecuada y técnicas de blindaje o trenzado para cables de señal es fundamental para reducir el ruido electromagnético que puede interferir con la precisión del sensor y el rendimiento del motor.

## Cableado del Robot PIERO
### El cableado del robot es una de las partes más cruciales que demanda mayor concentración. Garantizar la adecuada conexión de las piezas es clave para el correcto funcionamiento del robot. A continuación, resalto algunos puntos clave:

**-Conexión de los Motores al Driver L298N**: Los motores se enlazan al controlador a través de las clavijas de salida del motor del L298N. Este controlador también se conecta a los pines de control del Arduino (generalmente pines digitales).Asimismo, es necesario enlazar el módulo de alimentación para asegurar que los motores cuenten con la cantidad adecuada de energía.

**-Conexión de Sensores**: Tanto los sensores láser como los de ultrasonido son conectados a los pines digitales del Arduino. Configurar adecuadamente los pines de entrada y salida y programar Arduino de forma eficiente es crucial para la lectura de datos.

**-Baterías y Sistema de Alimentación**: Se conectan las baterías al Arduino y a los motores mediante un sistema de distribución de energía que cuenta con un interruptor y un voltímetro. Esto no solo hace más sencillo encender y apagar al robot, sino que también permite vigilar constantemente el estado de la batería.


**En resumen, esta investigación me ayudó a comprender cómo la selección y conexión correcta de los componentes afecta directamente el rendimiento y el funcionamiento del robot PIERO. Cada componente del robot realiza una función específica y todos los elementos deben estar conectados con el cableado correcto para garantizar el funcionamiento óptimo del robot.**


***

# Estudio de la programación IDE del Arduino Mega (Interrupciones, lectura encoders)
### Arduino dispone de dos tipos de eventos en los que definir interrupciones. Por un lado tenemos las interrupciones de timers. Por otro lado, tenemos las interrupciones de hardware, que responden a eventos ocurridos en ciertos pines físicos.

Dentro de las interrupciones de hardware, que son las que nos ocupan en esta entrada, Arduino es capaz de detectar los siguientes eventos.

* <RISING>, ocurre en el flanco de subida de <LOW> a <HIGH>
* <FALLING>, ocurre en el flanco de bajada de <HIGH> a <LOW>
* <CHANGING>, ocurre cuando el pin cambia de estado (rising + falling)
* <LOW>, se ejecuta continuamente mientras está en estado <LOW>

Los pines susceptibles de generar interrupciones varían en función del modelo de Arduino. El Arduino Mega dispone de 6 interrupciones, en los pines 2, 3, 21, 20, 19 y 18 respectivamente.

![Arduino-Mega-Pinout](https://github.com/user-attachments/assets/f010aa3b-ab0f-4f4c-bba4-5fd6604493bb)


![Captura de pantalla 2024-09-20 115055](https://github.com/user-attachments/assets/7a1aa8af-6413-42d4-9da1-ab5a1161969c)


## Función ISR
La función asociada a una interrupción se denomina ISR (Interruption Service Routines) y, por definición, tiene que ser una función que no recibe nada y no devuelva nada.
Dos ISR no pueden ejecutarse de forma simultánea. En caso de dispararse otra interrupción mientras se ejecuta una ISR, la función ISR se ejecuta una a continuación de otra. Al diseñar una ISR debemos mantener el menor tiempo de ejecución posible.
Frecuentemente la función de la ISR se limitará a activar un flag, incrementar un contador, o modificar una variable. Esta modificación será atendida posteriormente en el hilo principal, cuando sea oportuno.

Para poder modificar una variable externa a la ISR dentro de la misma debemos declararla como “volatile”. El indicador “volatile” indica al compilador que la variable tiene que ser consultada siempre antes de ser usada, dado que puede haber sido modificada de forma ajena al flujo normal del programa.

Las interrupciones tienen efectos en la medición del tiempo de Arduino, tanto fuera como dentro de la ISR, porque Arduino emplea interrupciones de tipo Timer para actualizar la medición del tiempo.
Durante la ejecución de una interrupción Arduino no actualiza el valor de la función millis y micros.

Dentro de la ISR el resto de interrupciones están desactivadas. Esto supone:
* La función millis no actualiza su valor, por lo que no podemos utilizarla para medir el tiempo dentro de la ISR. 
* Como consecuencia, la función delay() no funciona, ya que basa su funcionamiento en la función millis().
* La función micros() actualiza su valor dentro de una ISR, pero empieza a dar mediciones de tiempo inexactas pasado el rango de 500us.
* En consecuencia, la función <delayMicroseconds> funciona en ese rango de tiempo, aunque debemos evitar su uso porque no deberíamos introducir esperas dentro de una ISR.

## Creación de interrupciones en Arduino
Para definir una interrupción en Arduino usamos la función:
<attachInterrupt(interrupt, ISR, mode);>

Donde interrupt es el número de la interrupción que estamos definiendo, ISR la función de callback asociada, y mode una de las opciones disponibles (FALLING, RISING, CHANGE y LOW).
No obstante, es más limpio emplear la función digitalPinToInterrupt(), que convierte un Pin a la interrupción equivalente.
<attachInterrupt(digitalPinToInterrupt(pin), ISR, mode);>

Otras funcionas interesantes para la gestión de interrupciones son:
* <DetachInterrupt(interrupt)>, anula la interrupción.
* <NoInterrupts()>, desactiva la ejecución de interrupciones hasta nueva orde.
* <Interrupts()>, reactiva las interrupciones.


***
# Estudio del Arduino Mega 2560 para su programación con Simulink: librería y entorno específico
## Lectura, escritura y análisis de datos de los sensores de Arduino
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


# Programación en Arduino Mediante Matlab y Simulink
Para empezar a operar nuestro Arduino en el software de Matlab deberemos instalarnos dos paquetes de soporte. Para ello realizaremos los tres siguientes pasos.
1. Abriremos el software Matlab
2. Accederemos a “Home”  > "Adds-Ons" > "Get Adds-Ons"
3. Instalamos los dos siguientes Adds-Ons:
 
Una vez instalados, separaremos la configuración de nuestro Arduino dependiendo de si utilizamos Matlab o Simulink
Matlab
Para establecer la conexión entre Matlab y nuestra placa deberemos poner el siguiente comando: 
a = arduino()  Se utilizará si hemos conectado al ordenador un hardware Arduino oficial

a = arduino('COM3','Uno'). Se utilizara si el hardware no es oficial. ## “COM3” es el puerto del ordenador y “Uno” es el modelo del hardware.

Los comandos que nos dan los “adds-ons” instalados son los siguientes
 

## Simmulink
Para establecer la conexión entre Simulink y nuestra placa deberemos pulsar el botón “Model Configuration Parameters Button”
 
Una vez dentro, accedemos a la pestaña “Hardware Implementation” y rellenamos el hueco de “Hardware Board” con el nombre de nuestra placa.

Para simular nuestro proyecto en Simulink deberemos elegir el modo de simulación externo (para ejecutar nuestro programa en el hardware Arduino). Deberemos poner también el tiempo de simulación en infinito.
 
Para transferir nuestro código a la placa Arduino (evitando la necesidad de que la placa no tenga que estar siempre conectada a Simulink)
 



***

## Bibliografia:
### 1. Motores, Arduino y Drivers:
[**Guía sobre motores DC y controladores L298N**](https://projecthub.arduino.cc/lakshyajhalani56/l298n-motor-driver-arduino-motors-motor-driver-l298n-7e1b3b) - Explica cómo conectar y programar motores DC utilizando el driver L298N con Arduino. 

[**Arduino Mega 2560 Documentation**](https://docs.arduino.cc/hardware/mega-2560/) - Página oficial de Arduino, donde encontrarás las especificaciones y guías para trabajar con el Arduino Mega. 

### 2. Sensores de Distancia:

[**Sensores Ultrasonidos con Arduino**](https://naylampmechatronics.com/blog/10_tutorial-de-arduino-y-sensor-ultrasonico-hc-sr04.html)- Explicación detallada de cómo funcionan los sensores de ultrasonidos y su integración con Arduino. 

### 3. Baterías y Alimentación:
[**Tipos y uso de baterías 18650**](https://skygenius.cc/blogs/guides/beginners-guide-18650-battery?srsltid=AfmBOorltFzc_VGom9RdwE47hbEklJcBX6SuqdwlftXqpqc8sxrLYe-i)- Información sobre el uso de baterías 18650, su carga y mantenimiento. Guía sobre Cargadores y Uso de Baterías en Proyectos Electrónicos. 

### 4. Cableado y Conexiones:
[**Conexión y uso de cables Du Pont**](https://www.instructables.com/Fitting-Dupont-Connectors/) - Explicación sobre cómo utilizar estos cables para conectar los componentes de tu robot.
Cómo organizar el cableado en proyectos electrónicos - Consejos prácticos para mantener el cableado ordenado y evitar problemas. 

### 5. Información General sobre Arduino y Proyectos DIY:
[**Instructables**](https://www.instructables.com/) - Amplia colección de guías paso a paso para proyectos de robótica y electrónica, incluyendo ejemplos específicos de robots móviles.

### 6. Interrupciones en Arduino IDE:
[**Uso de interrupciones en Arduino IDE**](https://www.luisllamas.es/que-son-y-como-usar-interrupciones-en-arduino/)

### 7. Programación de Arduino en MATLAB:
[Introducción a la programación de Arduino en MATLAB](https://es.mathworks.com/discovery/arduino-programming-matlab-simulink.html)

### 8. Introducción a la programación en Arduino Mediante MATLAB/Simulink:
[Introducción a la programación en Arduino Mediante MATLAB/Simulink](https://duinobasedlearning.github.io/P0_es.html)