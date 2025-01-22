Ya con los fundamentos sobre como usar las interrupciones, Matlab y simulink, empezamos a desarrollar todo el código necesario para lograr la navegación reactiva.
Al principio, lo primero que hicimos fueron las actividades del test de motores, LEDs y  sensores. 
Aunque hicimos algunas tareas para clase y unos cuantos códigos que están en el repositorio, nos centraremos únicamente en los que utilizamos finalmente en nuestro proyecto.

### Estudio de la plataforma robótica móvil PIERO y navegación reactiva básica en Simulink
Habiendo hecho previamente el estudio de la plataforma robótica móvil, hemos realizado un programa básico en el que nuestro PIERO va a girar cada vez que detecte un obstáculo. 

Al principio, se nos pedía una tarea en la que el PIERO evitase paredes sin tener controladores. Para ello había que meterle una velocidad cualquiera y que cuando detectase un obstáculo (una pared o similar), lo esquivase. Para ello hicimos el siguiente programa:
<p align="center">
<img src="https://github.com/user-attachments/assets/26aa7fc0-4800-4e28-b5b8-f4c048beea30" alt="Evita paredes"/>
</p>
<br>
Los subsistemas usados están explicados más adelante.
<br><br>

- Video Evita Paredes

https://github.com/user-attachments/assets/324cfe03-0829-4512-b191-3ab5e9f98cb4

<br>


Hablaremos ahora, de nuestro testTotal, un archivo que junta las librerias necesarias para, no solo hacer que el robot esquive obstaculos, sino para lograr que el robot siga una trayectoria esquivando los obstaculos necesarios. Además, hemos añadido un componente bluetooth para que se pueda controlar el robot desde el movil.
Este test esta compuesto por cinco librerias, cada una de ellas contribuyendo con una funcion vital para el perfecto desempeño del PIERO.

<br><br>


- ### **Programa General del PIERO**

A continuación, explicaremos cada uno de los bloques que conforman nuestro código, todos ellos juntos, logran hacer que el robot tenga un control eficiente de su navegación reactiva, su velocidad y comunicación. 
Para unir estos subbloques y dar una idea general y completa del código, podemos dar la siguiente explicación del flujo: 

1. Entrada de Datos y Configuración:
El modelo comienza con las entradas generales del sistema, que incluyen:
- `Waypoints:` Representan la lista de coordenadas que el robot debe seguir.
- `Umbrales:` Parámetros para evitar colisiones y ajustar el comportamiento en función de la proximidad a obstáculos.
- `Señal de habilitación:` Activa el funcionamiento general del sistema.
Las cuales se pueden introducir o manualmente antes de cargar el código en el PIERO o por bluetooth desde el dispositivo móvil.

2. Bloques Principales:
El modelo está compuesto por varios bloques que trabajan de manera coordinada para cumplir los objetivos de navegación y control del robot:
	- Bluetooth_Total: Procesa la información recibida desde el módulo Bluetooth, permitiendo la comunicación entre el robot y un dispositivo externo. Es responsable de traducir los comandos en datos que el sistema pueda usar, como umbrales, velocidades y waypoints.
	- Trayectoria: Toma como entrada los waypoints, la posición actual del robot y los umbrales, y calcula la trayectoria óptima hacia el siguiente punto. Determina la velocidad y orientación necesarias para que el robot alcance cada waypoint en secuencia.
	- Control_Velocidad: Ajusta la velocidad de las ruedas del robot para que siga las instrucciones definidas por el bloque de trayectoria. Utiliza controladores internos para garantizar que la velocidad sea precisa y adaptada a las necesidades del robot.
	- Odometría: A partir de la velocidad de las ruedas, calcula la posición y orientación actual del robot. Proporciona información clave para el bloque de trayectoria y para cualquier monitoreo del robot.
	- Salida de Motores: Convierte las instrucciones generadas por el bloque de control de velocidad en señales PWM que controlan directamente los motores del robot.

Con todo esto conseguimos que nuestro robot al meterle una trayectoria, la siga y esquive los obstaculos que se le crucen por el camino de la manera más precisa posible. 

<p align="center">
<img src="https://github.com/user-attachments/assets/7f174f3d-8dc0-471f-b393-7529585dd427" alt="Total"/>
</p>
<br><br>



- ### Trayectoria

<p align="center">
<img src="https://github.com/user-attachments/assets/fcb39e4f-f192-4c5e-98fd-d10a6b97cf25" alt="Trayectoria"/>
</p>
<br><br>


El bloque "Trayectoria" se encarga de calcular y supervisar el movimiento del robot entre una serie de puntos de paso o waypoints. 
Su objetivo principal es determinar la velocidad y orientación necesarias para que el robot se dirija al siguiente waypoint en la secuencia, hasta que se alcancen todos ellos. 
Este bloque juega un papel crucial en la navegación del robot, ya que traduce la información sobre la posición actual del robot y los objetivos definidos en una trayectoria eficiente y controlada. Además, los switches sirven para controlar el contador `i` del bloque de código `Matlab Function`, y así poder reiniciar los waypoints.

Para lograr este objetivo, el bloque recibe las siguientes entradas:

- `Waypoints`: Una matriz donde cada fila representa las coordenadas(x,y) de un waypoint al que el robot debe dirigirse.
- `Umbral_Trajectoria`: Una distancia umbral que determina cuándo el robot se considera lo suficientemente cerca de un waypoint para avanzar al siguiente.
- `Pose`: La posición actual del robot, especificada en un vector [x,y].
- `V_in`: La velocidad de entrada actual del robot.
- `i_act`: El índice del waypoint actual que está siguiendo el robot.

Con esta información, el bloque calcula y actualiza las siguientes salidas:

- `V_out`: La velocidad del robot después de procesar la trayectoria.
- `o`: La orientación del robot, calculada para dirigirse al siguiente waypoint.
- `i_prox`: El índice actualizado del siguiente waypoint al que debe dirigirse el robot.

El funcionamiento interno del bloque toma como punto de partida la posición actual del robot (`Pose`) y el siguiente waypoint en la lista (`Waypoints[iprox]`). 
Primero, se calcula la distancia entre ambas posiciones mediante la fórmula euclidiana d = √((x_2 - x_1)^2 + (y_2 - y_1)^2). 
Con esta distancia, se evalúa si el robot se encuentra lo suficientemente cerca del waypoint (es decir, si está dentro del umbral definido por `Umbral_Trajectoria`). 
Si la distancia supera el umbral, el bloque calcula la orientación necesaria para que el robot avance hacia el waypoint y ajusta la velocidad de salida (`Vout`) en función de la velocidad de entrada (`Vin`). 

Cuando el robot alcanza el waypoint (distancia menor o igual al umbral), el índice del waypoint actual (`iprox`) se actualiza para dirigir al robot hacia el siguiente objetivo en la lista. 
Si no quedan más waypoints por alcanzar, el bloque detiene el movimiento del robot, asignando cero a la velocidad y la orientación.
Dentro del bloque, el cálculo de las transformaciones de las entradas a las salidas se realiza principalmente a través de una función MATLAB. 
Esta función implementa la lógica de navegación en varios pasos clave. Primero, se evalúa si aún quedan waypoints disponibles en la lista. 
Luego, utiliza la posición actual del robot y las coordenadas del siguiente waypoint para calcular la distancia entre ambos mediante la fórmula euclidiana. 
Basándose en esta distancia, la función determina si el robot debe continuar avanzando hacia el waypoint actual o si debe pasar al siguiente. 
Además, calcula la orientación requerida mediante la función `atan2`, que asegura un ángulo correcto entre las posiciones del robot y el waypoint. 
Finalmente, actualiza las salidas `Vout` y `o` para controlar el movimiento del robot, y ajusta `iprox` para garantizar que el robot siga avanzando correctamente por la trayectoria definida. 
Si no quedan más waypoints, la función garantiza que el robot se detenga, asignando cero a la velocidad y la orientación.

La función que hemos implementado es la siguiente:
<br>
<pre>
<code>
function [v_out,o,i_prox] = fcn(umbral_waypoint,waypoints,v_in,pose,i_act)

i_prox = i_act + 1;

x_pose = pose(1);
y_pose = pose(2);

% Si sigue habiendo waypoints -> Se mueve
if(size(waypoints,1) >= i_prox)
    x_waypoint = waypoints(i_prox,1);
    y_waypoint = waypoints(i_prox,2);
    
    dist = sqrt((x_waypoint-x_pose)^2+(y_waypoint-y_pose)^2);
   
    % Como atan2 da un ángulo entre pi y -pi, cuando el robot va hacia
    % atrás en x, hay problemas. Por eso todo esto.
    o = atan2(y_waypoint-y_pose,x_waypoint-x_pose);

    if (i_prox == 1 && x_waypoint < 0 && y_waypoint == 0)
        o_aux = -sign(o)*(2*pi+o);
        if(abs(o_aux-pose(3)) > pi/4)
            o = pi;
            v_out = 0;
        else
            o = o_aux;
            v_out = v_in;
        end
    else
        if (x_waypoint < waypoints(i_prox-1,1) && y_waypoint == waypoints(i_prox-1,2))
            o_aux = -sign(o)*(2*pi+o);
            if(abs(o_aux-pose(3)) > pi/4)
                o = pi;
                v_out = 0;
            else
                o = o_aux;
                v_out = v_in;
            end
        else
            v_out = v_in;
        end
    end

    % Si está lejos de waypoint -> Sigue yendo al mismo waypoint
    if (dist > umbral_waypoint)
       i_prox = i_prox - 1;
    end
    

% Si ya no hay mas waypoints -> se para el robot.
else
    v_out = 0;
    o = pose(3);
    i_prox = i_act;

end
</code>
</pre>

Para este bloque hemos calculado los valores del PID de la siguiente manera:
<p align="center">
<img src="https://github.com/user-attachments/assets/8a34d013-3cb8-402a-a59d-856227c1a4f4" alt="Cálcuo del PID de trayectoria"/>
</p>
<br><br>

Con el bloque de la odometría me da el ángulo que tiene el robot actualmente. Con esto, calculamos el error del ángulo. Con esto se calculan los valores del PID. Los subsistemas que se han implementado para estos están explicados en los siguientes apartados.

- Valores del PID
<p align="center">
<img src="https://github.com/user-attachments/assets/e5735ddd-83e2-46e7-a48a-7131c4b88731" alt="Valores del PID de trayectoria"/>
</p>
<br><br>



- ### Sistema Anticolisión

<p align="center">
<img src="https://github.com/user-attachments/assets/f77578b1-c9d7-4267-97ab-9dea3658d104" alt="sistema anticolisión"/>
</p>
<br>

El bloque "Sistema_Anticolision" es una parte clave del sistema de navegación del robot. 
Su propósito es garantizar que el robot pueda moverse de forma segura, reaccionando rápidamente a posibles colisiones o caídas. 
Este bloque ajusta la velocidad y la orientación del robot en tiempo real, basándose en los datos de los sensores y en ciertos umbrales predefinidos que indican riesgos.

Para cumplir este objetivo, el bloque "Sistema_Anticolision" recibe las siguientes entradas:

- `Velocidad`: La velocidad lineal actual del robot, que puede modificarse en función de las condiciones detectadas.
- `UmbralFrontal`: Distancia mínima al frente que, si se supera, se considera que hay riesgo de colisión frontal.
- `UmbralLateral`: Distancia mínima a los lados que, si se supera, indica riesgo de colisión lateral.
- `UmbralCaida`: Distancia mínima hacia abajo que, si se supera, identifica un posible riesgo de caída.

Con esta información, el bloque genera las siguientes salidas:

- `V (Velocidad Lineal)`: La velocidad lineal ajustada del robot tras procesar las condiciones de riesgo.
- `W (Velocidad Angular)`: La velocidad angular ajustada para modificar la orientación del robot y evitar colisiones o caídas.

El bloque "Sistema_Anticolision" está formado por varios subbloques que trabajan juntos para analizar las condiciones del entorno y tomar las decisiones necesarias:
<br>

#### Subbloque "Bits_Colision"
Este subbloque toma los datos de los sensores y los compara con los valores de los umbrales establecidos (`UmbralFrontal`,`UmbralLateral`,`UmbralCaida`). 
Básicamente, convierte las lecturas continuas de los sensores en señales binarias (0 o 1) que indican la presencia o ausencia de riesgo. Por ejemplo:

- Un valor `1` en `Collision Frontal` indica que la distancia medida por el sensor frontal es menor o igual al `UmbralFrontal`, es decir, hay un riesgo de colisión frontal.
- Un valor `0` indica que no hay riesgo de colisión en esa dirección.

De esta forma, las señales binarias son un resumen claro y directo del estado del entorno, lo que facilita la toma de decisiones en los siguientes subbloques.
<br>


- Imagen del subsistema bits_colisión
<p align="center">
<img src="https://github.com/user-attachments/assets/761fba19-e890-4d3d-b7a0-848b261fa46b" alt="bits_colisión"/>
</p>
<br>
 
- Valores del sensor de abajo
<p align="center">
<img src="https://github.com/user-attachments/assets/7618ce32-6dec-42e5-849b-a1515a1591f7" alt="sensor abajo"/>
</p>
<br>

- Valores del sensor del centro
<p align="center">
<img src="https://github.com/user-attachments/assets/6394a75c-1e23-45c7-b830-9a3face75334" alt="sensor centro"/>
</p>
<br>


- Valores del sensor de la izquierda
<p align="center">
<img src="https://github.com/user-attachments/assets/391790c7-32d1-43ce-87e9-9e14abc43831" alt="sensor izq"/>
</p>
<br>


- Valores del sensor de la derecha
<p align="center">
<img src="https://github.com/user-attachments/assets/10fa137d-06d8-4051-b5f3-3fee55c055b0" alt="sensor derecha"/>
</p>
<br>



#### Subbloque "ME_Colision"
El subbloque "ME_Colision" utiliza un diagrama de estados implementado con la herramienta Stateflow para traducir las señales binarias de "Bits_Colision" en acciones concretas. 
Este diagrama define una serie de estados y transiciones que controlan cómo el robot responde ante riesgos detectados:

- Si se detecta un obstáculo frontal, el robot puede girar a la izquierda o derecha, o incluso retroceder, dependiendo de la lectura de los otros sensores.
- Si se detecta riesgo de caída, el robot detiene su movimiento y ejecuta maniobras de recuperación.

Por ejemplo, un estado como `GiroIzquierda` se activa si hay un obstáculo frontal y lateral derecho, y el diagrama lo acompaña de las velocidades lineal y angular necesarias para ejecutar el giro. 
Las transiciones entre estados se activan según condiciones específicas, como `Choque==1` o `Caida==1`.
 <br><br>

- Imagen de ME_Colisión
<p align="center">
<img src="https://github.com/user-attachments/assets/304307d1-9e5a-485a-b50c-e32a8e6298ad" alt="ME_Colision"/>
</p>
<br> 

- Imagen de la máquina de estados usada en ME_Colisión
<p align="center">
<img src="https://github.com/user-attachments/assets/4e6e9006-6ea0-49c5-941a-12ad965471c0" alt="Máquina de estados"/>
</p>
<br>
 
#### Subbloque "Leds_Colision"
El subbloque "Leds_Colision" es el encargado de gestionar los LEDs RGB del robot para proporcionar una señal visual del estado actual. 
Los pines 40, 38 y 42 del Arduino están conectados a los colores rojo (R), verde (G) y azul (B) del LED respectivamente, y están configurados en cortocircuito para operar como un único LED RGB. 

Este diseño permite que el sistema informe visualmente sobre posibles riesgos o eventos importantes en tiempo real, lo que resulta útil tanto para la supervisión externa durante pruebas como para mejorar la interacción con el entorno.

- Imagen del subsistema de Leds_colisión
<p align="center">
<img src="https://github.com/user-attachments/assets/a09d3e12-b407-4941-ac93-1200eea05755" alt="leds colisión"/>
</p>
<br><br>



- ### Control Velocidad
<p align="center">
<img src="https://github.com/user-attachments/assets/332f9b1f-0377-4b8e-83ab-5a0514e5e184" alt="controlvelocidad"/>
</p>
<br><br>

El bloque Control_Velocidad se encarga de calcular y ajustar las velocidades necesarias para que el robot pueda moverse correctamente. 
Para ello, utiliza como entradas la velocidad lineal (`V`), la velocidad angular (`W`) y la distancia entre las ruedas (`L`). 
Este bloque está formado por dos partes principales: "Vel_Ruedas", que calcula la velocidad de cada rueda (izquierda y derecha), y "Controlador_BC", que ajusta estas velocidades usando un controlador PID y envía las señales necesarias para que los motores funcionen correctamente.

Dentro del Controlador_BC, también se encuentra el modelo del robot, que conecta los motores y los sensores (encoders) para medir la distancia recorrida. 
Esto permite que el sistema sea preciso y funcione bien en todo momento.
<br>

#### Vel_Ruedas
<p align="center">
<img src="https://github.com/user-attachments/assets/52e15257-3b69-464b-97cf-9a70be4245e2" alt="vel_ruedas"/>
</p>
<br><br>

El subbloque Vel_Ruedas es el encargado de calcular las velocidades individuales de las ruedas izquierda (`V_Left`) y derecha (`V_Right`) a partir de los datos de entrada: la velocidad lineal del robot (`V`), la velocidad angular (`W`), y la distancia entre ruedas (`L`). 
Este cálculo se realiza mediante las siguientes fórmulas, basadas en el modelo cinemático diferencial del robot:

- `V_{Left} = V − (W⋅L)/2`
- `V_{Right} = V + (W⋅L)/2`
  
La lógica del subbloque toma `V` como base para ambas ruedas y luego ajusta cada una según la velocidad angular y la distancia entre las ruedas. 
Este cálculo permite que el robot pueda girar y avanzar de manera precisa.

El resultado de este subbloque son las velocidades independientes para cada rueda, que se envían al siguiente subbloque para ser ajustadas y ejecutadas.
<br>

#### Sistema_Controlado_BC
<p align="center">
<img src="https://github.com/user-attachments/assets/79d956dd-f410-413b-ab20-bdd2efe35353" alt="sistema_controlado_bc"/>
</p>
<br><br>

El subbloque "Controlador_BC" ajusta las velocidades calculadas en "Vel_Ruedas" mediante un controlador PID, asegurando que el robot alcance la velocidad deseada de forma estable y precisa. 
Este ajuste se realiza generando señales PWM (modulación por ancho de pulso) que controlan la potencia de los motores. Dentro de este subbloque encontramos:

1. Mi_Piero: Este bloque modela el comportamiento físico del robot, simulando cómo los motores convierten las señales PWM en movimiento.

<br><br>
<p align="center">
<img src="https://github.com/user-attachments/assets/93ac99c6-aad3-45e9-9591-f185a8016126" alt="mi_piero"/>
</p>
<br><br>

Contiene:

- FTs_Piero: Modela la dinámica de los motores a través de funciones de transferencia específicas para cada rueda (izquierda y derecha), transformando las señales PWM en velocidades lineales simuladas.

<br><br>
<p align="center">
<img src="https://github.com/user-attachments/assets/cbc139ae-8208-4918-8155-76db8e06dbbd" alt="fts_piero"/>
</p>
<p align="center">
<img src="https://github.com/user-attachments/assets/ae64e15a-49c5-4d2e-826a-da14c3b799ce" alt="fts_1"/>
</p>
<p align="center">
<img src="https://github.com/user-attachments/assets/f143e531-3e32-47d7-babd-c3256eab2da3" alt="fts_2"/>
</p>
<br><br>

Para implementar un controlador PID en nuestro sistema, primero es necesario determinar su función de transferencia, que en este caso relaciona la entrada (PWM) con la salida (velocidad en m/s). Para ello, utilizamos el sistema "Obtener_Valores_PieroHW", el cual nos permite introducir un valor PWM y obtener la velocidad resultante del robot. Esto se realiza midiendo la respuesta del sistema ante un "step" de PWM.

El programa Obtener_Valores_PieroHW tiene la siguiente estructura:
<p align="center">
<img src="https://github.com/user-attachments/assets/6351e610-8ffe-4bbc-bd81-8a7fa06248c1" alt="Obtener valores piero"/>
</p>
<br>
El bloque Mi_Piero se ha explicado anteriormente. Con esto obtenemos la siguiente gráfica que nos va a permitir obtener los valores que introducimos en la aplicación System Identification. Con esto vamos a poder estimar la función de transferencia.

<p align="center">
<img src="https://github.com/user-attachments/assets/7c8b5226-c0e3-4f2c-9014-e5f1bf726345" alt="PID ruedas"/>
</p>

Con los datos obtenidos, empleamos la herramienta "System Identification" de Simulink, que nos permite estimar una función de transferencia ajustada a las características del sistema. Esta herramienta ofrece la flexibilidad de configurar el número de ceros y polos que deseamos en la función de transferencia, lo que nos permite encontrar el modelo más adecuado.

<p align="center">
<img src="https://github.com/user-attachments/assets/8daae83f-ae52-4f56-a1c1-1a28d3cf7ed4" alt="Datos rueda izquierda"/>
</p>

Hemos hecho lo mismo para la rueda derecha
<p align="center">
<img src="https://github.com/user-attachments/assets/bcd9a043-cf7d-402f-870c-f93bb0c63c10" alt="Datos rueda derecha"/>
</p>

A continuación, se ha comprobado que los datos recogidos por la simulación son válidos. El porcentaje que se puede ver a la derecha de cada imagen, indica cuánto se asemeja nuestra función de transferencia estimada a la señal real.

- Para la rueda izquierda
<p align="center">
<img src="https://github.com/user-attachments/assets/5193e564-6549-4f7f-adeb-00210c24822d" alt="Izquierda general"/>
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/636cf2f3-1156-44f4-af27-c64eeed3ba84" alt="izq1"/>
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/91d07eb5-07b9-45be-9554-0777e71d4ef7" alt="izq2"/>
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/396e2887-426c-4365-91bd-0bad76a05235" alt="izq3"/>
</p>


- Para la rueda derecha
<p align="center">
<img src="https://github.com/user-attachments/assets/ce42ad95-de1d-4796-81ec-d4bd381d61ae" alt="Derecha general"/>
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/77b6ae9a-dd41-42fa-ad33-8a943af7a7c3" alt="dcha1"/>
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/c963a187-31b5-4987-ae6a-acd356be5251" alt="dcha2"/>
</p>


Tras evaluar diversas opciones, seleccionamos la función de transferencia que tiene 2 polos y 0 ceros (denominada como la 20). Aunque el modelo con un cero (la función 21) ofrece una aproximación más precisa, añadir ceros a la función de transferencia complica el diseño del controlador PID, por lo que optamos por la simplicidad y eficiencia del modelo con solo polos. De esta forma, garantizamos que el controlador sea robusto y funcional sin incrementar innecesariamente su complejidad.

- PierroHW: Conecta las señales de control con el hardware del robot.
	- Salida_Motores: Genera las señales PWM para los motores, incluyendo las señales de habilitación necesarias.
	- Encoder_A_Metros: Convierte las señales de los encoders en distancias recorridas, permitiendo la retroalimentación del sistema.

<p align="center">
<img src="https://github.com/user-attachments/assets/e0f70521-8737-4f7e-b294-cb888c061ad6" alt="piero_hw"/>
</p>
<br><br>

- Imagen del subsistema Salida_Motores
<p align="center">
<img src="https://github.com/user-attachments/assets/76bf46f0-c8a8-49a8-9baa-34c875345446" alt="salida_motores"/>
</p>
<br><br>

- Imagen del subsistema Encoder_A_Metros
<p align="center">
<img src="https://github.com/user-attachments/assets/46e6a71c-0b26-4722-b741-fca9d173413c" alt="encoders_a_metros"/>
</p>
<p align="center">
<img src="https://github.com/user-attachments/assets/718c003e-a9bc-45c7-b65c-64641eb68939" alt="izq1"/>
</p>
<p align="center">
<img src="https://github.com/user-attachments/assets/64c819f1-4da0-4c77-9f29-5994b5e83027" alt="drch1"/>
</p>
<br><br>


Para determinar las ganancias, comenzamos girando manualmente una de las ruedas del robot una vuelta completa y registramos el número de pulsos mostrados en el display del encoder. Posteriormente, aplicamos la fórmula para calcular la ganancia:

`Ganancia = 2*pi*r/Pulsos_una_vuelta`

Donde 𝑟 es el radio de la rueda, y Pulsos_una_vuelta representa el número de pulsos que se generan al completar una vuelta completa de la rueda.

Repetimos este procedimiento para ambas ruedas, asegurándonos de dar una vuelta exacta en cada caso. Los pulsos generados por cada rueda se visualizan mediante un display configurado en Simulink. Sin embargo, durante el proceso observamos que uno de los encoders siempre registraba más pulsos que el otro al realizar una vuelta completa. Esto podría deberse a diferencias en la calibración de los encoders o variaciones en el hardware.

Finalmente, utilizamos los valores obtenidos para cada rueda para ajustar sus ganancias respectivas, asegurando que ambas entreguen lecturas consistentes y precisas durante el funcionamiento del robot.

2. PID: Antes de explicar este bloque, vamos a comentar cómo hicimos un control en bucle abierto para comprobar que si le metíamos una velocidad al robot, nos devuelve la velocidad que queremos. Nuestro sistema de bucle abierto es el siguiente:
<p align="center">
<img src="https://github.com/user-attachments/assets/b3a89b8a-42c8-447a-a9b0-972b65ee556e" alt="bucle abierto"/>
</p>
Este sistema está formado por el sistema Controlador_BA que tiene la siguiente estructura:
<p align="center">
<img src="https://github.com/user-attachments/assets/b2080bfc-9c6a-465d-8ae4-8410763f9510" alt="Controlador BA"/>
</p>

Para obtener los valores de las LUTs, usando el sistema Obtener_Valores_PieroHW:
<p align="center">
<img src="https://github.com/user-attachments/assets/6351e610-8ffe-4bbc-bd81-8a7fa06248c1" alt="Obtener valores piero"/>
</p>
<br>

Obtenemos la siguiente gráfica:
<p align="center">
<img src="https://github.com/user-attachments/assets/45bf1eb8-9bb5-4a32-b557-e9bb47aaa91c" alt="grafica valores luts ba"/>
</p>
<br>

Estos son los valores que les introducimos a las LUTs.

 - LUT BA Izq:
<p align="center">
<img src="https://github.com/user-attachments/assets/7b98f021-166a-472b-92c7-8d467a1ecb8a" alt="LUT Izq"/>
</p>
<br>


 - LUT BA Der:
<p align="center">
<img src="https://github.com/user-attachments/assets/e605a0e5-ee38-4836-a81b-add9ab8f6c41" alt="LUT der"/>
</p>
<br>

El subsistema Mi_piero está explicado anteriormente. Sin embargo, queremos que nuestro controlador esté en bucle cerrado para que compruebe constantemente el error de la velocidad de salida. Por lo que realizamos un control en bucle cerrado que vamos a explicar a continuación.

Este componente contiene dos controladores PID, uno para la rueda izquierda y otro para la derecha. 
Cada PID compara la velocidad deseada con la velocidad actual, calculando la diferencia (error) y ajustando la señal PWM para reducir este error. Los parámetros de cada uno de los PIDs se han obtenido mediante la aplicación PID Tuner.


- Imagen del subsistema PID
<p align="center">
<img src="https://github.com/user-attachments/assets/bc11a483-7c34-4821-af95-e5b2cd9b5bc4" alt="pid"/>
</p>
<br><br>


- Parametros PID izquierdo
<p align="center">
<img src="https://github.com/user-attachments/assets/9a63c468-1974-4348-99dc-609c869bd753" alt="Valores Pid izquierdo"/>
</p>

- Parametros PID derecho
<p align="center">
<img src="https://github.com/user-attachments/assets/fdfce343-f082-4cfe-a0e5-a7951d9e5903" alt="Valores Pid derecho"/>
</p>

Ambos tienen los mismo Tiempo de Establecimiento y el mismo overshoot y ambos tienen saturación (no pueden pasar de +- 255 de señal pwm).
<p align="center">
<img src="https://github.com/user-attachments/assets/3987e823-41be-4d00-ac03-84a97be4e074" alt="Valores Pid comunes"/>
</p>



- Comprobación del controlador
El primer video muestra como reacciona el sistema ante esfuerzos cortos, es decir, aplicar resistencias durante corto tiempo a las ruedas.

https://github.com/user-attachments/assets/9ddf1e7d-75d3-40ea-9754-cb8f7adaa74a

Al haber un delay entre el scope y los estímulos que le proporcionamos, los videos son muy largos. Se verá que primero va el estímulo y pasado un rato, se ve cómo se modifica el valor en pantalla.
<br><br>

El segundo video muestra como se le aplica un esfuerzo durante un largo periodo de tiempo a cada rueda para ver cómo se estabiliza la velocidad (es la ventana de abajo del scope)

https://github.com/user-attachments/assets/82c5fba7-cbe7-4960-9b40-68a3af7f7ea3

<br><br> 



- ### Odometría

<p align="center">
<img src="https://github.com/user-attachments/assets/3abe216b-caa6-47e4-a551-c13360d67bee" alt="Odometria"/>
</p>
<br>


El bloque "Odometría" es el encargado de estimar la posición y orientación del robot en el espacio global mientras éste se desplaza. 
Su objetivo principal es calcular las coordenadas globales (`x`,`y`) y la orientación (`o`) del robot basándose en su velocidad y orientación actuales. 
Este bloque es realmente necesario si queremos que el PIERO siga la trayectoria de la forma más precisa posible.

Para lograr esto, el bloque recibe las siguientes entradas:

- `m/s_control`: Un vector que contiene la velocidad de cada rueda, calculadas en el bloque anterior (Control_Velocidad).
- `L`: La distancia entre las ruedas izquierda y derecha del robot, necesaria para los cálculos cinemáticos.

Con esta información, el bloque genera las siguientes salidas:

- `x, y`: Las coordenadas globales del robot en el plano.
- `o`: La orientación del robot en radianes, relativa al sistema global de coordenadas.

El funcionamiento interno del bloque se basa en el modelo cinemático del robot. 
En primer lugar, las velocidades lineales y angulares se utilizan para calcular las velocidades globales (`Vx`, `Vy`, `W`) mediante transformaciones trigonométricas que tienen en cuenta la orientación actual del robot (`o`).
Estas velocidades globales se integran a lo largo del tiempo para actualizar la posición y orientación global del robot:

1. Cálculo de las velocidades globales: Se realiza una conversión de las velocidades locales a velocidades globales utilizando funciones trigonométricas (`cos` y `sin`).
2. Integración de las velocidades: Las velocidades globales se integran para calcular los incrementos en las coordenadas `x` e `y`, así como los cambios en la orientación `o`.
3. Actualización de las coordenadas globales: Los valores calculados se suman a la posición previa para obtener la nueva posición global.


Dentro del bloque, para facilitar el diseño y la comprensión se encuentra el subbloque MCD (Modelo Cinemático Directo). Este subbloque realiza la transformación de velocidades locales a globales utilizando las entradas `m/s_control` y `L`.

<p align="center">
<img src="https://github.com/user-attachments/assets/46b40aaf-f952-4433-84b5-6cd17f9375d9" alt="Subsistema MCD"/>
</p>
<br>

Finalmente, el bloque incluye una representación visual mediante un gráfico XY Graph, que muestra en tiempo real la trayectoria del robot en el plano. Esto permite monitorear y analizar el movimiento del robot de manera intuitiva.


<br><br>

- ### Bluetooth Total

<p align="center">
<img src="https://github.com/user-attachments/assets/f4492c12-9535-497f-a473-1a2bda156d87" alt="Bluetooth"/>
</p>
<br>

El bloque Bluetooth_Total es el encargado de gestionar la comunicación entre el robot y un dispositivo externo mediante Bluetooth. Es la funcionalidad adicional que le hemos metido a la idea base del PIERO. 
Su objetivo principal es procesar la información recibida a través del canal Bluetooth y traducirla en los parámetros de control que se utilizan en todo el proyecto, como umbrales, velocidades y waypoints. 

Para lograr este objetivo, el bloque recibe las siguientes entradas:

- `Entradas de datos Bluetooth`: Señales digitales representadas por valores binarios provenientes del módulo Bluetooth.
- `Señal de habilitación (Enable)`: Un indicador que activa o desactiva el procesamiento del bloque.

Con esta información, el bloque calcula y actualiza las siguientes salidas:

- `Umbral_Lateral, Umbral_Frontal, Umbral_Abajo y Umbral_Trajectoria`: Parámetros ajustables que definen las distancias críticas para evitar colisiones y guiar el movimiento.
- `V y W`: Velocidades lineales y angulares para el control dinámico del robot.
- `Waypoints`: Lista de puntos de paso que el robot debe seguir en su trayectoria.
- `Movimiento trayectoria`: Señales específicas que modifican otros aspectos del comportamiento del robot.

Dentro del bloque Bluetooth_Total, la información se organiza y procesa en 4 subbloques principales. 
El flujo de datos sigue un orden lógico que comienza de la siguiente manera:
- Bluetooth_Datos sirve como nodo principal para la recepción y distribución de los datos. Todas las señales entrantes primero pasan por este subbloque, que valida y organiza la información.

<p align="center">
<img src="https://github.com/user-attachments/assets/b1abfa28-ac8b-4000-a97f-a2279ed81477" alt="Bluetooth_Datos"/>
</p>
<br>

- Desde Bluetooth_Datos los datos se dirigen a los otros tres subbloques según las funciones específicas:
  
  - Bluetooth_Umbrales recibe las señales relacionadas con distancias y parámetros críticos. Este subbloque calcula los umbrales dinámicos que el robot utilizará para decisiones de navegación y seguridad. Convierte las entradas digitales en valores escalados y los asigna a las salidas correspondientes (`Umbral_Lateral`, `Umbral_Frontal`, `Umbral_Abajo` y `Umbral_Trajectoria`).
  - Bluetooth_Velocidad se conecta para procesar los comandos de movimiento. A partir de los datos recibidos de Bluetooth_Datos traduce las señales digitales en parámetros de velocidad lineal (`V`) y angular (`W`) que el robot utilizará para desplazarse.
  - Bluetooth_Trayectoria toma los datos correspondientes a los waypoints para generar la lista de puntos de paso que definirán la trayectoria que el robot debe seguir. La salida principal de este subbloque es la lista Waypoints que se utiliza en la navegación.

- Imagen del subsistema Bluetooth_Umbrales
<p align="center">
<img src="https://github.com/user-attachments/assets/97076b39-13b7-489a-9179-dc36c596ccbc" alt="Bluetooth_Umbrales"/>
</p>
<br>

- Imagen del subsistema Bluetooth_Velocidad
<p align="center">
<img src="https://github.com/user-attachments/assets/7da28d94-a1f9-45b9-8cc4-cee7aa62291e" alt="Bluetooth_Velocidad"/>
</p>
<br>

- Imagen del subsistema Bluetooth_Velocidad
<p align="center">
<img src="https://github.com/user-attachments/assets/5c25076d-87e0-4c56-b6d3-7564b4b26da7" alt="Bluetooth_Trayectoria"/>
</p>
<br>

- Imagen de la aplicación
<p align="center">
<img src="https://github.com/user-attachments/assets/0f0c3ffa-6066-4b4d-944e-84e5c5d8d642" alt="comandos" width="400"/>
</p>

Para la comunicación Bluetooth del robot PIERO, hemos utilizado el módulo HM-10, que utiliza  Bluetooth 4.0, conectado a través de la aplicación nRF Connect en un dispositivo Android. Esta configuración permite enviar y recibir comandos en forma de bytes desde el móvil, los cuales son procesados en el entorno de Simulink mediante el bloque Serial Receive. Existen tres tipos principales de comandos:

- `FFFF` para establecer comandos de velocidad.
- `FFAA` para definir trayectorias enviando cuatro bytes que representan las coordenadas de los puntos de la trayectoria (por ejemplo, `x=1` y `y=0` es 98, 94 es `x=1` y `y=-4`, ya que si `x=0` y `y=0`, es 88).
- `AAFF` para modificar los umbrales del robot en tiempo real.
  
El sistema incluye funcionalidades avanzadas como la reinicialización de la posición y ángulo del robot al inicio de cada nueva trayectoria, facilitando la programación de múltiples trayectorias consecutivas sin perder el punto de referencia. Esta implementación no solo optimiza la navegación reactiva del robot, sino que también permite ajustes dinámicos a través del móvil, haciendo que el sistema sea altamente interactivo y adaptable.

https://github.com/user-attachments/assets/5f756aeb-399f-415a-8cfe-dfe6288214d1

https://github.com/user-attachments/assets/7abba03a-3ade-438d-89d5-c365054659f7


