# Estudio de las Partes del Robot PIERO: Dispositivos y Cableado

###  En esta primera parte del estudio sobre el robot PIERO, he investigado en profundidad sobre los componentes principales y el cableado necesario para el montaje y funcionamiento del robot. Lo que más me llamó la atención es cómo cada dispositivo cumple un rol esencial para el movimiento y la interacción del robot con su entorno, así como su inesperada sencillez en el conexionado de estos, debido a que en el robot visto en clase parecía más lioso y complicado.

## Componentes Principales del Robot PIERO
![motor con rueda](https://github.com/user-attachments/assets/fc06e6f1-2265-43b0-b6dc-e3e6b4f56709)

**-Motores con Ruedas (x2)**: Los motores son de tipo DC de 12V y 170 RPM. Estos motores son los que permiten el movimiento del robot y son la base de la locomoción del sistema. Es fundamental elegir los motores correctos, ya que cualquier variación en el voltaje o la velocidad (RPM) podría afectar el rendimiento del robot. El montaje de los motores con sus ruedas está diseñado para proporcionar suficiente tracción y estabilidad, aún así, en el que haremos nosotros le pondremos 1 o 2 ruedas caster/locas para mayor estabilidad.

![lca1010a](https://github.com/user-attachments/assets/0c6cc2c1-5139-4d9e-a8e4-08744dde88be)

**-Arduino Mega 2560**: Actúa como el cerebro del robot. Lo interesante del Arduino Mega 2560 es su capacidad para manejar múltiples entradas y salidas debido a su gran número de pines. Esto permite conectar varios sensores y actuadores sin problemas. Es crucial que el chip de comunicaciones sea cuadrado, como se indica en las especificaciones, hubo que buscarlo con detenimiento en aliexpress, ya que algunos modelos tienen chips diferentes que podrían no ser compatibles con ciertas librerías o programas.

![driver](https://github.com/user-attachments/assets/97a91e1a-5f60-451e-8ca8-12479732a0c2)

**-Driver de Potencia L298N**: Este componente se encarga de controlar los motores. Funciona como un puente H que permite cambiar la dirección de rotación del motor y controlar la velocidad mediante PWM (modulación de ancho de pulso). Me pareció interesante aprender que, aunque solo se necesita un driver, se recomienda comprar un pack de 5 porque suelen salir más baratos y sirven como repuestos en caso de fallo, aunque con el uso que le vamos a dar no lo veo realmente necesario.

![sensor ultrasonidos](https://github.com/user-attachments/assets/48ce2882-181b-4222-862f-62d08f6ef41d)
![sensor de distancia laser](https://github.com/user-attachments/assets/0381ffe2-8f17-41a1-b2cb-b42ef269cf76)


**-Sensores de Distancia (Láser y Ultrasonidos)**: Los sensores de distancia son fundamentales para la detección de obstáculos y para evitar colisiones durante el movimiento del robot. Los sensores láser (como el VL53L0X) son muy precisos y tienen un rango de detección corto pero confiable, mientras que los sensores de ultrasonidos proporcionan una mayor cobertura, aunque con menor precisión en comparación con el láser. Ambos tipos de sensores se conectan a los pines digitales del Arduino, lo que facilita la integración, y al combinar ambos tipos, como vamos a hacer, se obtiene un buen equilibrio entre precisión y rango.

![pack-de-2-baterias-li-ion-18650-2400mah-37v](https://github.com/user-attachments/assets/630676de-b5b8-4d26-be37-59a526c30c9f)

**-Baterías y Porta Baterías**: Para el suministro de energía, se usan baterías de tipo 18650, que son recargables y ofrecen un buen balance entre capacidad y tamaño. Es interesante que se pueden reciclar baterías de portátiles viejos, lo cual es una opción económica y sostenible. El porta baterías permite un montaje seguro y ordenado, conectándose al Arduino a través de un interruptor para controlar el encendido y apagado del sistema.

![voltimetro](https://github.com/user-attachments/assets/1efdb843-4632-4274-a111-10ac87f57a30)

**-Voltímetro**: Es un dispositivo pequeño pero esencial para monitorear la descarga de la batería en tiempo real. De esta manera, se puede prever cuándo es necesario recargar las baterías, evitando que el robot se quede sin energía durante su funcionamiento.

![cables-dupont-macho-macho-40-cm-40-unidades](https://github.com/user-attachments/assets/2c65bff1-1a82-42d9-8c63-773507afdd6f)

**-Cables Du Pont y Conexiones**: Una parte fundamental del montaje es el cableado adecuado. Utilizar cables Du Pont facilita las conexiones entre los distintos módulos y el Arduino. Durante la investigación, descubrí la importancia de minimizar la interferencia eléctrica en el cableado del robot, especialmente cuando se trabaja con señales de control y datos. Es fundamental usar cables de una longitud adecuada y emplear técnicas de apantallamiento o trenzado en cables de señal para reducir el ruido electromagnético, que puede afectar la precisión de los sensores y el funcionamiento de los motores. 

## Cableado del Robot PIERO
### El cableado del robot es uno de los aspectos más críticos y que requiere más atención. La correcta conexión de los componentes asegura que el robot funcione de manera adecuada. A continuación, destaco algunas consideraciones clave:

**-Conexión de los Motores al Driver L298N**: Los motores se conectan al driver mediante los pines de salida del motor del L298N. Este driver a su vez se conecta a los pines de control del Arduino (por lo general, pines digitales). Además, se debe conectar el módulo de alimentación para que los motores reciban la energía necesaria.

**-Conexión de Sensores**: Los sensores de distancia, tanto láser como ultrasonidos, se conectan a los pines digitales del Arduino. Es importante asegurarse de configurar correctamente los pines de entrada y salida para la lectura de los datos, y programar el Arduino para procesar esta información de manera eficiente.

**-Baterías y Sistema de Alimentación**: Las baterías se conectan al Arduino y a los motores a través de un sistema de distribución de energía que incluye un interruptor y un voltímetro. Esto no solo facilita el encendido y apagado del robot, sino que también permite monitorear la salud de la batería en todo momento.

**En conclusión, este estudio me ha permitido comprender cómo la correcta selección y conexión de los componentes afecta directamente al rendimiento y funcionalidad del robot PIERO. Cada parte del robot tiene un propósito específico, y la integración de todos los dispositivos mediante un cableado adecuado es crucial para que el robot funcione de manera óptima.**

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