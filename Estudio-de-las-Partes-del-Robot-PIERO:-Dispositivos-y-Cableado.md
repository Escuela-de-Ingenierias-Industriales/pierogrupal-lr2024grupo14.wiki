En esta etapa inicial de la investigación sobre el robot PIERO, nos hemos dedicado a explorar de manera detallada los elementos fundamentales y la instalación del cableado requerido para ensamblar y operar el robot. Cada uno de los dispositivos que conforman al PIERO es de suma para el correcto movimiento e interacción del éste con su entorno.

### Componentes Principales del Robot PIERO

<p align="center">
	<img src="https://github.com/user-attachments/assets/fc06e6f1-2265-43b0-b6dc-e3e6b4f56709" alt="motor con rueda" width="200"/>
</p>
<p align="center">
	<img src="https://cdn.discordapp.com/attachments/1250034242201849910/1323363479423291422/image.png?ex=67743dc8&is=6772ec48&hm=749dc1c1722ca175fafe8c41f6b874ba4d989b38ae63a0caf0af5c29c0726b17&" alt="lca" width="300"/>
</p>

- **Motores con encoders y ruedas (x2)**: El motor DC funciona con voltajes entre 5V a 12V, el torque y velocidad de salida varían de acuerdo al voltaje aplicado. Al trabajar con el voltaje nominal de 12V, la velocidad angular de salida será de 170 RPM (revoluciones por minuto). El dispositivo está compuesto de tres partes: el motor DC, la caja reductora y el encoder de cuadratura. La caja reductora de metal cumple la función de reducir la velocidad de entrada y aumentar el torque de salida. El encoder sirve como un sensor de velocidad y sentido de giro, funciona utilizando dos sensores de efecto Hall. El voltaje de alimentación del encoder es de 3.3V a 5V en corriente continua(DC). Estos motores son fundamentales para el desplazamiento del robot y conforman la base de su sistema de movimiento, los enconders que vienen con estos motores son esenciales para ubicar de forma precisa el robot en tiempo real.  Además contamos con una rueda caster para estabilizar su base. <br><br>

<p align="center">
	<img src="https://github.com/user-attachments/assets/0c6cc2c1-5139-4d9e-a8e4-08744dde88be" alt="lca1010a" width="200"/>
</p>

- **Arduino Mega 2560**:  Es el cerebro del robot. La característica más destacada del Arduino Mega 2560 es su habilidad para controlar numerosas entradas y salidas gracias al gran abanico de pines con los que cuenta. Esto posibilita la conexión sin dificultades de múltiples sensores y actuadores. El arduino se puede alimentar con una fuente de 12V.<br><br>

<p align="center">
<img src="https://github.com/user-attachments/assets/97a91e1a-5f60-451e-8ca8-12479732a0c2" alt="driver" width="200"/>
</p>

- **Driver de Potencia L298N**: Este elemento tiene la responsabilidad de manejar los motores. Actúa como un puente H que proporciona control de velocidad y rotación del motor mediante PWM (modulación de ancho de pulso).Este driver permite regular la salida tanto para dispositivos que requieran una entrada de 12V como aquellos que necesiten 5V. <br><br>

<p align="center">
<img src="https://github.com/user-attachments/assets/48ce2882-181b-4222-862f-62d08f6ef41d" alt="sensor ultrasonidos" width="200"/>
</p>

- **Sensores de Distancia Ultrasonidos**: Los sensores de distancia son esenciales para detectar obstáculos y prevenir colisiones durante el desplazamiento del robot. Los sensores de ultrasonido ofrecen una cobertura amplia pero poca precisión.<br><br>

- **Interruptor**.

<p align="center">
<img src="https://github.com/user-attachments/assets/630676de-b5b8-4d26-be37-59a526c30c9f" alt="pack baterías" width="200"/>
</p>
<p align="center">
<img src="https://github.com/user-attachments/assets/eba3c2f0-3491-45df-99ed-b09ac7372d22" alt="Opera Instantánea_2024-12-30_190246_www google com" width="200"/>
</p>

- **Baterías y Porta Baterías**: Para el suministro de energía, se emplean baterías de 3,7V y 3400 mAh del tipo 18650, las cuales son recargables y presentan una adecuada combinación entre capacidad y tamaño. El soporte de baterías facilita una instalación segura y organizada, conectándose al Arduino mediante un interruptor para regular el encendido y apagado del sistema.<br><br>

<p align="center">
<img src="https://github.com/user-attachments/assets/3a20e2b5-511a-4cbd-ba71-4c37b3aeb141" alt="Bluetooth" width="200"/>
</p>
- **Placa Bluetooth**: Esta es la funcionalidad que hemos añadido al proyecto.<br><br>

<p align="center">
<img src="https://github.com/user-attachments/assets/1efdb843-4632-4274-a111-10ac87f57a30" alt="voltímetro" width="200"/>
</p>

- **Indicador de voltaje**: Es un elemento pequeño pero imprescindible para supervisar la descarga de la batería en tiempo real. <br><br>

<p align="center">
<img src="https://github.com/user-attachments/assets/065ba332-55cf-44b6-8df2-2efa3bf48f66" alt="image" width="200"/>
</p>

- **Sensor de voltaje**: Este módulo se basa en los principios de diseño de un divisor resistivo, puede reducir el voltaje de la conexión del terminal de entrada cinco veces, voltaje de entrada analógica de hasta 5V, entonces el voltaje de entrada del módulo de detección de voltaje no puede ser mayor que 5V × 5 = 25V (3,3 V si se utiliza el sistema, El voltaje de entrada no excede 3.3Vx5 = 16,5 V). Debido a que los chips AVR se utilizan en 10 AD, la resolución de simulación de este módulo es de 0,00489 V (5V / 1023), por lo que el módulo de detección de voltaje detecta que el voltaje mínimo de entrada es 0,00489 V × 5 = 0,02445 V. <br><br>

<p align="center">
<img src="https://github.com/user-attachments/assets/2c65bff1-1a82-42d9-8c63-773507afdd6f" alt="cables dupont" width="200"/>
</p>

- **Cables Du Pont y Conexiones**: El cableado correcto es esencial en el proceso de montaje. El uso de cables Du Pont hace que sea más fácil conectar los diferentes módulos al Arduino. Principalmente se han utilizado cables Macho-Hembra<br> <br>

## Cableado del Robot PIERO
 El cableado del robot es una de las partes más cruciales que demanda mayor concentración. Garantizar la adecuada conexión de las piezas es clave para el correcto funcionamiento del robot. A continuación, se resaltan algunos puntos clave:

- **Conexión de los Motores al Driver L298N**: Los motores se enlazan al controlador a través de las clavijas de salida del motor del L298N. Este controlador también se conecta a los pines de control del Arduino (generalmente pines digitales).Asimismo, es necesario enlazar el módulo de alimentación para asegurar que los motores cuenten con la cantidad adecuada de Esquivando Cenergía.

- **Conexión de Sensores**: Los sensores de ultrasonido son conectados a los pines digitales del Arduino. Configurar adecuadamente los pines de entrada y salida y programar el Arduino de forma eficiente es crucial para la lectura de datos.

- **Baterías y Sistema de Alimentación**: Se conectan las baterías al Arduino y a los motores mediante un sistema de distribución de energía que cuenta con un interruptor y un voltímetro. Esto no solo hace más sencillo encender y apagar al robot, sino que también permite vigilar constantemente el estado de la batería.

- **Sensor de voltaje**: El pin de salida debe de estar conectado a un pin analogico del Arduino.

Una vez entendidas las funciones de cada componente y habiendo estudiado su conexionado nos dispusimos a montarlo por nuestra cuenta sobre un túper de plástico:

<p align="center">
<img src="https://github.com/user-attachments/assets/214a9444-8e65-4567-8313-7f9e135281a2" alt="Foto 1" width="300"/>
</p>
<br><br>

Lo primero fue idear donde colocar cada dispositivo. Los motores y la caster fueron los primeros en añadirse. Para la rueda caster utilizamos tornillos de diámetro 4 mm y para las ruedas motoras, debido a su disposición, elegimos poner bridas que posteriormente se cortarian.

<p align="center">
<img src="https://github.com/user-attachments/assets/4ba2bad3-c811-44bf-ad49-5e47cd3fb5cc" alt="Foto 1.5" width="300"/>
<img src="https://github.com/user-attachments/assets/b4aa51e1-3f78-446d-ae9c-2cfc883ec827" alt="Foto 2" width="300"/>
</p>
<br><br>

Ya con los motores colocados, lo siguiente fue poner la placa Arduino, el portabaterías, el driver y la protoboard donde mejor se pudieran manejar, aun así, en la imagen se puede apreciar que estaban de forma temporal para poder probar distintos lugares y ver cómo se manejaban en estos.

<p align="center">
<img src="https://github.com/user-attachments/assets/44ea9486-413e-4977-b52c-203c5a792e92" alt="Foto 3" width="400"/>
</p>
<br><br>

El siguiente paso fue idear donde sería mejor poner los sensores de ultrasonidos y también ponerlos de forma temporal con alambres.

<p align="center">
<img src="https://github.com/user-attachments/assets/416c5a5b-8d32-471c-8732-158616a87031" alt="Foto 4" width="400"/>
</p>
<br><br>

Y por último, antes de pasar al cableado, fue distribuir y poner los distintos leds que usaríamos. 

<p align="center">
<img src="https://github.com/user-attachments/assets/8c412997-c6ba-48c8-815f-42cee2f8c519" alt="Foto 5" width="400"/>
</p>