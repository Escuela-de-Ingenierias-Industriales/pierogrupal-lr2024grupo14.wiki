# Estudio de las Partes del Robot PIERO: Dispositivos y Cableado

###  En esta etapa inicial de la investigación sobre el robot PIERO, me he dedicado a explorar de manera detallada los elementos fundamentales y la instalación del cableado requerido para ensamblar y operar el robot. Me impresionó especialmente cómo cada dispositivo es crucial para el movimiento y la interacción del robot con su entorno, y cómo su conexión, sorprendentemente sencilla, contrastaba con la aparente complejidad del robot visto en clase.

## Componentes Principales del Robot PIERO
![motor con rueda](https://github.com/user-attachments/assets/fc06e6f1-2265-43b0-b6dc-e3e6b4f56709)

**-Motores con Ruedas (x2)**: Los motores son de 12V y 170 RPM y son del tipo DC.Estos motores son fundamentales para el desplazamiento del robot y constituyen la base de su sistema de movimiento.Elegir los motores apropiados es crucial, ya que cualquier cambio en el voltaje ola velocidad (RPM) puede impactar el funcionamiento del robot.El ensamblaje de los motores con ruedas garantiza tracción y estabilidad, pero en nuestro caso añadiremos ruedas caster/locas para aumentar la estabilidad

![lca1010a](https://github.com/user-attachments/assets/0c6cc2c1-5139-4d9e-a8e4-08744dde88be)

**-Arduino Mega 2560**: Funciona como el cerebro de la máquina.La característica más destacada del Arduino Mega 2560 es su habilidad para controlar numerosas entradas y salidas gracias a su amplia cantidad de pines.Esto posibilita la conexión sin dificultades de múltiples sensores y actuadores.Es esencial que el chip de comunicaciones sea cuadrado, según las especificaciones, huho que buscarlo cuidadosamente en aliexpress, ya que algunos chips de modelos diferentes podrían no ser compatibles con ciertas librerías o programas


![driver](https://github.com/user-attachments/assets/97a91e1a-5f60-451e-8ca8-12479732a0c2)

**-Driver de Potencia L298N**: Este elemento tiene la responsabilidad de manejar los motores. Actúa como un puente H que proporciona control de velocidad y rotación del motor mediante PWM (modulación de ancho de pulso).Una curiosidad es que aunque solo necesitas uno, es una buena idea hacerte con 5 porque suelen ser más económicos y se pueden utilizar como recambio en caso de fallo, aunque no creo que sea realmente necesario en nuestro caso.


![sensor ultrasonidos](https://github.com/user-attachments/assets/48ce2882-181b-4222-862f-62d08f6ef41d)
![sensor de distancia laser](https://github.com/user-attachments/assets/0381ffe2-8f17-41a1-b2cb-b42ef269cf76)


**-Sensores de Distancia (Láser y Ultrasonidos)**: Los sensores de distancia son esenciales para detectar obstáculos y prevenir colisiones durante el desplazamiento del robot. Los sensores de láser, como el VL53L0X, son altamente precisos y tienen un alcance de detección corto pero confiable. Por otro lado, los sensores de ultrasonido ofrecen una mayor cobertura pero menos precisión que los de láser. Tanto los sensores láser como los ultrasonidos se conectan a los pines digitales del Arduino, lo cual hace que la integración sea más sencilla, y al juntar ambos tipos, como planeamos hacer, se logra una buena combinación de precisión y alcance

![pack-de-2-baterias-li-ion-18650-2400mah-37v](https://github.com/user-attachments/assets/630676de-b5b8-4d26-be37-59a526c30c9f)

**-Baterías y Porta Baterías**: Para el suministro de energía, se emplean baterías del modelo 18650, las cuales son recargables y presentan una adecuada combinación entre capacidad y tamaño.Reciclar baterías de portátiles viejos es una alternativa económica y sostenible, lo cual resulta interesante.El soporte de baterías facilita una instalación segura y organizada, conectándose al Arduino mediante un interruptor para regular el encendido y apagado del sistema.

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

## Bibliografia:
### 1. Motores, Arduino y Drivers:
[**Guía sobre motores DC y controladores L298N**](https://projecthub.arduino.cc/lakshyajhalani56/l298n-motor-driver-arduino-motors-motor-driver-l298n-7e1b3b) - Explica cómo conectar y programar motores DC utilizando el driver L298N con Arduino. 

[**Arduino Mega 2560 Documentation**](https://docs.arduino.cc/hardware/mega-2560/) - Página oficial de Arduino, donde encontrarás las especificaciones y guías para trabajar con el Arduino Mega. 

### 2. Sensores de Distancia:

[**Sensores Ultrasonidos con Arduino**](https://naylampmechatronics.com/blog/10_tutorial-de-arduino-y-sensor-ultrasonico-hc-sr04.html)- Explicación detallada de cómo funcionan los sensores de ultrasonidos y su integración con Arduino. 

### 3. Baterías y Alimentación:
[**Tipos y uso de baterías 18650 **](https://skygenius.cc/blogs/guides/beginners-guide-18650-battery?srsltid=AfmBOorltFzc_VGom9RdwE47hbEklJcBX6SuqdwlftXqpqc8sxrLYe-i)- Información sobre el uso de baterías 18650, su carga y mantenimiento. Guía sobre Cargadores y Uso de Baterías en Proyectos Electrónicos. 

### 4. Cableado y Conexiones:
[**Conexión y uso de cables Du Pont**](https://www.instructables.com/Fitting-Dupont-Connectors/) - Explicación sobre cómo utilizar estos cables para conectar los componentes de tu robot.
Cómo organizar el cableado en proyectos electrónicos - Consejos prácticos para mantener el cableado ordenado y evitar problemas. 

### 5. Información General sobre Arduino y Proyectos DIY:
[**Instructables**](https://www.instructables.com/) - Amplia colección de guías paso a paso para proyectos de robótica y electrónica, incluyendo ejemplos específicos de robots móviles.