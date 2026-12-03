Lista de parches para el otro agente. No agrega cifras, precios ni veredictos que el texto no tenga. Si el reemplazo dice PENDIENTE, se deja esa marca y no se completa con un número.

Orden de lectura usado: resumen y preámbulo, portada, presentación, introducción teórica, análisis técnico, mercado, prototipo, simulador, pruebas, conclusiones, anexo.

# memorianueva.tex

## 1. Metadatos de plantilla

Problema: el PDF sigue identificado como una maestría de ejemplo y las palabras clave nombran Internet de las cosas, tema que el cuerpo no desarrolla.

Texto actual:

```latex
\hypersetup{
    pdftitle={Título del Documento},
    pdfauthor={Autor del Documento},
    pdfkeywords={Sistemas Embebidos, Internet de las Cosas, Inteligencia Artificial},
```

```latex
\newcommand{\degreename}{Maestría en Ciencias} % Cambia según tu título
\newcommand{\univname}{Universidad Nacional de Ejemplo} % Cambia según tu universidad
```

```latex
\posgrado{Carrera / Maestría}
\keywords{Sistemas Embebidos, Internet de las Cosas, Inteligencia Artificial}
```

Reemplazo:

```latex
\hypersetup{
    pdftitle={Integración de Técnicas de Visión Computacional y Aprendizaje Automático en un Robot Militar para la Identificación y Eliminación Eficiente de Objetivos},
    pdfauthor={Lucas Martín Gaggino, Tomás Jesús Contessi},
    pdfkeywords={Sistemas embebidos, visión computacional, robótica},
```

```latex
\newcommand{\degreename}{Trabajo Profesional de Ingeniería Electrónica}
\newcommand{\univname}{Universidad de Buenos Aires}
```

```latex
\posgrado{Trabajo Profesional de Ingeniería Electrónica}
\keywords{Sistemas embebidos, visión computacional, robótica}
```

## 2. Resumen que promete lo que las pruebas no cierran

Problema: el resumen afirma navegación autónoma con alta precisión, neutralización eficaz y una descripción completa. La planificación no cumple tiempo ni varianza de curvatura, el retorno de la máquina de estados no cumple, la grilla completa de mapeo no cumple el IoU, la velocidad en plano no cumple, el blanco en movimiento no se midió y las conclusiones están vacías. El prototipo dispara con una marcadora de airsoft, no con armamento.

Texto actual: los dos párrafos del entorno `abstract`.

Reemplazo:

```latex
Este trabajo profesional presenta una prueba de concepto de un robot terrestre que detecta vehículos aéreos no tripulados y apunta un efector de baja energía. El detector es un YOLO26s ajustado sobre fotografías reales de aves, drones, cometas y aviones. La navegación, el mapeo y la localización se ensayan en un entorno de Unreal Engine 5 y, en el caso de la máquina de estados, en una simulación sobre el mismo mapa. El prototipo físico, con chasis impreso y marcadora neumática, se usa para medir movilidad, velocidad, cinemática de la torreta, seguimiento y disparo sobre un blanco fijo.

Los ensayos no cierran todos los criterios. La localización simulada y la detección sobre video cumplen los umbrales informados. La planificación no cumple el tiempo de recorrido ni la varianza de curvatura. El mapeo no cumple la intersección sobre unión de la grilla completa. La máquina de estados no cumple el tiempo de retorno a la navegación. En el prototipo, el crucero medido queda por debajo de los $3\ \text{km/h}$ de diseño y el disparo en movimiento no se midió. La memoria documenta ese alcance y deja explícitos los huecos.
```

# portada.tex

## 3. Tilde del segundo autor

Problema: el nombre queda «Tomas».

Texto actual: `\small{Tomas Jesús Contessi}`

Reemplazo: `\small{Tomás Jesús Contessi}`

# Chapters/presentacion/areas.tex

## 4. Telemetría dada por hecha

Problema: la interfaz dice que la telemetría no se implementó. Esta frase la trata como trabajo realizado.

Texto actual:

```latex
A su vez, la comunicación entre los módulos del sistema y la telemetría requirieron conocimientos de telecomunicaciones.
```

Reemplazo:

```latex
A su vez, el enlace serie entre la computadora y el microcontrolador requirió conocimientos de telecomunicaciones. La telemetría quedó prevista en el protocolo y no se adquirió en el prototipo.
```

# Chapters/alcance_y_objetivos/objetivos_generales.tex

## 5. PID sin definición, y un objetivo que el texto no sostiene

Problema: PID aparece aquí por primera vez, antes de la expansión del capítulo teórico. El tercer ítem afirma que el robot queda preparado para el campo de batalla. El verbo «Combina» no sigue el infinitivo de la lista.

Texto actual: el ítem que empieza con «Construir un prototipo físico del robot militar» y el ítem que empieza con «Integrar simulación virtual».

Reemplazo del tramo de los PID, dentro del segundo ítem:

```latex
así como las calibraciones iniciales de los controladores proporcional-integral-derivativo (PID) de seguimiento y de los instrumentos de navegación
```

Reemplazo del tercer ítem completo:

```latex
    \item Integrar simulación virtual con validación física: Combinar los ensayos virtuales con los del prototipo para registrar qué criterios se cumplen y cuáles no. El resultado de esa comparación es el alcance de la prueba de concepto, no una calificación del sistema para el campo de batalla.
```

## 6. El cuarto objetivo no describe un proceso de producción

Problema: el ítem pide un proceso productivo. El capítulo técnico estima masa y pares de un modelo de metal; no describe etapas de fabricación en serie.

Texto actual: el ítem que empieza con «Describir un proceso de producción para un prototipo productivo».

Reemplazo:

```latex
    \item Estimar un modelo productivo a partir de la prueba de concepto: Fijar las hipótesis de masa, par y velocidad que el prototipo impreso no alcanza, y separar esas hipótesis de las mediciones. No incluye un proceso de fabricación en serie.
```

# Chapters/alcance_y_objetivos/objetivos_particulares.tex

## 7. LiDAR sin expansión, y un objetivo de disparo que las pruebas no cubren

Problema: LiDAR aparece aquí por primera vez. El último ítem da por verificada la neutralización de blancos en movimiento de $45 \times 45\ \text{cm}$ a $20\ \text{m}$. El disparo informado es un blanco de papel fijo a $10\ \text{m}$; la tasa en movimiento está en «No medido». Los archivos de seguimiento múltiple no entran al documento.

Texto actual, en el ítem de pruebas simuladas:

```latex
el desempeño de la navegación autónoma (localización global, mapeo con LiDAR simulado y planificación de trayectorias)
```

Reemplazo:

```latex
el desempeño de la navegación autónoma (localización global, mapeo con un sensor de detección y medición por luz, del inglés \textit{Light Detection and Ranging} (LiDAR), simulado, y planificación de trayectorias)
```

Texto actual, cierre del ítem de pruebas físicas:

```latex
la capacidad de seguimiento de objetivos mediante visión computacional y la efectividad de neutralización, incluyendo escenarios con uno o más blancos en movimiento. Se verifica además la integración operativa de sensores, actuadores y subsistemas de navegación. Como objetivo de misión integrado, se busca validar la detección y eliminación de objetivos de aproximadamente $45 \times 45\ \text{cm}$ a una distancia de $20\ \text{m}$.
```

Reemplazo:

```latex
la capacidad de seguimiento de objetivos mediante visión computacional y el disparo sobre un blanco fijo. El objetivo de diseño sigue siendo un blanco de aproximadamente $45 \times 45\ \text{cm}$ a $20\ \text{m}$. El ensayo de disparo que esta memoria informa es el de un blanco de papel estacionario a $10\ \text{m}$. El blanco en movimiento no se midió.
```

# Chapters/introduccion_teorica/introduccion_teorica.tex

## 8. El mapeo afirma un LiDAR montado y una figura sin lectura

Problema: el chasis tiene una abertura para el sensor y la computadora quedó fuera del prototipo. El mapeo medido es simulado, con un modelo del RPLIDAR A1M8. La figura se cita, pero el epígrafe no dice qué hay en cada mitad. SLAM se usa en el epígrafe antes de definirse, dos párrafos más abajo.

Texto actual:

```latex
En este proyecto, el robot está equipado con un sensor \textit{Light Detection and Ranging} (LiDAR), que proporciona mediciones precisas de distancia a los objetos circundantes en forma de una nube de puntos. La Figura~\ref{fig:mapeo_lidar_slam} ilustra este proceso en el entorno de simulación: en la parte superior se observan los haces del LiDAR proyectados sobre el entorno y, en la inferior, el mapa de ocupación construido a partir de esas mediciones.
```

```latex
\caption{Ilustración del proceso de mapeo con LiDAR y SLAM.}
```

Reemplazo:

```latex
En este proyecto el mapeo se ensaya con un LiDAR simulado, del mismo tipo previsto para el prototipo. La Figura~\ref{fig:mapeo_lidar_slam} corresponde a ese entorno: arriba, los haces sobre la escena; abajo, el mapa de ocupación armado con esas mediciones.
```

```latex
\caption{Mapeo en simulación. Arriba, haces del LiDAR sobre la escena. Abajo, mapa de ocupación construido con esas mediciones.}
```

No volver a expandir LiDAR: ya queda definido en los objetivos particulares.

## 9. Complejidad de FastSLAM y cita del filtro extendido

Problema: el costo cuadrático del SLAM con filtro de Kalman extendido es en la cantidad de landmarks, no en la de partículas. El párrafo usa la misma $N$ para las dos expresiones y la define como partículas. El artículo de Kalman de 1960 es el filtro lineal, no el extendido.

Texto actual:

```latex
Este enfoque combina las ventajas de los métodos basados en filtros de partículas con la eficiencia de los filtros de Kalman extendidos, del inglés \textit{Extended Kalman Filter} (EKF) \citep{kalman1960new,thrun2005probabilistic}, para la estimación de \textit{landmarks}, reduciendo la complejidad computacional de $O(N^2)$ a $O(N \log M)$, donde $N$ es el número de partículas y $M$ el número de \textit{landmarks}.
```

Reemplazo:

```latex
Este enfoque combina un filtro de partículas para la pose con un filtro de Kalman extendido, del inglés \textit{Extended Kalman Filter} (EKF), para cada \textit{landmark} \citep{thrun2005probabilistic}. El filtro de Kalman lineal es el de \citep{kalman1960new}. El SLAM con un único EKF sobre el mapa es cuadrático en la cantidad de \textit{landmarks}. FastSLAM queda en el orden de $O(N \log M)$, donde $N$ es el número de partículas y $M$ el número de \textit{landmarks}.
```

## 10. Título en inglés, tiempo verbal y figura de A* sin lectura

Problema: la sección se titula «Path planning» en un capítulo en español. «Se implementa» describe una acción ya hecha. El epígrafe dice «ejemplo» y no qué curva es el camino.

Texto actual:

```latex
\section{Path planning}
```

```latex
Para esta tarea, se implementa el algoritmo A* (\textit{A-star}) \citep{hart1968formal,russell2020aima}.
```

```latex
\caption{Ejemplo de planificación de ruta utilizando el algoritmo A*.}
```

Reemplazo:

```latex
\section{Planificación de rutas}
```

```latex
Para esta tarea se implementó el algoritmo A* (\textit{A-star}) \citep{hart1968formal,russell2020aima}.
```

```latex
\caption{Camino de menor costo obtenido con A* sobre un mapa de ocupación, entre el nodo inicial y el objetivo.}
```

## 11. Seguimiento por color: epígrafe que no dice qué se ve

Problema: el párrafo ya explica el blanco cooperativo. El epígrafe queda en «ejemplo».

Texto actual:

```latex
\caption{Ejemplo de seguimiento por color.}
```

Reemplazo:

```latex
\caption{Segmentación en el espacio HSV de un blanco cooperativo de color uniforme. La región aislada es el marcador; el fondo queda fuera de la máscara.}
```

No agregar objetos que la figura no muestre. Si al abrir `Figures/deteccion_ejemplo.png` no hay una máscara distinguible, dejar el epígrafe en: «Seguimiento por color de un blanco cooperativo en el espacio HSV.»

## 12. Propulsor en un robot de ruedas

Problema: el vehículo del trabajo es de ruedas con cadena.

Texto actual:

```latex
(por ejemplo, velocidad y dirección de las ruedas o propulsores)
```

Reemplazo:

```latex
(por ejemplo, la velocidad y la dirección de las ruedas)
```

# Chapters/analisis_tecnico/cuentas_mecanicas.tex

## 13. Símbolos de la cuenta de cruce y de rodadura sin nombrar

Problema: $\omega = v/R$ no dice qué son $v$ y $R$. $C_{rr}$ entra en la ecuación sin la frase que lo define. La tabla llama «coeficiente de rodadura» al número $0{,}03$, pero no al símbolo.

Texto actual:

```latex
Con la hipótesis de cruce de la Tabla~\ref{tab:hipotesis_cuentas},
\[
\omega = \frac{v}{R} = \frac{10}{20} = 0{,}50\ \text{rad/s} \approx 29\ \text{deg/s}.
\]
```

Reemplazo:

```latex
Con la hipótesis de cruce de la Tabla~\ref{tab:hipotesis_cuentas}, donde $v = 10\ \text{m/s}$ es la velocidad tangencial del dron y $R = 20\ \text{m}$ es la distancia al eje de la torreta,
\[
\omega = \frac{v}{R} = \frac{10}{20} = 0{,}50\ \text{rad/s} \approx 29\ \text{deg/s}.
\]
```

Texto actual:

```latex
Sobre $25\ \text{kg}$ y $7^\circ$, la componente del peso es $mg\sin 7^\circ = 29{,}9\ \text{N}$. Con el coeficiente de la Tabla~\ref{tab:hipotesis_cuentas}, la rodadura suma $C_{rr} mg\cos 7^\circ = 7{,}3\ \text{N}$.
```

Reemplazo:

```latex
Sobre $25\ \text{kg}$ y $7^\circ$, la componente del peso es $mg\sin 7^\circ = 29{,}9\ \text{N}$, donde $m$ es la masa y $g$ la aceleración de la gravedad. Con el coeficiente de rodadura $C_{rr} = 0{,}03$ de la Tabla~\ref{tab:hipotesis_cuentas}, la rodadura suma $C_{rr} mg\cos 7^\circ = 7{,}3\ \text{N}$.
```

Texto actual, en la estimación productiva:

```latex
con $n = 2$ y $\eta = 0{,}95$.
```

Reemplazo:

```latex
donde $r = 0{,}125\ \text{m}$ es el radio de la rueda, $n = 2$ es la cantidad de motores, $\eta = 0{,}95$ es el rendimiento de la cadena, $\theta$ es la pendiente, $a$ es la aceleración de diseño de la Tabla~\ref{tab:hipotesis_cuentas} y $C_{rr}$ es el mismo coeficiente de rodadura.
```

Dejar la oración «con $n = 2$ y $\eta = 0{,}95$» reemplazada por esa frase, no duplicarla.

## 14. La escopeta no es el arma del prototipo costeado

Problema: esta sección dimensiona una escopeta calibre 12. La tabla de costos del prototipo carga una marcadora de airsoft. Las dos pueden convivir si el párrafo las separa. Hoy el lector puede leerlas como el mismo objeto.

Texto actual:

```latex
El modelo productivo lleva chasis y torreta de metal, engranajes metálicos y una escopeta semiautomática calibre 12.
```

Reemplazo:

```latex
El modelo productivo lleva chasis y torreta de metal, engranajes metálicos y una escopeta semiautomática calibre 12. Esa escopeta no es el efector del prototipo construido: el prototipo se costea y se ensaya con una marcadora neumática de airsoft.
```

# Chapters/analisis_mercado/analisis_mercado.tex

## 15. El presupuesto no es el prototipo descrito

Problema: la tabla dice «prototipo» y mezcla piezas que el texto de componentes no usa (L298, MCU RP2040, kit de tres motores) con piezas que el texto dice que no están integradas (NEO-6M) o que solo tienen abertura (LiDAR). Falta el NEMA 17. La marcadora de airsoft es el efector ensayado; la escopeta queda solo en las cuentas. El párrafo de energía no cierra con la fila de 656 ARS: $0{,}0164\ \text{ARS/s}$ durante $40\ \text{h}$ son unos 2362 ARS. No elegir uno de los dos números.

Texto actual: el párrafo que empieza con «Para el costo de energía de impresión 3D».

Reemplazo:

```latex
La Tabla~\ref{tab:costos_prototipo} es el presupuesto escrito para la prueba de concepto, no el del modelo con escopeta. El efector de esa tabla es la marcadora de airsoft. El NEO-6M está costeado y no está integrado. El LiDAR está costeado; el mapeo informado es simulado y el chasis describe la abertura, no el sensor montado. El NEMA 17 del eje de \textit{yaw} y el driver A4988 no tienen fila. No completar esos precios: falta el dato de compra.
```

Texto actual de la fila del driver:

```latex
Driver doble puente H para motores DC (tipo L298) & 2 & 3.332 & 6.664 \\
```

Reemplazo:

```latex
Módulo puente H para los motores de tracción (BTS7960; el importe es el cargado para un L298 y queda sin reconfirmar) & 2 & 3.332 & 6.664 \\
```

Texto actual de la fila GNSS:

```latex
Módulo GNSS/GPS de posicionamiento con antena activa (tipo NEO-6M) & 1 & 12.141 & 12.141 \\
```

Reemplazo:

```latex
Módulo de posicionamiento satelital previsto y no integrado (tipo NEO-6M) & 1 & 12.141 & 12.141 \\
```

Texto actual de la fila de motores:

```latex
Conjunto de motores DC con reductora para tracción diferencial (kit x3) & 1 & 184.800 & 184.800 \\
```

Reemplazo:

```latex
Motores de tracción PGM36-555 (se montan dos, uno por lado; la fila dice kit de tres) & 1 & 184.800 & 184.800 \\
```

Texto actual de la fila del microcontrolador:

```latex
Microcontrolador de control embebido (formato Nano, MCU RP2040) & 1 & 150.000 & 150.000 \\
```

Reemplazo:

```latex
Placa de interfaz Arduino Nano (el texto de componentes no dice RP2040; el importe queda como está cargado) & 1 & 150.000 & 150.000 \\
```

Texto actual del párrafo de energía, la oración del consumo:

```latex
Para el costo de energía de impresión 3D se considera un consumo típico de una impresora de escritorio de modelado por deposición fundida, del inglés \textit{Fused Deposition Modeling} (FDM) (aproximadamente 165 W de potencia media en operación continua, equivalente a \$0{,}0164~ARS/s a tarifa residencial).
```

Reemplazo:

```latex
Para el costo de energía de impresión 3D se considera una impresora de escritorio de modelado por deposición fundida, del inglés \textit{Fused Deposition Modeling} (FDM), a 165 W. El párrafo cargaba \$0{,}0164~ARS/s y la tabla carga 656 ARS por 40 h. Esas dos cuentas no coinciden. PENDIENTE: una sola tarifa. No modificar el total 1.694.758 hasta rehacer la fila.
```

Agregar, debajo de la tabla y sin inventar un precio, esta oración:

```latex
El motor paso a paso NEMA 17 del \textit{yaw} y el driver A4988, descritos en la selección de componentes, no están en la tabla. PENDIENTE: su precio.
```

NEMA se define en el ítem de componentes. En esta oración ya puede usarse si ese ítem se aplica antes; si el orden de edición deja esta frase primera, escribir «motor paso a paso de carcasa NEMA 17».

# Chapters/prototipo.tex

## 16. POC sin expansión, y un archivo vacío incluido

Problema: POC aparece aquí por primera vez. `conduccion.tex` no tiene texto y entra al capítulo.

Texto actual:

```latex
Al momento de fabricar el primer prototipo se optó por simplificar el diseño a modo de conseguir una POC funcional de las partes más innovadoras del sistema.
```

```latex
\input{Chapters/prototipo/conduccion}
```

Reemplazo:

```latex
Al fabricar el primer prototipo se simplificó el diseño para obtener una prueba de concepto, del inglés \textit{Proof of Concept} (POC), de las partes que se iban a medir.
```

Quitar la línea `\input{Chapters/prototipo/conduccion}`. No redactar ese archivo: no hay contenido que trasladar.

# Chapters/prototipo/componentes.tex

## 17. Registro de laboratorio y velocidad que no cumple el requisito

Problema: faltan tildes, hay un typo («de opto»), las unidades van con punto y la cuenta de $2{,}12\ \text{km/h}$ no se compara con el requisito de $3\ \text{km/h}$ que la misma sección acaba de fijar. La figura de la rueda no dice qué dato se toma. La de la placa no dice que es un pinout de fabricante y no el conexionado del prototipo. BTS7960 queda explicado como puente H en la oración corregida; NEMA necesita el significado de la carcasa.

Reemplazo de la sección, de `\section{Selección de componentes}` hasta el final del archivo:

```latex
\section{Selección de componentes}
Se fijaron requerimientos simplificados para poder elegir los componentes del prototipo.
\begin{itemize}
    \item Dimensiones: $60 \times 60 \times 60\ \text{cm}$.
    \item Peso total: $25\ \text{kg}$.
    \item Alcance efectivo: $50\ \text{m}$.
    \item Velocidad máxima: $3\ \text{km/h}$.
\end{itemize}

\subsection{Ruedas}
Se eligieron ruedas neumáticas 4.10/3.5-4, con carga admisible de $80\ \text{kg}$. La Figura~\ref{fig:rueda} es la ficha del fabricante. De esa ficha se toma el diámetro $D = 0{,}25\ \text{m}$ usado en la cuenta de velocidad. PENDIENTE: la cita de la ficha, que la figura no trae.

\begin{figure}[H]
\centering
\includegraphics[width=.75\textwidth]{Figures/rueda.png}
\caption{Ficha de la rueda 4.10/3.5-4. El diámetro usado en las cuentas es $0{,}25\ \text{m}$.}
\label{fig:rueda}
\end{figure}

\subsection{Motores de tracción}
\label{sec:motores_traccion}

Para la tracción se optó por motores PGM36-555, de $24\ \text{V}$ de corriente continua, con reductor planetario. La ficha da $24\ \text{kgf·cm}$ a $45\ \text{rpm}$ ($58\ \text{rpm}$ en vacío) con un consumo de $0{,}7\ \text{A}$, y un par máximo de $80\ \text{kgf·cm}$ a $7{,}5\ \text{A}$.

Con el diámetro de la rueda, la velocidad a $45\ \text{rpm}$ es

\begin{align*}
D &= 0{,}25\ \text{m}, \\
C &= \pi D \approx 0{,}7854\ \text{m}, \\
v &= \frac{45 \cdot C}{60} \approx 0{,}589\ \text{m/s} \approx 2{,}12\ \text{km/h}.
\end{align*}

Esa velocidad queda por debajo del requisito de $3\ \text{km/h}$ de esta misma sección. El requisito no se cumple con el régimen nominal de la ficha.

\subsection{Motores de la torreta}

Para los dos ejes se optó por motores paso a paso, porque mantienen la posición mientras las bobinas siguen energizadas.

Para el eje X, el de \textit{yaw}, se utiliza un motor de carcasa NEMA 17, de $0{,}6\ \text{N·m}$ de par de retención, con una reducción por correa de $12{,}6:1$. NEMA designa el tamaño normalizado de la carcasa del motor.

Para el eje Y, el de \textit{pitch}, que sostiene el efector, se utiliza un NEMA 23 de $1{,}2\ \text{N·m}$ con reductor de sinfín y corona de $60:1$.

\subsection{Drivers de motor}

Para los motores de tracción se seleccionaron módulos puente H basados en el integrado BTS7960. Admiten entre $5{,}5\ \text{V}$ y $27\ \text{V}$ y corrientes de hasta $43\ \text{A}$.

Para el NEMA 17 se optó por el driver A4988.

El NEMA 23 ya incluía su driver TB6600.

\subsection{Interfaz con la PC}

El procesamiento de visión corre en la computadora. La placa solo traduce esas órdenes a los drivers. Se optó por una placa Arduino Nano, con puerto serie y pines suficientes para los motores de esta sección. La Figura~\ref{fig:arduino} es el pinout publicado de esa placa. No asigna funciones a los pines del prototipo.

\begin{figure}[H]
\centering
\includegraphics[width=.75\textwidth]{Figures/arduino.jpg}
\caption{Pinout de la placa Arduino Nano usada como interfaz. La figura no indica qué pin corresponde a cada señal del prototipo.}
\label{fig:arduino}
\end{figure}

\subsection{Baterías}

Los motores se alimentan a $24\ \text{V}$. Se usaron dos baterías de gel de $12\ \text{V}$ y $7\ \text{Ah}$ en serie.
```

No conservar el comentario de autonomía de 6 h: no hay cuenta que lo sostenga.

# Chapters/prototipo/chasis.tex

## 18. Tildes y epígrafes que solo nombran la pieza

Problema: el archivo vuelve al registro de notas. Los epígrafes no dicen qué muestra el corte. POC ya queda definido en `prototipo.tex`; no volver a expandirlo.

Texto actual, párrafo inicial y el de las cadenas:

```latex
Durante el proceso de diseño se tuvieron en cuenta las particularidades del proceso de impresión y los limites de volumen de las impresoras disponibles.

Con el objetivo de utilizar solo dos motores y mantener el movimiento solidario de las ruedas por lado se opto por unir los ejes delantero y trasero de cada lado con cadenas.
```

```latex
El diseño del chasis del robot se puede subdividir en secciones básicas que se unen entre si:
```

Reemplazo:

```latex
Durante el diseño se tuvieron en cuenta el proceso de impresión y el volumen útil de las impresoras disponibles.

Para usar solo dos motores y mantener solidarias las ruedas de cada lado, se unieron con cadena el eje delantero y el trasero.
```

```latex
El chasis se divide en secciones que se unen entre sí:
```

Texto actual, ejes:

```latex
Los ejes tienen que soportar el peso del robot y al mismo tiempo transmitir la rotacion de los motores a las ruedas traseras y delanteras de cada lado de manera solidaria. Por esta razon se decidieron usar dos rulemanes de apoyo para soportar el peso de manera mas estable y se decidio agregar un piñon para unir las ruedas delanteras y traseras de cada lado con una cadena.
```

```latex
\caption{Corte del eje.}
```

Reemplazo:

```latex
Los ejes soportan el peso y transmiten la rotación del motor a las dos ruedas del lado. Se usaron dos rodamientos de apoyo y un piñón para la cadena que une la rueda delantera con la trasera.
```

```latex
\caption{Corte del eje de tracción: eje metálico, dos rodamientos, piñón de la cadena y plato de la llanta.}
```

Texto actual, coraza y torreta:

```latex
La coraza superior se diseño con forma de caparazón angulado, con una apertura para el sensor LIDAR y una plataforma para llevar la PC (que para simplificar las pruebas se dejo afuera del prototipo).
```

```latex
En el diseño de la coraza también se busco solucionar la limitación en el volumen de impresión por lo que se diseño una estructura con piezas que se intercalan para obtener rigidez, lo cual es esencial ya que la coraza da soporte a la torreta principal.
```

```latex
\caption{Coraza superior.}
```

```latex
La torreta se compone de una plataforma giratoria para el eje X que se conecta al motor con una correa y sobre esta plataforma se monto el soporte del motor y el arma con la articulación del eje Y.
```

```latex
Las partes superior e inferior de la coraza se ensamblan con 4 encastres triangulares, lo cuales adicionalmente se aseguran con 4 tornillos y se conforma entonces la estructura completa del chasis del prototipo, que se muestra en la Figura~\ref{fig:robot_completo}.
```

```latex
\caption{Robot completo.}
```

```latex
El diseño del chasis se centro en los objetivos planteados para esta POC, se priorizo la facilidad de fabricación mediante impresión 3D y aseguro la modularidad y funcionalidad mecánica necesarias para el desplazamiento y operación del robot.
```

Reemplazo:

```latex
La coraza superior se diseñó como un caparazón angulado, con una abertura para el LiDAR y una plataforma para la computadora. En las pruebas la computadora quedó fuera del prototipo.
```

```latex
La coraza se partió en piezas que entran en el volumen de impresión y se traban entre sí, porque esa pieza sostiene la torreta.
```

```latex
\caption{Coraza superior: caparazón angulado, abertura para el LiDAR y plataforma de la computadora.}
```

```latex
La torreta tiene una plataforma que gira en el eje X, unida al motor por una correa. Sobre esa plataforma se montó el soporte del motor y del efector, con la articulación del eje Y.
```

```latex
Las mitades de la coraza se unen con cuatro encastres triangulares y cuatro tornillos. La Figura~\ref{fig:robot_completo} muestra el conjunto.
```

```latex
\caption{Prototipo ensamblado: chasis impreso, coraza y torreta.}
```

```latex
El diseño del chasis se centró en la POC. Se priorizó la impresión 3D y se buscó que el conjunto pudiera desplazarse y sostener la torreta.
```

En el mismo archivo, sin cambiar números ni nombres de pieza, corregir además: «la cual esta diseñada» por «la cual está diseñada»; «se unen entre si» si queda alguna repetición; «lo que permitió que todas las partes funcionaran correctamente juntas» puede quedar, agregando la coma antes de «lo que». No afirmar que la simulación de encastre garantiza el funcionamiento dinámico: la oración de la línea 107 ya dice que se simularon interferencias entre piezas. Dejarla, con esta coma:

Texto actual:

```latex
Para reducir tiempos y costos de prototipado se simularon por computadora las interacciones entre las piezas y la funcionalidad del prototipo lo que permitió que todas las partes funcionaran correctamente juntas antes de comenzar la impresión.
```

Reemplazo:

```latex
Antes de imprimir se simuló el encastre de las piezas para detectar interferencias. Esa simulación no reemplaza las pruebas de movimiento del capítulo de resultados.
```

# Chapters/prototipo/software.tex

## 19. Cuatro bloques contados como tres, y un PID que la implementación no usa

Problema: el párrafo anuncia tres módulos y la lista tiene cuatro. El seguimiento dice PID; más abajo el controlador de la torreta es un PI, sin término derivativo. La navegación de este archivo es un proporcional; la prueba virtual de camino usa *pure pursuit*. El listado está en español y se presenta como fragmento de la implementación. La frase final habla de entornos reales de combate. Los estados secundarios están bajo el título «Estados principales».

Texto actual:

```latex
El sistema está dividido en tres módulos principales: control de misión, navegación autónoma y seguimiento de objetivos.
```

```latex
    \item Seguimiento de objetivos: Utiliza técnicas de visión computacional para analizar imágenes recibidas en tiempo real y detectar objetivos. Emplea controladores PID para alinear la torreta del robot con el objetivo detectado y evalúa condiciones de disparo según el nivel de precisión alcanzado.
```

```latex
    \item Navegación autónoma: Se basa en mapas de ocupación del entorno y algoritmos de planificación de trayectorias para determinar rutas seguras hacia los puntos de interés. Este módulo considera tanto la posición como la orientación del robot, y ajusta los comandos de movimiento para alcanzar los objetivos de forma precisa y eficiente.
```

```latex
Gracias a esta estructura modular y orientada a objetos, el software no solo puede adaptarse a distintos escenarios operativos, sino que también facilita futuras mejoras, pruebas automatizadas y escalabilidad hacia sistemas más complejos o entornos reales de combate.
```

```latex
\subsubsection{Estados principales}
```

```latex
En la implementación, se observa cómo se limitan los valores integrales y de salida para evitar comportamientos inestables, como oscilaciones excesivas. A continuación, se muestra un fragmento de código que ilustra este control PI:
```

```latex
El control de movimiento ajusta la velocidad lineal y angular del robot en función de la distancia y el ángulo hacia el objetivo, utilizando un enfoque proporcional simple para evitar sobrepasar el destino, como se muestra en el siguiente fragmento:
```

Reemplazo:

```latex
El sistema se reparte en cuatro bloques: control de misión, navegación autónoma, seguimiento de objetivos e interfaces con el simulador y con el hardware.
```

```latex
    \item Seguimiento de objetivos: Utiliza la visión para detectar el blanco y alinea la torreta con un controlador proporcional-integral (PI). El término derivativo no se usa. El disparo se habilita cuando el error entra en un margen.
```

```latex
    \item Navegación autónoma: Planifica sobre el mapa de ocupación con A*. En la prueba virtual de trayectoria el seguimiento es \textit{pure pursuit}. El fragmento de este capítulo es un control proporcional de la distancia y del ángulo, no ese \textit{pure pursuit}.
```

```latex
Esa separación permite cambiar el driver de simulación por el de hardware sin reescribir la misión. No califica al software para un entorno de combate.
```

```latex
\subsubsection{Estados}
```

```latex
Los términos integral y de salida se limitan para evitar que el integrador crezca sin cota. El listado siguiente es un esquema del PI, con nombres en español. No es un extracto del repositorio.
```

Dejar el segundo reemplazo de navegación solo en la lista del comienzo. En la subsección «Navegación autónoma y planificación de rutas», reemplazar la oración del «enfoque proporcional simple» por:

```latex
El control de este fragmento es proporcional a la distancia y al error angular. No es el \textit{pure pursuit} de la prueba virtual de trayectoria.
```

# Chapters/simulador.tex

## 20. Concordancia y subjuntivo

Texto actual:

```latex
Esto, ademas de aumentar la robustez del sistema, permite que el mismo puede ser configurado específicamente para un tipo de misión o situación.
```

Reemplazo:

```latex
Esto, además de aumentar la robustez del sistema, permite que el mismo pueda configurarse para un tipo de misión o situación.
```

# Chapters/simulador/simulador.tex

## 21. Datos sintéticos que el detector no usa, y la palabra tesis

Problema: el detector se ajusta con fotografías reales. El video de UE5 mide la transferencia. El ítem de datos sintéticos dice que esos datos entrenan el modelo. El cierre llama «tesis» a un trabajo profesional. El comentario TODO no debe quedar en el fuente.

Texto actual, el ítem «Generación de datos sintéticos» completo.

Reemplazo:

```latex
    \item Escena para medir la transferencia: el detector se ajusta con fotografías reales. El video renderizado en UE5 sirve para medir esa transferencia, no como conjunto de entrenamiento.
```

Texto actual:

```latex
%TODO agregar mas imagenes
```

Reemplazo: borrar la línea.

Texto actual:

```latex
esencial para el desarrollo, prueba y validación iterativa del sistema robótico militar propuesto en esta tesis.
```

Reemplazo:

```latex
esencial para el desarrollo, la prueba y la validación iterativa del sistema descrito en este trabajo profesional.
```

El epígrafe «Captura del entorno de simulación en UE5» puede quedar: la oración anterior ya dice que es una captura del entorno. No inventar el contenido de `Figures/UE5.png`.

# Chapters/pruebas_y_resultados/prueba_slam_virtual.tex

## 22. log-odds sin nombre en español

Problema: es la primera aparición.

Texto actual:

```latex
la actualización es una grilla de ocupación por \textit{log-odds}.
```

Reemplazo:

```latex
la actualización es una grilla de ocupación por razón de verosimilitud, del inglés \textit{log-odds}.
```

IoU ya se expande en la oración siguiente de ese párrafo. No volver a expandirlo.

# Chapters/pruebas_y_resultados.tex

## 23. El capítulo anuncia una neutralización que no está medida

Problema: la segunda oración dice que los ensayos físicos verifican la efectividad de neutralización. El disparo en movimiento no se midió. No reinsertar `prueba_trackeo_prototipo.tex` ni `prueba_trackeo_multiple_disparo.tex`.

Texto actual:

```latex
Se incluyen ensayos en entorno virtual, orientados a validar navegación autónoma, mapeo con LiDAR simulado e interacción frente a eventos dinámicos, así como ensayos sobre el prototipo físico que verifican movilidad, desempeño de la torreta, seguimiento de objetivos y efectividad de neutralización.
```

Reemplazo:

```latex
Se incluyen ensayos virtuales de mapeo, planificación, localización, máquina de estados y detección, y ensayos del prototipo sobre movilidad, velocidad, torreta, seguimiento y disparo a un blanco fijo. El disparo sobre un blanco en movimiento no forma parte de los resultados.
```

# Chapters/conclusiones/conclusiones_generales.tex

## 24. Sección vacía

Problema: un trabajo profesional no cierra con el título solo. El texto de abajo usa únicamente veredictos ya escritos. No agregar otros.

Reemplazo del archivo completo:

```latex
\section{Conclusiones generales}

El trabajo deja una prueba de concepto, no un sistema cerrado de neutralización. El detector YOLO26s, ajustado sobre fotografías reales, cumple en el video simulado los umbrales de precisión, \textit{recall}, error de centro y latencia informados para la clase \texttt{drone}. La localización por fusión de GPS simulado y odometría cumple los umbrales de esa prueba. El mapeo cumple la intersección sobre unión sobre las celdas observadas y no la de la grilla completa. La planificación recorre el escenario sin colisiones y no cumple el tiempo ni la varianza de curvatura. La máquina de estados detiene el chasis al detectar el blanco y no cumple el tiempo de retorno a \texttt{NAVIGATING}.

En el prototipo, el crucero medido es de $0{,}45\ \text{m/s}$ y no alcanza los $3\ \text{km/h}$ de diseño ni los $0{,}589\ \text{m/s}$ de la cuenta a $45\ \text{rpm}$. La pendiente de $7^\circ$ y el obstáculo de $7\ \text{cm}$ se superan en las condiciones informadas. La torreta, a lazo abierto, cumple las velocidades angulares de su prueba. El seguimiento por visión converge en los eventos registrados; el cambio de objetivo en \textit{yaw} no quedó en el registro. El disparo a un blanco de papel fijo, a $10\ \text{m}$, cumple la tasa informada para ese caso. La tasa sobre un blanco en movimiento no se midió.

El controlador de la torreta implementado es un PI. El seguimiento de camino de la prueba virtual es \textit{pure pursuit}; el fragmento de software del prototipo es un proporcional. El módulo NEO-6M no está integrado. La telemetría no se adquirió.
```

# Chapters/conclusiones/proximos_pasos.tex

## 25. Sección vacía

Reemplazo del archivo completo:

```latex
\section{Próximos pasos}

Los pasos que esta memoria deja abiertos, sin un orden de prioridad inventado, son los que las pruebas y el hardware ya marcan como no hechos o no cumplidos.

\begin{itemize}
    \item Medir el disparo sobre un blanco en movimiento. Hoy esa fila está en «No medido».
    \item Registrar el cambio de objetivo en \textit{yaw}, que la prueba de seguimiento dejó sin evento.
    \item Revisar el tiempo de retorno de la máquina de estados: el valor medido es la memoria del \textit{tracker}, de unos $5\ \text{s}$, frente a un umbral de $3{,}0\ \text{s}$.
    \item Revisar el tiempo de recorrido y la varianza de curvatura de la planificación, que no cumplen.
    \item Tratar las celdas no observadas del mapa si se quiere subir la intersección sobre unión de la grilla completa.
    \item Integrar un receptor de posicionamiento, o retirar el NEO-6M del presupuesto. El texto ya pide un error circular probable de a lo sumo $1{,}5\ \text{m}$ para repetir la fusión en el hardware.
    \item Reemplazar o reconfigurar la tracción si se mantiene el requisito de $3\ \text{km/h}$: la ficha queda por debajo de ese régimen y la medición también.
    \item Confirmar el precio del BTS7960, de la placa de interfaz y del NEMA 17, y unificar la tarifa de impresión 3D. Esas cuentas están marcadas como pendientes en el análisis de mercado.
    \item Decidir si el efector del modelo productivo sigue siendo la escopeta de las cuentas mecánicas o la marcadora con la que se ensayó el prototipo, y no presentarlos como la misma pieza.
\end{itemize}
```

# Lo que se revisó y no se cambia

- Las citas de RUSI, Molloy, Mosser, Kang, la ficha de la NASA, FONDEF, el Decreto 21/2025 y la Licitación 0943/2025 dicen lo que el párrafo afirma. No reabrirlas.
- YOLO, mAP, NMS, COCO, CNN, HSV, SLAM, EKF (después del parche del ítem 9), IoU, GPS, GT, RMSE, CEP, F1, UART, PWM, FDM, UE5 y $v_{ss}$ ya se nombran en la primera aparición o en la misma oración. No volver a expandirlos.
- $K_p$, $K_i$ y $K_d$ ya se presentan como las ganancias del PID en la introducción teórica.
- Las figuras de pruebas, de YOLO, del chasis y de la interfaz tienen `\ref` antes del float. No agregar llamadas nuevas salvo los epígrafes de los ítems 8, 10, 11, 17 y 18.
- No incluir `prueba_trackeo_prototipo.tex` ni `prueba_trackeo_multiple_disparo.tex`.
- No editar `Chapter1.tex` a `Chapter5.tex`, `MastersDoctoralThesis.cls` ni `references.bib`, salvo que al aplicar el ítem 9 hiciera falta y no hace falta: las dos claves ya están.
- No recalcular 1.694.758 ARS ni sustituir 656 ARS, 3.332 ARS ni 150.000 ARS por otro importe.
- No completar precios del NEMA 17 ni del A4988.
- El anexo A repite las fuentes que el capítulo de mercado ya cita. Puede quedar.
