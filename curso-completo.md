# Sistemas dinámicos y caos

> La teoría cualitativa de los sistemas que cambian en el tiempo: flujos en la recta y en el plano, bifurcaciones, linealización y Hartman-Grobman, sistemas conservativos, ciclos límite y Poincaré-Bendixson, la bifurcación de Hopf, funciones de Lyapunov, mapas y el mapa logístico, la ruta de Feigenbaum al caos, exponentes de Lyapunov, el atractor de Lorenz, fractales y atractores extraños, la herradura de Smale, la sincronización y las aplicaciones.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-sistemas-dinamicos/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones, sus laboratorios y sus prácticas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Una dimensión

Qué es un sistema dinámico, cómo se comporta en la recta y cómo cambia de golpe cuando se mueve un parámetro.

### 01. Qué es un sistema dinámico: estado, regla y órbitas

El espacio de estados, la regla de evolución, los flujos y los mapas, las órbitas y los conjuntos invariantes, y el cambio de mirada de la fórmula a la geometría.

- Estado, espacio de estados y regla de evolución
- Tiempo continuo y tiempo discreto: flujos y mapas
- Órbitas, puntos fijos, órbitas periódicas y conjuntos invariantes
- La propiedad de grupo del flujo y la existencia y unicidad (repaso de «Ecuaciones diferenciales»)
- De Newton a Poincaré: la mirada cualitativa
- Un mapa de lo que viene: estabilidad, bifurcación y caos

**Laboratorios**

- El espacio de estados: mueve la condición inicial de un péndulo y mira la órbita en el plano y la solución en el tiempo
- Flujo o mapa: compara una población que cambia continuamente con una que cambia por generaciones
- Órbitas de un mapa: itera una regla simple desde distintos puntos y mira puntos fijos, ciclos y escapes
- El flujo como transformación: mira cómo una región de condiciones iniciales se mueve y se deforma

**Prácticas**

- Integrar en Python un sistema con `solve_ivp` y dibujar a la vez la órbita y las soluciones en el tiempo

**La idea clave:** Un sistema dinámico se estudia por la geometría de sus órbitas, no por la fórmula de sus soluciones.

### 02. Flujos en la recta: puntos fijos, estabilidad y potencial

El análisis geométrico de x' = f(x), la estabilidad lineal, el potencial, por qué en la recta no hay oscilaciones y los modelos de población y de un láser.

- Pensar x' = f(x) como un campo de velocidades sobre la recta
- Puntos fijos y estabilidad lineal
- Cuando la linealización no decide
- El potencial: una bolita en un paisaje con mucho rozamiento
- Por qué no hay oscilaciones en una dimensión
- Modelos: crecimiento logístico, el láser y la sobrepesca

**Laboratorios**

- Dibuja f y mira el flujo: la página pone las flechas, los puntos fijos y su estabilidad
- El paisaje del potencial: deforma el potencial y mira dónde se queda la bolita
- Estabilidad lineal: haz zoom sobre un punto fijo y compara la pendiente con la velocidad de llegada
- Sobrepesca: mueve la tasa de captura y mira cuándo la población deja de tener un equilibrio sostenible

**La idea clave:** En la recta todo se decide por el signo de f: las órbitas solo pueden ir hacia un punto fijo o escapar.

### 03. Bifurcaciones en una dimensión: silla-nodo, transcrítica y horquilla

Los cambios cualitativos cuando un parámetro cruza un valor crítico, sus formas normales, los diagramas de bifurcación, la histéresis y la imperfección.

- Qué es una bifurcación: el comportamiento cambia de golpe
- Silla-nodo: dos equilibrios que chocan y desaparecen
- Transcrítica: dos equilibrios que intercambian estabilidad
- Horquilla supercrítica y subcrítica
- Formas normales y el diagrama de bifurcación
- Histéresis, catástrofes e imperfección
- Un insecto que arrasa un bosque: el modelo de la oruga del abeto

**Laboratorios**

- Las tres bifurcaciones: elige el tipo, mueve el parámetro y mira cómo nacen, chocan o se intercambian los equilibrios
- Diagrama de bifurcación: barre el parámetro y mira dibujarse las ramas estables e inestables
- Histéresis: sube y baja el parámetro despacio y mira que el sistema no vuelve por el mismo camino
- Imperfección: agrega una pequeña asimetría a la horquilla y mira cómo se rompe

**Prácticas**

- Calcular en Python el diagrama de bifurcación de una forma normal resolviendo los puntos fijos para cada parámetro

**La idea clave:** Un cambio pequeño en un parámetro puede cambiar el comportamiento entero: eso es una bifurcación.

## Parte 2 · El plano

Lo que aparece en dos dimensiones: linealización, conservación, ciclos límite, bifurcaciones de Hopf y funciones de Lyapunov.

### 04. Del lineal al no lineal: linealización, Hartman-Grobman y variedades

La clasificación de los sistemas lineales en una sección, la linealización alrededor de un punto fijo, el teorema de Hartman-Grobman, los puntos hiperbólicos y las variedades estable e inestable.

- Repaso: el diagrama de traza y determinante (a fondo en «Ecuaciones diferenciales»)
- El jacobiano y la linealización alrededor de un punto fijo
- Puntos hiperbólicos y el teorema de Hartman-Grobman
- Cuando la linealización falla: centros y casos no hiperbólicos
- Las variedades estable e inestable y el teorema de la variedad
- Separatrices y cuencas de atracción
- Conejos contra ovejas: competencia y exclusión

**Laboratorios**

- Traza y determinante: arrastra la matriz por el diagrama y mira el retrato de fase cambiar de tipo
- Zoom al punto fijo: compara el sistema no lineal con su linealización a distintas escalas
- Variedades: dibuja la variedad estable e inestable de una silla y mira cómo separan las cuencas
- Competencia: cambia las tasas de competencia y mira qué especie sobrevive según la condición inicial

**Prácticas**

- Calcular en Python con SymPy el jacobiano de un sistema, sus puntos fijos y su clasificación

**La idea clave:** Cerca de un punto fijo hiperbólico, el sistema no lineal se ve como su linealización.

### 05. Sistemas conservativos y reversibles: energía, centros y el péndulo

Las cantidades conservadas, los centros no lineales, los sistemas hamiltonianos, la reversibilidad, el péndulo y sus órbitas homoclínicas y heteroclínicas.

- Cantidades conservadas y curvas de nivel
- Centros no lineales: cuando la conservación los garantiza
- Sistemas hamiltonianos y el teorema de Liouville
- Sistemas reversibles y su simetría
- El péndulo: libración, rotación y la separatriz
- Órbitas homoclínicas y heteroclínicas

**Laboratorios**

- Curvas de nivel: dibuja la energía y mira cómo las órbitas siguen sus curvas
- El péndulo completo: suéltalo con distinta energía y mira libración, separatriz y rotación
- Liouville: mueve una región de condiciones iniciales en un sistema hamiltoniano y mira que su área no cambia
- Agrega rozamiento: mira cómo los centros se vuelven espirales y la energía baja

**La idea clave:** Si algo se conserva, las órbitas quedan atrapadas en sus curvas de nivel.

### 06. Ciclos límite: Poincaré-Bendixson, Liénard y la exclusión de órbitas cerradas

Las órbitas periódicas aisladas, cómo se descartan (gradientes, Lyapunov, Dulac), cómo se garantiza su existencia con el teorema de Poincaré-Bendixson y los osciladores de relajación.

- Qué es un ciclo límite y por qué no existe en sistemas lineales
- Descartar órbitas cerradas: sistemas gradiente y el criterio de Dulac
- El teorema de Poincaré-Bendixson y la región atrapante
- El teorema de Liénard y el oscilador de van der Pol
- Oscilaciones de relajación y separación de escalas
- Ritmos biológicos: el corazón, la glucólisis y los circadianos

**Laboratorios**

- Van der Pol: mueve μ y mira cómo todas las órbitas caen al mismo ciclo y cómo cambia su forma
- La región atrapante: dibuja una región y mira si el flujo entra por todo su borde
- Dulac: prueba funciones candidatas y mira si la divergencia cambia de signo
- Relajación: mira la oscilación lenta y rápida con una separación grande de escalas

**Prácticas**

- Integrar en Python el oscilador de van der Pol y medir el período del ciclo límite en función de μ

**La idea clave:** En el plano, una región atrapante sin puntos fijos guarda un ciclo límite.

### 07. Bifurcaciones en el plano: Hopf, homoclínicas y de ciclos

Las bifurcaciones que crean o destruyen oscilaciones: Hopf supercrítica y subcrítica, la silla-nodo de ciclos, la bifurcación homoclínica, el cálculo con formas normales y los ejemplos químicos.

- De la recta al plano: las bifurcaciones locales de puntos fijos
- Hopf supercrítica: nace un ciclo pequeño y estable
- Hopf subcrítica: el salto a una oscilación grande
- Bifurcaciones globales: silla-nodo de ciclos, período infinito y homoclínica
- El coeficiente de Lyapunov y cómo se decide el tipo de Hopf
- Oscilaciones químicas: el brusselator y la reacción de Belousov-Zhabotinsky

**Laboratorios**

- Hopf: cruza el parámetro y mira nacer el ciclo y crecer su amplitud como la raíz de la distancia
- Subcrítica contra supercrítica: compara el salto brusco con el crecimiento suave
- La homoclínica: acerca el ciclo a la silla y mira crecer su período sin límite
- El brusselator: mueve las concentraciones y mira aparecer y desaparecer la oscilación química

**La idea clave:** Las oscilaciones nacen de bifurcaciones: Hopf las crea pequeñas, las globales las crean o destruyen de golpe.

### 08. Funciones de Lyapunov, conjuntos límite y atractores

La estabilidad sin linealizar con funciones de Lyapunov, el principio de invariancia de LaSalle, los conjuntos ω-límite, la definición de atractor y las cuencas de atracción.

- Funciones de Lyapunov: estabilidad sin resolver (repaso y continuación de «Ecuaciones diferenciales»)
- Construir una función de Lyapunov: energía, formas cuadráticas y ensayo
- El principio de invariancia de LaSalle
- Conjuntos ω-límite y α-límite
- Atractores y cuencas de atracción
- Estimar la cuenca: hasta dónde llega la estabilidad

**Laboratorios**

- Superficie de Lyapunov: mira la función como un cuenco y las órbitas bajando por él
- LaSalle: encuentra el conjunto donde la derivada se anula y mira a qué converge el sistema
- Cuencas de atracción: colorea cada condición inicial según el atractor al que llega
- El ω-límite: sigue una órbita mucho tiempo y mira qué conjunto termina dibujando

**Prácticas**

- Colorear en Python la cuenca de atracción de un sistema con dos atractores integrando una malla de condiciones iniciales

**La idea clave:** Una función de Lyapunov prueba la estabilidad sin conocer las soluciones.

## Parte 3 · Mapas y caos

La dinámica discreta, la ruta al caos por duplicación de período, cómo se mide el caos y el atractor de Lorenz.

### 09. Mapas unidimensionales: la telaraña, el mapa logístico y la duplicación de período

Los mapas de la recta, puntos fijos y su estabilidad, el diagrama de telaraña, el mapa logístico, los ciclos, la cascada de duplicación de período y las constantes de Feigenbaum.

- Mapas: puntos fijos y estabilidad por la derivada
- El diagrama de telaraña
- El mapa logístico de May
- Ciclos y la cascada de duplicación de período
- El diagrama de órbitas y las ventanas periódicas
- Universalidad: las constantes de Feigenbaum
- Del goteo de una canilla al mercurio: la cascada en experimentos

**Laboratorios**

- Telaraña: mueve el parámetro y el punto inicial y mira la convergencia, los ciclos y el caos
- Diagrama de órbitas: barre r en el mapa logístico y mira la cascada y las ventanas
- Zoom a Feigenbaum: acércate a las bifurcaciones sucesivas y mira la razón entre sus distancias
- Ciclos de período 3: busca la ventana y mira nacer el ciclo por una silla-nodo

**Prácticas**

- Dibujar en Python el diagrama de órbitas del mapa logístico y estimar la primera constante de Feigenbaum

**La idea clave:** Una regla tan simple como el mapa logístico pasa del equilibrio al caos duplicando su período.

### 10. Caos: sensibilidad a las condiciones iniciales y exponentes de Lyapunov

Qué es el caos determinista, cómo se mide con el exponente de Lyapunov, la definición de Devaney, la conjugación del mapa logístico con la tienda y por qué no se puede predecir a largo plazo.

- Determinista e impredecible: la sensibilidad a las condiciones iniciales
- El exponente de Lyapunov y el horizonte de predicción
- La definición de caos de Devaney: transitividad, órbitas periódicas densas y sensibilidad
- El mapa de la tienda y la conjugación topológica
- Dinámica simbólica: el desplazamiento
- Período tres implica caos: el teorema de Li y Yorke y el de Sharkovskii

**Laboratorios**

- Dos órbitas casi iguales: sepáralas por 10⁻¹⁰ y mira cuándo dejan de parecerse
- Exponente de Lyapunov: barre el parámetro y mira dónde se vuelve positivo
- La tienda y el logístico: mira cómo la conjugación transforma una órbita en la otra
- Horizonte de predicción: mejora la precisión de la medición y mira cuánto más lejos se predice

**Prácticas**

- Calcular en Python el exponente de Lyapunov del mapa logístico para cada parámetro y compararlo con el diagrama de órbitas

**La idea clave:** Caos es determinismo con sensibilidad: el error inicial crece exponencialmente y acaba con la predicción.

### 11. El sistema de Lorenz: convección, el atractor extraño y el mapa de Lorenz

El modelo de Lorenz de 1963, sus simetrías y puntos fijos, la bifurcación que lo vuelve caótico, el atractor extraño, el mapa de máximos sucesivos y la sincronización de dos sistemas de Lorenz.

- Lorenz en 1963: de la convección a tres ecuaciones
- Propiedades simples: simetría, contracción del volumen y puntos fijos
- La bifurcación de Hopf subcrítica y el nacimiento del caos
- El atractor extraño
- El mapa de Lorenz: los máximos sucesivos de z
- La rueda hidráulica caótica y la sincronización con cifrado

**Laboratorios**

- El atractor en 3D: gira la figura y mueve ρ para ver los puntos fijos, la transición y el atractor
- Dos trayectorias cercanas: mira cuánto tardan en separarse sobre el atractor
- El mapa de Lorenz: dibuja cada máximo de z contra el siguiente y mira la tienda que aparece
- Sincronización: acopla dos sistemas de Lorenz y mira cómo el receptor copia al emisor

**Prácticas**

- Integrar en Python el sistema de Lorenz, dibujar el atractor y construir el mapa de máximos sucesivos

**La idea clave:** Tres ecuaciones deterministas bastan para un movimiento que nunca se repite ni se puede predecir a largo plazo.

### 12. Fractales y atractores extraños: dimensión, Hénon y la herradura de Smale

El conjunto de Cantor, la dimensión de conteo de cajas y la de correlación, el mapa de Hénon, el estiramiento y el plegado, la herradura de Smale y los atractores extraños en general.

- El conjunto de Cantor y la autosimilitud
- Dimensiones fractales: conteo de cajas y correlación
- Estirar y plegar: el mecanismo del atractor extraño
- El mapa de Hénon
- La herradura de Smale
- El atractor de Rössler y el péndulo forzado

**Laboratorios**

- Cantor: construye el conjunto nivel por nivel y mira cómo cambian la longitud y la dimensión
- Conteo de cajas: cubre una figura con cajas cada vez más pequeñas y lee la dimensión en la pendiente
- Hénon: itera el mapa y haz zoom en el atractor para ver la estructura que se repite
- La herradura: estira y pliega un cuadrado varias veces y mira qué puntos no escapan nunca

**Prácticas**

- Estimar en Python la dimensión de conteo de cajas del atractor de Hénon

**La idea clave:** Un atractor extraño estira y pliega: por eso es fractal y por eso es caótico.

## Parte 4 · Más allá

La sincronización, los sistemas acoplados y las aplicaciones en ciencia, ingeniería, economía y datos.

### 13. Osciladores acoplados y sincronización: del péndulo de Huygens al modelo de Kuramoto

Las oscilaciones en el toro, el acoplamiento de fases, el anclaje de frecuencias, las lenguas de Arnold y la sincronización espontánea de muchos osciladores.

- Los relojes de Huygens y la sincronización
- Flujos en el círculo y el oscilador no uniforme
- Dos osciladores acoplados: el toro y el anclaje de fases
- Las lenguas de Arnold
- El modelo de Kuramoto y la transición a la sincronía
- Luciérnagas, neuronas, redes eléctricas y puentes

**Laboratorios**

- Dos osciladores: cambia el acoplamiento y la diferencia de frecuencias y mira cuándo se anclan
- Lenguas de Arnold: barre frecuencia y acoplamiento y mira las regiones de anclaje
- Kuramoto: sube el acoplamiento de cien osciladores y mira aparecer la sincronía
- Flujo en el círculo: mueve el parámetro y mira la silla-nodo que detiene la rotación

**Prácticas**

- Simular en Python el modelo de Kuramoto y medir el parámetro de orden en función del acoplamiento

**La idea clave:** Muchos osciladores débilmente acoplados pueden ponerse de acuerdo sin que nadie los dirija.

### 14. Aplicaciones: epidemias, ecología, economía, ingeniería y datos

Los sistemas dinámicos en modelos reales: epidemias SIR, ecología, ciclos económicos y dinámica de sistemas, control, reconstrucción de atractores a partir de datos con el teorema de Takens y el aprendizaje de la dinámica.

- Epidemias: el modelo SIR, el umbral y la inmunidad de grupo
- Ecología: depredadores, competencia y caos en poblaciones
- Economía y dinámica de sistemas (la versión para empresas, en «Teoría de sistemas»)
- Ingeniería: control, estabilidad y el control del caos
- Del dato al sistema: el teorema de inmersión de Takens
- Aprender la dinámica de los datos: SINDy y redes neuronales

**Laboratorios**

- SIR: mueve la tasa de contagio y la de recuperación y mira el umbral de la epidemia
- Takens: reconstruye un atractor con una sola serie y sus retardos
- Controlar el caos: aplica pequeños empujones en el momento justo y estabiliza una órbita inestable
- Ciclos económicos: mueve los parámetros de un modelo de inventarios y mira la oscilación

**Prácticas**

- Reconstruir en Python el atractor de Lorenz a partir de una sola coordenada con coordenadas de retardo

**La idea clave:** Los mismos objetos geométricos (puntos fijos, ciclos, bifurcaciones y atractores) aparecen en todas las ciencias.

---

# Qué es un sistema dinámico: estado, regla y órbitas

*Un péndulo, una población de conejos, un láser y el tiempo de mañana tienen algo en común: basta saber cómo están ahora y con qué regla cambian para que su futuro quede fijado. Este capítulo da nombre a las piezas (estado, regla, órbita), distingue el tiempo continuo del discreto, clasifica las órbitas, demuestra la propiedad de grupo del flujo y cambia la pregunta del curso: no «cuál es la fórmula», sino «qué forma tienen los caminos».*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html.

El material de Matemática está en proceso de curado: puede tener errores.

Suelta un péndulo desde cierta altura. Va y viene, y dentro de un minuto seguirá haciendo algo que ya estaba decidido cuando lo soltaste. ¿Qué había que saber en ese instante para predecirlo? No basta la posición: un péndulo que pasa por abajo quieto y otro que pasa por abajo muy rápido tienen futuros distintos. Hacen falta dos números, el ángulo y la velocidad, y una ley que diga cómo cambian. Con eso, todo lo demás queda fijado.

Esa es la idea de un **sistema dinámico** (*dynamical system*): un conjunto de situaciones posibles y una regla que dice cómo se pasa de una a la siguiente. El curso estudia qué hacen esos sistemas a la larga: si se detienen, si oscilan, si cambian de golpe cuando se mueve un parámetro o si se vuelven impredecibles aunque sean **deterministas** (*deterministic*: sin azar, el estado de hoy fija todo el futuro).

Se supone lo de [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html) (sistemas lineales y plano de fase), la regla de la cadena de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html) y los valores propios de [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html).

## Estado, espacio de estados y regla de evolución

> **Imagínalo así.** Una partida de ajedrez guardada. Para seguirla no hace falta la historia de las jugadas: basta la posición de las piezas, de quién es el turno y unos pocos datos más (si todavía se puede enrocar, por ejemplo). Eso es el **estado**: lo mínimo que hay que recordar para que el futuro dependa solo de ello. La regla del juego dice a qué estados se puede pasar; en un sistema determinista, dice a **uno** solo.

**Definición 1.1** (estado, espacio de estados y regla). El **estado** (*state*) de un sistema es la información que, junto con la regla, determina todo su futuro. El **espacio de estados** (*state space* o *phase space*, también espacio de fases) es el conjunto $X$ de todos los estados posibles. La **regla de evolución** (*evolution rule*) es la que, dado el estado actual, dice cuál es el estado después de un tiempo dado.

El estado de un péndulo es el par $(\theta,\omega)$, ángulo y velocidad angular. El de una población que crece sin edades ni estaciones es un número $x$. El de tres planetas son $18$ números (posición y velocidad de cada uno en el espacio).

**Observación 1.2** (La galería). **El péndulo** (entra aquí; vuelve en el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html), en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) y, forzado, en el [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html)): $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-b\,\omega$, con $b=0$ sin rozamiento y $b=0{,}2$ con él, y energía $E=\tfrac12\omega^2-\cos\theta$.

El tiempo está medido en unidades en las que las oscilaciones muy pequeñas tardan $2\pi$. La prima es la derivada respecto del tiempo: $\theta'=d\theta/dt$.

*Diagrama: **Estado, regla y órbita.** Tres paneles de izquierda a derecha: el péndulo con su ángulo y su velocidad (el estado), la regla $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta$ (hacia dónde se mueve cada estado) y el plano $(\theta,\omega)$ con la órbita que resulta. El círculo con un punto en el origen es el reposo abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-1))

¿Por qué la velocidad entra en el estado? Porque la ley de Newton es de segundo orden: $\theta''=-\operatorname{sen}\theta$ da la **aceleración**, y para fijar la solución se necesitan la posición y la velocidad iniciales. Con $\omega=\theta'$ esa ecuación de segundo orden se convierte en un sistema de primer orden:

$$
\mathbf x'=\mathbf f(\mathbf x),\qquad \mathbf x=(\theta,\omega),\qquad \mathbf f(\theta,\omega)=(\omega,\,-\operatorname{sen}\theta).\tag{1.1}
$$

El **campo vectorial** (*vector field*) $\mathbf f$ pone una flecha en cada punto del espacio de estados: la velocidad con la que se mueve un sistema que está ahí. Cualquier ecuación de orden $k$ se reescribe así, con las derivadas hasta orden $k-1$ como coordenadas. Y si la regla depende del reloj, $x'=f(x,t)$ (sistema **no autónomo**, *non-autonomous*), basta agregar el tiempo al estado, $s'=1$, para volver a un sistema **autónomo** (*autonomous*). En este curso, salvo aviso, la regla no depende de la hora.

Un solo estado inicial produce una **órbita** (*orbit*): el camino que recorre en el espacio de estados. La misma información se ve también como **soluciones**: cada coordenada contra el tiempo.

*Diagrama: **Dos maneras de mirar lo mismo.** Arriba, la órbita del péndulo sin rozamiento que sale de $\theta=2$, $\omega=0$, una curva cerrada. Abajo, $\theta(t)$ (continua) y $\omega(t)$ (a guiones). Una vuelta a la curva es un período, $8{,}35$: la curva dice **por dónde** pasa el sistema y las gráficas dicen **cuándo**.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-2))

> **Laboratorio interactivo: El espacio de estados: mueve la condición inicial de un péndulo y mira la órbita en el plano y la solución en el tiempo**
>
> Toca o arrastra en el plano, o usa los deslizadores $\theta_0$ y $\omega_0$. El dibujo del péndulo muestra el estado en el instante $t$, el plano la órbita entera sobre el **campo de direcciones** (*direction field*: una flechita en cada punto que indica hacia dónde se mueve el estado) y abajo las soluciones; «Animar» deja correr el tiempo. Arranca en $(2,0)$. Prueba a subir $\omega_0$ hasta que el péndulo dé la vuelta, y después activa el rozamiento: desde $(2,0)$ con $b=0{,}2$, en $t=10$ el estado es $(-0{,}523522;\,-0{,}359901)$.
>
> Toca o arrastra en el plano para elegir el estado inicial (θ₀, ω₀), o usa los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-lab-1

Sin rozamiento, el período depende de la amplitud: $6{,}295169$ al soltarlo a $10^\circ$ (casi $2\pi$), $7{,}416299$ a $90^\circ$, $15{,}326968$ a $170^\circ$ y $24{,}511115$ a $179^\circ$. La fórmula exacta es una **integral elíptica** (*elliptic integral*: una integral sin fórmula elemental, que se calcula con tablas o con computador) que se deduce en el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html). Fíjate en que la geometría ya dice bastante sin ninguna fórmula: las órbitas cerradas son movimientos que se repiten y las que avanzan sin cerrarse son el péndulo dando vueltas.

## Tiempo continuo y tiempo discreto: flujos y mapas

El reloj de un sistema puede correr de dos maneras. En el péndulo, el tiempo es un número real y el estado cambia sin saltos. En una población de insectos que nacen en primavera y mueren antes de la siguiente, solo importa la generación $n=0,1,2,\dots$

**Definición 1.3** (flujo y mapa). Un **flujo** (*flow*) en $X$ es una función continua $\varphi:\mathbb R\times X\to X$, escrita $\varphi_t(x)$, tal que $\varphi_0(x)=x$ y $\varphi_{t+s}(x)=\varphi_t(\varphi_s(x))$ para todo $t,s\in\mathbb R$. Si solo se pide para $t,s\ge0$ se llama **semiflujo** (*semiflow*). Un **mapa** (*map*) es una función $f:X\to X$; el estado en el paso $n$ es $x_n=f^n(x_0)$, donde $f^n$ es $f$ compuesta $n$ veces (no una potencia) y $x_{n+1}=f(x_n)$.

El número $\varphi_t(x)$ es el estado, a los $t$ segundos, de un sistema que arrancó en $x$. Para un flujo que sale de una ecuación $x'=f(x)$, $\varphi_t(x_0)$ es el valor en $t$ de la solución con $x(0)=x_0$. La condición $\varphi_{t+s}=\varphi_t\circ\varphi_s$ se llama **propiedad de grupo** (*group property*), y la siguiente sección la demuestra.

**Ejemplo 1.4** (la población continua y la población por generaciones). La **logística** continua $x'=rx(1-x/K)$ dice: la tasa de crecimiento por individuo, $r(1-x/K)$, baja al acercarse a la capacidad $K$. Con $r=K=1$ y $x(0)=0{,}1$, la solución es $x(t)=1/(1+9e^{-t})$, con $x(2)=0{,}450853$ y $x(5)=0{,}942826$.

Si la población vive por generaciones, una regla análoga es el mapa $x_{n+1}=r\,x_n(1-x_n)$, donde $x_n\in[0,1]$ es la población como fracción de su máximo. Con $r=3{,}2$, desde casi cualquier $x_0\in(0,1)$ termina alternando entre $0{,}513045$ y $0{,}799455$.

**Observación 1.5** (La galería). **La logística** $x'=rx(1-x/K)$ (entra aquí; vuelve en los caps. [2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html) y [3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html)) y **el logístico discreto** $x_{n+1}=rx_n(1-x_n)$ (se presenta aquí; se estudia en el [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html) y vuelve en los caps. [10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html) y [14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)). La letra $r$ se repite, pero no significa lo mismo en los dos.

*Diagrama: **Flujo contra mapa.** Arriba, la logística continua: sube sin darse nunca la vuelta. Abajo, el mapa logístico con $r=3{,}2$: salta por encima y por debajo, y acaba en un vaivén de dos valores. Un flujo en la recta no puede hacer eso (lo demuestra el [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html)); un mapa sí.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-3))

> **Laboratorio interactivo: Flujo o mapa: compara una población que cambia continuamente con una que cambia por generaciones**
>
> La población inicial es la misma en los dos. Mueve la tasa del flujo y la del mapa por separado. Arranca con $x_0=0{,}1$, flujo $r=1$ (la lectura da $x(2)=0{,}450853$ y $x(5)=0{,}942826$) y mapa $r=3{,}2$ (ciclo de período 2). Sube la del mapa hacia $3{,}5$ y $4$ y compara con lo que hace el flujo al subir la suya. La casilla mira el flujo una vez por unidad de tiempo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-lab-2

La casilla muestra una relación importante: si se mira un flujo cada cierto tiempo $\tau>0$, se obtiene el mapa $f=\varphi_\tau$, el **mapa de tiempo** $\tau$ (*time-$\tau$ map*). No todos los mapas salen así. Un mapa de ese tipo es invertible, con inversa $\varphi_{-\tau}$, y el logístico no lo es: $x$ y $1-x$ tienen la misma imagen. Esa libertad de doblar el espacio de estados es la que permite a un mapa de una sola variable ser caótico; un flujo en la recta no puede serlo.

|  | Flujo | Mapa |
|---|---|---|
| Tiempo | $t\in\mathbb R$ | $n=0,1,2,\dots$ |
| Regla | $\mathbf x'=\mathbf f(\mathbf x)$ | $\mathbf x_{n+1}=\mathbf f(\mathbf x_n)$ |
| Órbita | curva | sucesión de puntos |
| Se puede volver atrás | sí, si el flujo está definido | solo si $f$ es invertible |
| Ejemplos | péndulo, logística continua | logístico discreto, interés compuesto |

## Órbitas, puntos fijos, órbitas periódicas y conjuntos invariantes

**Definición 1.6** (órbita, punto fijo y órbita periódica). La **órbita** de $x$ es $\mathcal O(x)=\{\varphi_t(x):t\in\mathbb R\}$ en un flujo y $\{f^n(x):n\ge0\}$ en un mapa (la **órbita hacia adelante**, *forward orbit*). Un **punto fijo** (*fixed point*, también equilibrio, *equilibrium*) es un $x^*$ que no se mueve: $\varphi_t(x^*)=x^*$ para todo $t$, o $f(x^*)=x^*$. Un punto $x$ es **periódico** (*periodic*) si $\varphi_T(x)=x$ para algún $T>0$, o $f^p(x)=x$ para algún $p\ge1$; el menor $T$ o $p$ es su **período** (*period*), cuando $x$ no es fijo.

Para $x'=f(x)$, un punto es fijo exactamente cuando $f(x^*)=0$: la velocidad es cero. En el péndulo eso pide $\omega=0$ y $\operatorname{sen}\theta=0$: abajo ($\theta=0$) y arriba ($\theta=\pi$), y sus copias cada $2\pi$. Para un mapa la condición es $f(x^*)=x^*$, no $f(x^*)=0$: para el logístico, $x^*=0$ y $x^*=1-1/r$.

En un flujo solo hay tres clases de órbitas.

**Teorema 1.7** (las tres clases de órbitas de un flujo). Sea $\varphi$ un flujo en $X\subseteq\mathbb R^n$ y $x\in X$. Ocurre exactamente una de estas tres cosas: (a) $x$ es fijo; (b) $x$ es periódico y no fijo, y existe un período mínimo $T>0$ (la órbita es una curva cerrada); (c) la aplicación $t\mapsto\varphi_t(x)$ es inyectiva: la órbita nunca repite un estado.

**Demostración · [Teorema 1.7](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-tres).** Sea $P=\{t\in\mathbb R:\varphi_t(x)=x\}$. Es un subgrupo de $\mathbb R$: contiene al $0$; si $s,t\in P$, $\varphi_{s+t}(x)=\varphi_s(\varphi_t x)=\varphi_s(x)=x$; y si $t\in P$, $x=\varphi_{-t}(\varphi_t x)=\varphi_{-t}(x)$. Es cerrado porque $t\mapsto\varphi_t(x)$ es continua.

Sea $T=\inf\{t\in P:t>0\}$ (infinito si no hay ninguno). Si $T=\infty$, $P=\{0\}$. Si $0<T<\infty$, $T\in P$ por ser cerrado, y para $t\in P$ se escribe $t=kT+r$ con $k$ entero y $0\le r<T$; entonces $r=t-kT\in P$, así que $r=0$ por ser $T$ el ínfimo: $P=T\mathbb Z$. Si $T=0$, hay elementos positivos de $P$ tan pequeños como se quiera, sus múltiplos enteros forman un conjunto denso en $\mathbb R$ y, como $P$ es cerrado, $P=\mathbb R$.

Los tres casos son (a) $P=\mathbb R$, (b) $P=T\mathbb Z$ y (c) $P=\{0\}$. En (c), si $\varphi_a(x)=\varphi_b(x)$, aplicando $\varphi_{-a}$ queda $\varphi_{b-a}(x)=x$, así que $b=a$. $\blacksquare$

∎

En un mapa hay más variedad: una órbita puede llegar a un ciclo sin estar en él desde el principio (es **eventualmente periódica**, *eventually periodic*), porque dos estados distintos pueden tener la misma imagen.

*Diagrama: **Formas de las órbitas.** Arriba, las tres clases de un flujo: punto fijo, curva cerrada y curva que no vuelve a pasar. Abajo, en un mapa: un punto fijo, un ciclo de período 3 que salta entre tres puntos y una órbita que escapa.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-4))

> **Laboratorio interactivo: Órbitas de un mapa: itera una regla simple desde distintos puntos y mira puntos fijos, ciclos y escapes**
>
> Elige la regla y mueve el parámetro y $x_0$. Los arcos sobre la recta son los saltos; abajo, los valores contra $n$; «Un paso más» avanza de a uno. La lectura da los primeros valores, a dónde va la órbita a la larga y los puntos fijos. Arranca en el logístico con $r=3{,}2$ y $x_0=0{,}2$. Prueba después $x^2+c$ con $c=-1$ desde $x_0=0{,}5$ y desde $x_0=2$, y $\cos x$ desde cualquier punto.
>
> Punto fijo lleno: los vecinos se le acercan. Hueco: se alejan.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-lab-3

Con las reglas del laboratorio se ve lo que se puede esperar de una órbita. A veces converge. Y si converge, su límite no es cualquiera.

**Proposición 1.8** (el límite de una órbita de un mapa es un punto fijo). Sea $f$ continua en $X\subseteq\mathbb R^n$. Si $x_n=f^n(x_0)\to L$ con $L\in X$, entonces $f(L)=L$.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-limite-mapa).** Por continuidad, $f(x_n)\to f(L)$. Pero $f(x_n)=x_{n+1}\to L$. Los límites son únicos, así que $f(L)=L$. $\blacksquare$

∎

Con $\cos x$, todas las órbitas convergen a $0{,}739085$, la única solución de $\cos x=x$: lo que encuentras al apretar muchas veces la tecla «cos» de una calculadora en radianes.

### La leyenda del retrato de fase

El **retrato de fase** (*phase portrait*) es el dibujo del espacio de estados con sus órbitas más importantes y sus puntos fijos. Todo el curso lo dibuja igual, en figuras y laboratorios. Estas marcas no hace falta entenderlas todavía: cada una se explica en su capítulo. El color siempre va acompañado de una forma o un rótulo.

*Diagrama: **La leyenda del curso.** Punto fijo **estable** (*stable*; los estados cercanos se quedan cerca y, en este dibujo, se le acercan), círculo lleno; **inestable** (*unstable*; se alejan), círculo hueco; **silla** (*saddle*: se acercan por unas direcciones y se alejan por otras), hueco con cruz; **semiestable** (*semi-stable*), medio lleno; **centro** (*center*: rodeado de órbitas cerradas), hueco con punto. Las órbitas llevan flecha y el campo de direcciones va en gris. Las **variedades** (*manifolds*, curvas formadas por órbitas), las ramas de bifurcación y los **ciclos límite** (*limit cycles*, órbitas cerradas a las que se acercan otras) aparecen en los caps. [4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html), [3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html) y [6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-5))

### Conjuntos invariantes

**Definición 1.9** (conjunto invariante). Un conjunto $A\subseteq X$ es **invariante** (*invariant set*) bajo un flujo si $\varphi_t(A)=A$ para todo $t\in\mathbb R$, y **positivamente invariante** (*positively invariant*) si $\varphi_t(A)\subseteq A$ para todo $t\ge0$. Para un mapa, $f(A)\subseteq A$ es invariancia hacia adelante.

Un conjunto invariante es una unión de órbitas completas: un punto fijo, una órbita periódica, el plano entero o una región de la que no se puede salir ni entrar. En el péndulo sin rozamiento, cada nivel de energía $\{E=c\}$ es invariante. Con rozamiento, la energía baja:

**Proposición 1.10** (la energía del péndulo no sube). En el péndulo, $\dfrac{dE}{dt}=-b\,\omega^2$ a lo largo de las soluciones. Por tanto, si $b=0$, $E$ es constante; si $b>0$, $E$ no aumenta y los conjuntos $\{E\le c\}$ son positivamente invariantes.

**Demostración · [Proposición 1.10](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-energia).** Por la regla de la cadena, $E'=\omega\,\omega'+\operatorname{sen}(\theta)\,\theta'=\omega(-\operatorname{sen}\theta-b\omega)+\operatorname{sen}(\theta)\,\omega=-b\,\omega^2\le0$. Con $b=0$ la derivada es cero. Con $b>0$, $E(\varphi_t x)\le E(x)$ para $t\ge0$, así que si $E(x)\le c$ también $E(\varphi_t x)\le c$. $\blacksquare$

∎

*Diagrama: **El retrato del péndulo.** Arriba, sin rozamiento: centro en el origen, sillas en $\pm\pi$, órbitas cerradas (**libración**, *libration*: ir y venir), la **separatriz** (*separatrix*, $E=1$, a guiones) y, fuera de ella, **rotación**. Abajo, con $b=0{,}2$: el origen atrae, y la región sombreada $E\le0{,}5$ atrapa todo lo que entra.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-6))

## La propiedad de grupo del flujo y la existencia y unicidad (repaso de «Ecuaciones diferenciales»)

Para que una ecuación $x'=f(x)$ defina un flujo, cada estado inicial debe producir **una** solución y esa solución debe existir. La prueba se hace en Ecuaciones diferenciales; aquí se enuncia.

**Teorema 1.11** (existencia y unicidad (Picard-Lindelöf)). Sea $f:U\to\mathbb R^n$ de clase $C^1$ (basta que sea **localmente Lipschitz**, *locally Lipschitz*: cerca de cada punto, $\|f(x)-f(y)\|\le L\|x-y\|$) en un abierto $U\subseteq\mathbb R^n$. Para cada $x_0\in U$ hay una única solución de $x'=f(x)$, $x(0)=x_0$, definida en un **intervalo maximal** (*maximal interval*) abierto $I_{x_0}$ que contiene al $0$. Además, si la solución se queda en un **compacto** (*compact*: cerrado y acotado) contenido en $U$ para todo $t\ge0$ de su intervalo, está definida para todo $t\ge0$. La solución $\varphi(t,x_0)$ depende continuamente de $(t,x_0)$.

La referencia es [el teorema de Picard-Lindelöf](https://en.wikipedia.org/wiki/Picard%E2%80%93Lindel%C3%B6f_theorem). Si todas las soluciones existen para todo $t\in\mathbb R$, el campo define un flujo, y lo que hace falta probar es la propiedad de grupo.

**Teorema 1.12** (propiedad de grupo del flujo). Con las hipótesis del [Teorema 1.11](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-eu), si $s\in I_x$ e $y=\varphi(s,x)$, entonces $I_y=I_x-s$ y $\varphi(t,y)=\varphi(t+s,x)$ para todo $t\in I_y$.

**Demostración · [Teorema 1.12](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-grupo).** *Idea:* si se detiene el reloj en $s$ y se vuelve a arrancar desde cero, el sistema no lo nota, porque $f$ no depende del tiempo.

Sea $u(t)=\varphi(t+s,x)$, definida para $t\in I_x-s$. Cumple $u'(t)=f(u(t))$ y $u(0)=y$. Por la unicidad y la maximalidad, $I_x-s\subseteq I_y$ y $\varphi(t,y)=u(t)$ ahí. Para la otra inclusión, $v(t)=\varphi(t-s,y)$ está definida para $t\in I_y+s$, resuelve la ecuación y en $t=s$ vale $y=\varphi(s,x)$. Entonces $v$ y $\varphi(\cdot,x)$ coinciden en $s$, y por unicidad coinciden en todo su intervalo común; juntándolas se obtiene una solución que parte de $x$ definida en $I_x\cup(I_y+s)$, y por la maximalidad de $I_x$, $I_y+s\subseteq I_x$. $\blacksquare$

∎

**Corolario 1.13** (las órbitas no se cruzan). Dos órbitas de $x'=f(x)$ son iguales o no tienen ningún punto en común. En particular, una solución que no es un punto fijo no llega a ningún punto fijo en tiempo finito.

**Demostración · [Corolario 1.13](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-no-cruzan).** Si $\varphi_a(x)=\varphi_b(y)=z$, el [Teorema 1.12](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-grupo) aplicado a $x$ con $s=a$ dice que la órbita de $z$ es la órbita de $x$ (los mismos puntos, con el tiempo corrido), y aplicado a $y$ con $s=b$, que también es la de $y$. Si $x^*$ es fijo, su órbita es $\{x^*\}$; una órbita que contiene a $x^*$ es por tanto $\{x^*\}$. $\blacksquare$

∎

Que las órbitas no se crucen es una restricción muy fuerte en el plano (una curva cerrada encierra lo que tiene dentro) y es la base del [teorema de Poincaré-Bendixson](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html). En tres dimensiones hay sitio para que las órbitas se enreden sin tocarse, y de ahí sale [Lorenz](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html).

*Diagrama: **La propiedad de grupo.** Un disco de estados (negro) se mueve con el péndulo sin rozamiento. Aplicar $\varphi_s$ (azul) y después $\varphi_t$ da exactamente lo mismo que aplicar $\varphi_{t+s}$ de una vez (verde). La curva a guiones es la órbita del centro.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-7))

> **Laboratorio interactivo: El flujo como transformación: mira cómo una región de condiciones iniciales se mueve y se deforma**
>
> En lugar de una condición inicial, toma un disco entero y muévelo con $\varphi_t$. Arrastra su centro, cambia el radio y el tiempo. La lectura mide el área y comprueba la propiedad de grupo: lleva el centro de una vez hasta $s+t$ y en dos tramos. Con rozamiento $b=0{,}2$ el área se multiplica por $e^{-0{,}2t}$ (en $t=5$, por $0{,}3679$); sin rozamiento y en el sistema lineal de la silla se conserva, aunque el disco se estire.
>
> Arrastra en el plano para mover el disco. Contorno a guiones: el disco inicial. Región rellena: su imagen φₜ.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-lab-4

Esa conservación del área, el teorema de Liouville, se demuestra en el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html). Ahora dos ejemplos muestran que las hipótesis del [Teorema 1.11](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-eu) no son adornos.

**Ejemplo 1.14** (x' = x² escapa en tiempo finito). $f(x)=x^2$ es de clase $C^1$, así que hay solución única. Con $x_0>0$, separando variables, $x(t)=\dfrac{x_0}{1-x_0t}$, que tiende a $+\infty$ cuando $t\to1/x_0^-$. Con $x_0=0{,}5$, la solución existe solo para $t<2$: no hay flujo definido para todo tiempo, y $I_{x_0}=(-\infty,1/x_0)$.

**Ejemplo 1.15** (x' = x^(1/3): muchas soluciones desde 0). $f(x)=\sqrt[3]{x}$ es continua pero no es Lipschitz cerca de $0$ ($|f(x)-f(0)|/|x|=|x|^{-2/3}\to\infty$). Con $x(0)=0$, $x\equiv0$ es solución. También lo es, para cualquier $c\ge0$, la función $x(t)=0$ si $t\le c$ y $x(t)=\pm\big(\tfrac23(t-c)\big)^{3/2}$ si $t>c$: en $t>c$, $x'=\pm\big(\tfrac23(t-c)\big)^{1/2}=\sqrt[3]{x}$, y en $t=c$ la derivada es $0$ por los dos lados. Hay infinitas soluciones con el mismo dato inicial.

*Diagrama: **Dos fallos distintos.** Arriba, $x'=x^2$: la solución se va al infinito en $t^*=2$ y ahí termina. Abajo, $x'=x^{1/3}$: desde $0$ salen la solución nula y curvas que despegan cuando quieren.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-8))

> **Laboratorio interactivo: ¿Existe y es única? x' = x² escapa en tiempo finito y x' = x^(1/3) tiene muchas soluciones desde 0**
>
> Elige la ecuación y el valor inicial. Con $x^2$ y $x_0>0$ aparece la asíntota $t^*=1/x_0$; el método de Euler sigue de largo como si nada. Con la raíz cúbica y $x_0=0$, elige cuándo despega la solución y hacia dónde; Euler se queda en $0$ para siempre. Cambia el paso $h$ y compara.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-lab-5

El segundo ejemplo tiene una moraleja práctica: un integrador numérico siempre devuelve **una** respuesta, aunque el problema tenga muchas o ninguna. Revisar las hipótesis es parte del trabajo.

El último resultado del repaso es el análogo continuo de la [Proposición 1.8](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-limite-mapa).

**Teorema 1.16** (si una solución converge, su límite es un punto fijo). Sea $f$ continua en $U$ y $x(t)$ una solución de $x'=f(x)$ definida para $t\ge0$. Si $x(t)\to L$ con $L\in U$ cuando $t\to\infty$, entonces $f(L)=0$.

**Demostración · [Teorema 1.16](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-limite).** Integrando entre $t$ y $t+1$, $x(t+1)-x(t)=\int_t^{t+1}f(x(\tau))\,d\tau=\int_0^1f(x(t+u))\,du$. El lado izquierdo tiende a $L-L=0$. En el derecho, para $t$ grande $x(t+u)$ está tan cerca de $L$ como se quiera, uniformemente en $u\in[0,1]$, y por la continuidad de $f$ en $L$, $f(x(t+u))\to f(L)$ uniformemente. La integral tiende a $f(L)$, así que $f(L)=0$. $\blacksquare$

∎

Ojo con el recíproco: un punto fijo no tiene por qué atraer a nadie (el de arriba del péndulo es una silla). Y sin converger, una solución puede tener otros comportamientos, desde un ciclo hasta el caos.

### Práctica (en la terminal): Integrar el péndulo con solve_ivp y dibujar la órbita y las soluciones en el tiempo

Vas a crear la carpeta de prácticas del curso, `dinamica`, con su entorno virtual, a guardar el módulo del curso y a usarlo. Necesitas Python 3.10 o más reciente. Todas las prácticas del curso usan esta carpeta.

```
# Windows
mkdir $HOME\dinamica
cd $HOME\dinamica
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib sympy

# macOS y Linux
mkdir -p ~/dinamica
cd ~/dinamica
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib sympy
```

1. Guarda este programa como `dinamica.py` dentro de la carpeta. Los demás capítulos lo importan con `from dinamica import integrar, retrato, punto_fijo`.

```
"""Módulo del curso «Sistemas dinámicos y caos»: integrar un sistema y dibujar su retrato de fase.

Uso como módulo:  from dinamica import integrar, retrato, punto_fijo
Uso directo:      python dinamica.py   (dibuja el péndulo: la órbita y las soluciones en el tiempo)
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
from scipy.optimize import fsolve

def integrar(f, x0, T, n=2000):
    """Solución de x' = f(x) desde x0 hasta el tiempo T (negativo: hacia atrás). Devuelve t y x, con una fila por variable."""
    s = solve_ivp(lambda t, x: f(x), (0, T), x0, t_eval=np.linspace(0, T, n), rtol=1e-9, atol=1e-11)
    return s.t, s.y

def punto_fijo(f, semilla):
    """Punto fijo cercano a la semilla y los valores propios de su jacobiano."""
    p = fsolve(f, semilla, xtol=1e-12)
    h = 1e-6
    J = np.column_stack([(np.array(f(p + h * e)) - np.array(f(p - h * e))) / (2 * h) for e in np.eye(len(p))])
    return p, np.linalg.eigvals(J)

def retrato(f, xlim, ylim, inicios=(), T=20, ax=None, titulo=None):
    """Retrato de fase en el plano: el campo de direcciones y las órbitas que salen de `inicios`."""
    ax = ax or plt.gca()
    X, Y = np.meshgrid(np.linspace(*xlim, 21), np.linspace(*ylim, 21))
    U, V = f([X, Y])
    L = np.hypot(U, V)
    L[L == 0] = 1
    ax.quiver(X, Y, U / L, V / L, color="0.7", angles="xy")
    for x0 in inicios:
        t, x = integrar(f, x0, T)
        ax.plot(x[0], x[1], lw=1.5)
        ax.plot(*x0, "k.", ms=5)
    ax.set_xlim(*xlim)
    ax.set_ylim(*ylim)
    if titulo:
        ax.set_title(titulo)
    return ax

if __name__ == "__main__":
    pendulo = lambda x: [x[1], -np.sin(x[0])]
    fig, (a, b) = plt.subplots(1, 2, figsize=(11, 4))
    retrato(pendulo, (-4, 7), (-3, 3), [(0.5, 0), (2, 0), (3, 0), (-4, 2.3)], ax=a, titulo="Órbitas en el plano (θ, ω)")
    t, x = integrar(pendulo, (2, 0), 20)
    b.plot(t, x[0], label="θ(t)")
    b.plot(t, x[1], label="ω(t)")
    b.set_xlabel("t")
    b.legend()
    fig.tight_layout()
    plt.savefig("pendulo.png", dpi=120)
    print("Punto fijo de abajo:", *punto_fijo(pendulo, [0.1, 0]))
    print("Punto fijo de arriba:", *punto_fijo(pendulo, [3, 0]))
    plt.show()
```

2. Ejecútalo con el entorno activado.

```
python dinamica.py
```

En esta máquina imprimió lo siguiente y guardó `pendulo.png`:

```
Punto fijo de abajo: [0. 0.] [0.+1.j 0.-1.j]
Punto fijo de arriba: [3.14159265 0.        ] [ 1.+0.j -1.+0.j]
```

3. En el bloque final, agrega rozamiento: cambia la primera línea por `pendulo = lambda x: [x[1], -np.sin(x[0]) - 0.2 * x[1]]` y añade antes de `plt.show()` la línea `print(integrar(pendulo, (2, 0), 10)[1][:, -1])`. Debe imprimir aproximadamente `[-0.52352 -0.35990]`.

**Qué observar:** los valores propios de abajo son $\pm i$ (un centro: órbitas cerradas) y los de arriba $\pm1$ (una silla). Con rozamiento, las curvas cerradas se abren en espirales que caen al origen, $\theta(t)$ se apaga y el estado en $t=10$ coincide con el del laboratorio 1.

> **En la práctica.** **Integrar es aproximar.** `scipy.integrate.solve_ivp` ofrece métodos como RK45 (Runge-Kutta de orden 4 y 5, el predeterminado), Radau (para sistemas rígidos, con pasos implícitos) y LSODA (que elige solo entre un método para sistemas rígidos y otro para los no rígidos); en Julia están DifferentialEquations.jl y DynamicalSystems.jl. Elegir mal cambia la historia: con paso $0{,}1$ hasta $t=100$ desde $(1,0)$, el péndulo sin rozamiento arranca con energía $-0{,}540302$; el **método de Euler explícito** (*explicit Euler*: usa la pendiente del punto actual) termina en $4{,}539153$ (se inventa energía y el péndulo acaba girando) y el **de Euler simpléctico** (*symplectic Euler*), que actualiza primero $\omega$ y después $\theta$, en $-0{,}524604$. El [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html) explica por qué, y el error de los métodos de Runge-Kutta es materia de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## De Newton a Poincaré: la mirada cualitativa

En 1687 Newton publicó los *Principia*: las leyes del movimiento y la gravitación permiten calcular las órbitas de dos cuerpos con fórmulas cerradas (las elipses de Kepler). Con tres cuerpos, por ejemplo el Sol, la Tierra y la Luna, no apareció ninguna fórmula general, y durante dos siglos la astronomía trabajó con series de perturbaciones.

En los años 1880, Henri Poincaré cambió la pregunta. En lugar de buscar la solución, estudió la **forma** de todas a la vez: dónde hay equilibrios, qué órbitas se cierran, cuáles se acercan a otras. Sus memorias *Sobre las curvas definidas por una ecuación diferencial* (desde 1881) y su trabajo sobre el problema de los tres cuerpos, premiado en 1889 y publicado en 1890, fundaron la **teoría cualitativa** (*qualitative theory*). En ese estudio Poincaré encontró que algunas órbitas podían enredarse de forma extraordinariamente complicada: lo que después se llamó caos.

La idea se extendió. Lyapunov publicó en 1892 su teoría de la estabilidad, que no necesita resolver la ecuación ([cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html)). En los años veinte del siglo XX, van der Pol estudió circuitos que oscilan solos, y Birkhoff publicó en 1927 un libro titulado *Dynamical Systems*. En 1963, Lorenz halló en un modelo de convección de tres ecuaciones que dos condiciones iniciales casi iguales acaban en historias muy distintas ([cap. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html)). En 1976, May mostró que un mapa de una sola línea, el logístico, ya tiene un comportamiento complicadísimo ([cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html)).

El cambio de mirada se resume así:

| Pregunta clásica | Pregunta cualitativa |
|---|---|
| ¿Cuál es la fórmula de $x(t)$? | ¿A dónde va $x(t)$ cuando $t\to\infty$? |
| ¿Cuánto vale el período exacto? | ¿Hay oscilaciones? ¿Son estables? |
| ¿Qué pasa con este dato inicial? | ¿Cómo se reparte el espacio de estados según su destino? |
| ¿Qué pasa con este $r$? | ¿En qué valores de $r$ cambia todo de golpe? |

Las fórmulas no desaparecen: cuando existen, ayudan. Pero la mayoría de las ecuaciones no lineales no tiene ninguna.

## Un mapa de lo que viene: estabilidad, bifurcación y caos

Tres preguntas organizan el curso. **Estabilidad** (*stability*): si aparto un poco el estado, ¿vuelve? **Bifurcación** (*bifurcation*): si muevo un parámetro, ¿en qué valor cambia la cantidad o el tipo de equilibrios y ciclos? **Caos** (*chaos*): si me equivoco un poquito en el estado inicial, ¿cuánto crece ese error?

*Diagrama: **Cómo empezar a estudiar un sistema.** Elegir el estado, escribir la regla, decidir si el tiempo es continuo o discreto, buscar los puntos fijos ($f(x)=0$ o $f(x)=x$), mirar qué hacen los vecinos, qué pasa a largo plazo y qué cambia al mover un parámetro.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-9))

*Diagrama: **El curso en cuatro partes.** Primero la recta (estabilidad y bifurcaciones), después el plano (linealización, energía, ciclos límite, Hopf y Lyapunov), luego mapas y caos (logístico, exponentes de Lyapunov, Lorenz y fractales) y, al final, muchos osciladores y aplicaciones.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#01-diagrama-10))

Si quieres la versión para empresas (existencias, flujos y ciclos causales), está en [Teoría de sistemas](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html).

## Ejercicios

**Ejercicio 1.1** ★☆☆. Escribe como sistema de primer orden, indicando el estado: (a) $x'''=x-x'$; (b) la regla de Fibonacci $u_{n+1}=u_n+u_{n-1}$.

**Pista.** El estado debe contener todo lo que la regla necesita para dar el paso siguiente.

**Solución.** (a) Con $(x,v,a)=(x,x',x'')$: $x'=v$, $v'=a$, $a'=x-v$. (b) El estado es $(u_n,u_{n-1})$ y el mapa es $(p,q)\mapsto(p+q,\,p)$, lineal en el plano.

**Ejercicio 1.2** ★☆☆. Para $x'=-x$, halla el flujo, comprueba la propiedad de grupo y describe todas las órbitas.

**Pista.** La solución con $x(0)=x_0$ es $x_0e^{-t}$.

**Solución.** $\varphi_t(x)=xe^{-t}$; $\varphi_t(\varphi_s x)=xe^{-s}e^{-t}=xe^{-(t+s)}=\varphi_{t+s}(x)$. Hay tres órbitas: $\{0\}$ (punto fijo), $(0,\infty)$ y $(-\infty,0)$; las dos últimas nunca llegan a $0$ en tiempo finito y lo tienen como límite cuando $t\to\infty$.

**Ejercicio 1.3** ★★☆. Para la logística con $r=K=1$, comprueba que $\varphi_t(x)=\dfrac{xe^t}{1+x(e^t-1)}$ cumple la propiedad de grupo en $[0,1]$.

**Pista.** Llama $y=\varphi_s(x)$ y calcula $\varphi_t(y)$ multiplicando numerador y denominador por $1+x(e^s-1)$.

**Solución.** Sea $D=1+x(e^s-1)$ e $y=xe^s/D$. Entonces $\varphi_t(y)=\dfrac{ye^t}{1+y(e^t-1)}=\dfrac{xe^{s+t}}{D+xe^s(e^t-1)}$, y $D+xe^s(e^t-1)=1-x+xe^{s+t}=1+x(e^{t+s}-1)$. Queda $\varphi_{t+s}(x)$.

**Ejercicio 1.4** ★★☆. Demuestra que en el logístico discreto con $r=3{,}2$ los puntos de un ciclo de período 2 son las raíces de $r^2x^2-r(r+1)x+(r+1)=0$, y calcúlalos.

**Pista.** Los puntos de período 2 cumplen $f(f(x))=x$; ese polinomio de grado 4 contiene a los dos puntos fijos como factores.

**Solución.** Si $p=f(q)$ y $q=f(p)$ con $p\ne q$, restando: $q-p=f(p)-f(q)=r(p-q)(1-p-q)$, luego $p+q=1+1/r$. Sumando: $p+q=r(p+q-p^2-q^2)$, y con $p^2+q^2=(p+q)^2-2pq$ queda $pq=\dfrac{(r+1)}{r^2}$. Entonces $p,q$ son raíces de $x^2-(1+1/r)x+(r+1)/r^2=0$, que multiplicada por $r^2$ es la del enunciado. Con $r=3{,}2$: $x=\dfrac{4{,}2\pm\sqrt{0{,}84}}{6{,}4}$, es decir $0{,}513045$ y $0{,}799455$.

**Ejercicio 1.5** ★★☆. Para $f(x)=x^2-1$: halla los puntos fijos y el ciclo de período 2, y demuestra que si $x_0>\frac{1+\sqrt5}2$ la órbita tiende a $+\infty$.

**Pista.** Si $x_0$ es mayor que el punto fijo positivo, $f(x_0)>x_0$. Usa la [Proposición 1.8](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-limite-mapa).

**Solución.** Los puntos fijos son $\frac{1\pm\sqrt5}2$ ($1{,}618034$ y $-0{,}618034$) y el ciclo es $\{0,-1\}$. Sea $\phi=1{,}618034\ldots$ y $x_0>\phi$. Como $x^2-x-1>0$ para $x>\phi$, $x_{n+1}>x_n>\phi$: la sucesión es creciente. Si fuera acotada convergería a un $L>\phi$, que por la [Proposición 1.8](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-limite-mapa) sería fijo, y no hay ninguno mayor que $\phi$. Luego $x_n\to\infty$.

**Ejercicio 1.6** ★★☆. Demuestra que si $A$ es invariante bajo un flujo en $X$, su complemento $X\setminus A$ también lo es.

**Pista.** El flujo es invertible: $\varphi_{-t}$ deshace a $\varphi_t$.

**Solución.** Sea $x\notin A$ y $t\in\mathbb R$. Si $\varphi_t x\in A$, como $\varphi_{-t}(A)=A$, $x=\varphi_{-t}(\varphi_t x)\in A$, contradicción. Así $\varphi_t(X\setminus A)\subseteq X\setminus A$ para todo $t$, y aplicando lo mismo a $-t$ se obtiene la igualdad.

**Ejercicio 1.7** ★★☆. El flujo de $x'=x^2$ es $\varphi_t(x)=x/(1-tx)$ donde está definido. Comprueba la propiedad de grupo y describe el dominio $I_x$.

**Pista.** Calcula $\varphi_t(y)$ con $y=x/(1-sx)$ y mira qué denominadores deben ser positivos.

**Solución.** Con $y=x/(1-sx)$, $\varphi_t(y)=\dfrac{y}{1-ty}=\dfrac{x}{1-sx-tx}=\varphi_{t+s}(x)$. $I_x$ es $\{t:1-tx>0\}$: $(-\infty,1/x)$ si $x>0$, $(1/x,\infty)$ si $x<0$ y todo $\mathbb R$ si $x=0$. Así $I_y=I_x-s$, como dice el [Teorema 1.12](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-grupo).

**Ejercicio 1.8** ★★★. La [Proposición 1.8](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html#sd01-limite-mapa) pide que $f$ sea continua. Da un mapa de $[0,1]$ en $[0,1]$ con una órbita que converja a un punto que **no** es fijo.

**Pista.** Toma $x\mapsto x/2$ y cambia su valor en un solo punto.

**Solución.** Sea $f(x)=x/2$ si $x\ne0$ y $f(0)=1$. Desde $x_0=1$ la órbita es $x_n=2^{-n}\to0$, pero $f(0)=1\ne0$. La continuidad en el límite es esencial.

## Con la IA

### Prompt para la IA: Ponme a prueba: estado y órbitas

```
Descríbeme un fenómeno (una cuenta de ahorro, un resorte, una epidemia, un semáforo, un ascensor). Yo diré cuál es su estado, su espacio de estados, su regla y si es un flujo o un mapa. Corrige cada respuesta y dime si falta información en el estado o si sobra.
```

### Prompt para la IA: Revisa mi demostración sobre órbitas

```
Voy a escribir por qué dos órbitas de x' = f(x) no se cruzan, o por qué el límite de una solución es un punto fijo. Señala el primer paso no justificado (en especial si uso unicidad sin tener sus hipótesis) sin darme la demostración correcta.
```

## La idea clave

Un sistema dinámico es un espacio de estados y una regla. Cada estado inicial traza una órbita, y conocer el sistema es saber qué forma tienen las órbitas: cuáles son puntos fijos, cuáles se cierran, cuáles escapan y cómo se reparten. La fórmula de las soluciones, cuando existe, es un caso feliz; cuando no, la geometría sigue ahí. **Un sistema dinámico se estudia por la geometría de sus órbitas, no por la fórmula de sus soluciones.**

## Pruébate

### Pruébate

- **¿Por qué el estado de un péndulo tiene dos números y no uno?**
  Respuesta: La ley es de segundo orden: con el mismo ángulo, distintas velocidades dan futuros distintos.
- **¿Qué distingue un flujo de un mapa?**
  Respuesta: El tiempo: real y continuo en un flujo, entero en un mapa.
- **¿Cuándo es fijo un punto de $x'=f(x)$ y uno de $x_{n+1}=f(x_n)$?**
  Respuesta: Cuando $f(x^*)=0$ y cuando $f(x^*)=x^*$.
- **¿Cuáles son las tres clases de órbitas de un flujo?**
  Respuesta: Punto fijo, órbita periódica y órbita que nunca repite un estado.
- **¿Pueden cruzarse dos órbitas de $x'=f(x)$ con $f$ de clase $C^1$?**
  Respuesta: No: por unicidad, si comparten un punto son la misma órbita.
- **¿Qué falla en $x'=x^2$ y en $x'=x^{1/3}$?**
  Respuesta: En la primera la solución deja de existir en tiempo finito; en la segunda, desde 0 hay muchas, porque $f$ no es Lipschitz ahí.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de recurrencia de Poincaré, y por qué parece contradecir la experiencia de que un gas no vuelve solo a la botella?
   Pista: busca «Poincaré recurrence theorem» y «paradoja de Zermelo».
2. ¿Cómo se define el estado de una ecuación con demora, como $x'(t)=-x(t-1)$, y por qué el espacio de estados tiene dimensión infinita?
   Pista: busca «delay differential equation state space».
3. ¿Qué es un autómata celular y en qué sentido es un sistema dinámico?
   Pista: busca «cellular automaton dynamical system».
4. ¿Qué es un grupo de transformaciones y qué otros «flujos» aparecen en geometría?
   Pista: busca «one-parameter group» y «geodesic flow».

## Para saber más

### Para saber más

- [Dynamical system](https://en.wikipedia.org/wiki/Dynamical_system) · la definición general, con flujos, mapas e historia, en inglés
- [Dynamical systems en Scholarpedia](http://www.scholarpedia.org/article/Dynamical_systems) · una introducción escrita por especialistas, en inglés
- [Phase space](https://en.wikipedia.org/wiki/Phase_space) · el espacio de estados en mecánica y en otras áreas, en inglés
- [Picard–Lindelöf theorem](https://en.wikipedia.org/wiki/Picard%E2%80%93Lindel%C3%B6f_theorem) · existencia y unicidad, con su demostración por iteración, en inglés
- [Pendulum (mechanics)](https://en.wikipedia.org/wiki/Pendulum_%28mechanics%29) · el péndulo, su período exacto y la separatriz, en inglés
- [Henri Poincaré en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Poincare/) · la vida y el trabajo de Poincaré, en inglés
- [scipy.integrate.solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · el integrador de la práctica y sus métodos, en inglés
- [DynamicalSystems.jl](https://juliadynamics.github.io/DynamicalSystems.jl/dev/) · biblioteca de Julia para explorar sistemas no lineales, en inglés

---

# Flujos en la recta: puntos fijos, estabilidad y potencial

*Una población de peces que se desploma después de décadas de capturas, un láser que se enciende de repente al subir la corriente: los dos se describen con una sola variable y una ecuación x' = f(x). En la recta no hace falta resolverla. Basta dibujar el signo de f para saber adónde va cada condición inicial. Este capítulo enseña a leer ese dibujo: puntos fijos y estabilidad, lo que decide la derivada y lo que no, el potencial como paisaje, por qué en una dimensión no hay oscilaciones y tres modelos clásicos: el crecimiento logístico, el láser y la sobrepesca.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html.

El material de Matemática está en proceso de curado: puede tener errores.

En 1992 Canadá suspendió la pesca del bacalao frente a Terranova: la población había caído a alrededor del 1 % de su nivel histórico, en gran parte por décadas de sobrepesca. Una población no baja siempre de manera proporcional a lo que se le saca. Puede aguantar durante años y después hundirse, y este capítulo da las herramientas para entender cómo una regla muy simple produce eso.

El punto de partida es la ecuación **autónoma** (*autonomous*: la regla no depende del reloj, solo del estado) en una variable,

$$
x'=f(x),\tag{2.1}
$$

donde $x'$ es la derivada respecto del tiempo. El [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html) define el flujo, las órbitas y la existencia y unicidad. Aquí se usa que, si $f$ es de clase $C^1$ (derivable con derivada continua), por cada condición inicial pasa una sola solución, así que dos soluciones distintas no se cruzan. Los métodos para hallar fórmulas son de [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html). La meta aquí es otra: saber qué hace la solución sin la fórmula.

## Pensar x' = f(x) como un campo de velocidades sobre la recta

> **Imagínalo así.** Imagina un río muy largo y angosto, y en cada metro un cartel con la velocidad de la corriente, con signo: positiva si arrastra hacia la derecha, negativa si arrastra hacia la izquierda. Sueltas una hoja en un punto y ya sabes todo su viaje: se mueve hacia donde diga el cartel que tiene encima. Si un cartel marca cero, la hoja que se suelta allí se queda para siempre. No hace falta un cronómetro para saber a qué cartel con cero va a parar.

Eso es un **campo de velocidades** (*velocity field*): a cada punto $x$ de la recta se le pega la velocidad $f(x)$. El estado es un punto que se mueve, y la ecuación solo dice a qué velocidad debe moverse cuando está en cada lugar. El **espacio de fases** (*phase space*, el conjunto de todos los estados posibles) es la recta, y el dibujo de la recta con flechas se llama **línea de fase** (*phase line*).

**Definición 2.1** (punto fijo). Un **punto fijo** o de equilibrio (*fixed point*, *equilibrium*) de [(2.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#eq:sd02-auto) es un $x^*$ con $f(x^*)=0$. La función constante $x(t)=x^*$ es entonces solución.

Entre dos ceros consecutivos, $f$ no cambia de signo (es continua: si cambiara, tendría otro cero en el medio, por el [teorema del valor intermedio](https://aaramirez.github.io/mate-analisis-real/05-continuidad.html)). Por eso una solución que empieza allí avanza siempre hacia el mismo lado. La regla para dibujar es:

1. Resolver $f(x)=0$: esos son los puntos donde nada se mueve.
2. En cada intervalo entre ellos, mirar el signo de $f$: flecha a la derecha si $f>0$, a la izquierda si $f<0$.
3. Leer las flechas alrededor de cada punto fijo.

La convención de marcas del curso, la misma del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): círculo lleno verde para un punto estable, hueco naranja para uno inestable, medio lleno para uno semiestable (atrae por un lado y repele por el otro).

*Diagrama: **De la gráfica a la línea de fase.** Arriba, $f(x)=\operatorname{sen}x$; abajo, su línea de fase. Donde la curva está sobre el eje la flecha apunta a la derecha; donde está por debajo, a la izquierda. Los ceros caen en los múltiplos de $\pi$, y las flechas dicen cuáles atraen ($\pm\pi$) y cuáles repelen ($0$ y $\pm2\pi$).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-1))

Con esto ya se responde una pregunta que la fórmula de la solución contesta peor: ¿adónde va $x(t)$ si $x(0)=2$ y $x'=\operatorname{sen}x$? Como $\operatorname{sen}2>0$, sube, y sube hasta el primer cero que encuentre, que es $\pi$. La fórmula exacta existe (es $x(t)=2\arctan(e^t\tan(x_0/2))$ para $x_0\in(-\pi,\pi)$), pero el dibujo lo dice sin una cuenta.

*Diagrama: **La línea de fase y las soluciones en el tiempo.** A la izquierda, la línea de fase de $x'=\operatorname{sen}x$ puesta en vertical; a la derecha, $x(t)$ para varias condiciones iniciales. Cada curva se aplasta contra $\pi$ o $-\pi$, ninguna cruza a otra y ninguna sube y luego baja. La línea de fase resume toda la figura de la derecha y no necesita el eje del tiempo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-2))

El siguiente laboratorio es el juego al revés: tú pones $f$ y la línea de fase sale sola.

> **Laboratorio interactivo: Dibuja f y mira el flujo: la página pone las flechas, los puntos fijos y su estabilidad**
>
> Arrastra en vertical los siete cuadrados que definen $f$ (o elige uno con los deslizadores), y mira cómo cambian las flechas del eje, los puntos fijos y las soluciones $x(t)$. La forma de partida tiene tres cruces con el eje. Comprueba tres cosas: cuando haces que $f$ cruce de arriba hacia abajo aparece un punto lleno, y cuando cruza de abajo hacia arriba, uno hueco; cuando bajas la curva entera por debajo del eje desaparecen todos los puntos fijos; y ninguna solución de abajo sube y baja, sea cual sea la forma. Con «Animar partículas» se ve el flujo moverse.
>
> Arrastra los cuadrados en vertical (o usa los dos primeros deslizadores). Las flechas del eje apuntan hacia donde va x.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-lab-1

## Puntos fijos y estabilidad lineal

«Se queda cerca» y «vuelve» son cosas distintas, y conviene nombrarlas bien.

**Definición 2.2** (estabilidad). Un punto fijo $x^*$ es **estable** (*stable*, en el sentido de Lyapunov) si para todo $\varepsilon>0$ hay un $\delta>0$ tal que $|x_0-x^*|<\delta$ implica $|x(t)-x^*|<\varepsilon$ para todo $t\ge0$. Es **asintóticamente estable** (*asymptotically stable*) si además hay un $\eta>0$ tal que $|x_0-x^*|<\eta$ implica $x(t)\to x^*$. Si no es estable, es **inestable** (*unstable*). Cuando atrae por un lado y repele por el otro se llama **semiestable** (*half-stable*), y es inestable.

La herramienta más barata es mirar la pendiente de $f$ en el punto fijo. Escribe $u=x-x^*$, la distancia con signo. Como $f(x^*)=0$, el teorema de Taylor da $u'=f(x^*+u)=f'(x^*)\,u+o(u)$ (el término $o(u)$ es algo que se achica más rápido que $u$). Tirando ese resto queda la **linealización** (*linearization*)

$$
u'=a\,u,\qquad a=f'(x^*),\qquad u(t)=u(0)\,e^{a t}.\tag{2.2}
$$

Si $a<0$ la distancia decae, si $a>0$ crece, y $1/|a|$ es la **escala de tiempo** (*time scale*): lo que tarda la distancia en dividirse o multiplicarse por $e$. Un punto con $f'(x^*)\neq0$ se llama **hiperbólico** (*hyperbolic*). Falta probar que el resto que tiramos no arruina la conclusión.

**Teorema 2.3** (estabilidad por la derivada). Sea $f\in C^1$ y $f(x^*)=0$.

1. Si $f'(x^*)<0$, $x^*$ es asintóticamente estable. Más aún, para cada $c<|f'(x^*)|$ hay un $\delta>0$ con $|x(t)-x^*|\le|x_0-x^*|\,e^{-ct}$ cuando $|x_0-x^*|\le\delta$.
2. Si $f'(x^*)>0$, $x^*$ es inestable.

Idea de la demostración: por la continuidad de $f'$, cerca de $x^*$ la gráfica de $f$ queda encerrada entre dos rectas por el punto fijo, y el cuadrado de la distancia obedece una desigualdad que se resuelve sola.

**Demostración · [Teorema 2.3](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-derivada).** *1.* Sea $a=-f'(x^*)>0$ y $c<a$. Como $f'$ es continua, hay $\delta>0$ con $f'(y)\le-c$ para $|y-x^*|\le\delta$. Para $x$ en ese intervalo, el **teorema del valor medio** (*mean value theorem*: entre dos puntos hay uno donde la derivada iguala a la pendiente de la cuerda) da $f(x)=f(x)-f(x^*)=f'(y)(x-x^*)$ con $y$ entre $x^*$ y $x$, así que $(x-x^*)f(x)=f'(y)(x-x^*)^2\le-c\,(x-x^*)^2$. Sea $w(t)=(x(t)-x^*)^2$. Mientras $x(t)$ esté en el intervalo,

$$
w'=2(x-x^*)\,x'=2(x-x^*)f(x)\le-2c\,w .\tag{2.3}
$$

Luego $(w\,e^{2ct})'\le0$, es decir $w(t)\le w(0)e^{-2ct}$. Como $w$ no crece, si $x_0$ está en el intervalo la solución no sale de él, existe para todo $t\ge0$ y la cota vale siempre. Sacando raíz, $|x(t)-x^*|\le|x_0-x^*|e^{-ct}$: eso da estabilidad (con $\delta$ y $\varepsilon$) y convergencia.

*2.* Sea $b=f'(x^*)/2>0$ y $\delta>0$ con $f'(y)\ge b$ si $|y-x^*|\le\delta$. El mismo argumento da $w'\ge2b\,w$ mientras $|x-x^*|\le\delta$, y entonces $w(t)\ge w(0)e^{2bt}$. Si $x_0\ne x^*$, por cerca que esté, $w$ crece sin límite dentro del intervalo, así que la solución termina saliendo de él. No hay ningún $\delta'$ que mantenga cerca las soluciones: es inestable. $\blacksquare$

∎

*Diagrama: **La franja de la demostración.** Con $a=-f'(x^*)>0$, en un intervalo $|u|<\delta$ la gráfica de $f$ queda dentro de la franja entre las rectas de pendientes $-3a/2$ y $-a/2$. Allí $f$ empuja siempre hacia $x^*$, y con una fuerza proporcional a la distancia como mínimo. Fuera del intervalo la curva puede salirse: la conclusión es local.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-3))

La misma prueba con $c$ muy cerca de $a$ dice que la velocidad de llegada no es solo «menor que», sino casi exactamente $a$. El laboratorio lo muestra: al hacer zoom, la función y su tangente se confunden y la solución verdadera se vuelve la exponencial de [(2.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#eq:sd02-lineal).

> **Laboratorio interactivo: Estabilidad lineal: haz zoom sobre un punto fijo y compara la pendiente con la velocidad de llegada**
>
> Elige un sistema y un punto fijo y mueve el zoom. Arriba, $f$ y su tangente dentro de una ventana $x^*\pm R$; abajo, $\log_{10}$ de la distancia relativa $|u(t)/u(0)|$ contra el tiempo, con la solución verdadera y la linealizada (una recta de pendiente $f'(x^*)/\ln 10$). El laboratorio arranca en la logística $x(1-x)$ en $x^*=1$, donde $f'(1)=-1$. Mira cómo la diferencia relativa entre $f$ y la tangente baja junto con el radio $R$, y cómo las dos curvas de abajo terminan una sobre la otra. En $x^*=0$ pasa lo mismo, pero la distancia crece.
>
> Mueve el zoom hacia la derecha: la ventana se achica, y también la distancia inicial |x₀ − x*|.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-lab-2

## Cuando la linealización no decide

El [Teorema 2.3](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-derivada) pide $f'(x^*)\ne0$. Si $f'(x^*)=0$, la linealización es $u'=0$: dice que no pasa nada, cuando en realidad el resto que tiramos es lo único que hay. ¿Qué hace entonces el punto? Antes de leer la respuesta, apuesta en el laboratorio: hay cuatro campos con $f(0)=0$ y $f'(0)=0$.

> **Laboratorio interactivo: Cuando la pendiente es cero: elige entre cuatro campos, predice y comprueba**
>
> En los cuatro campos el origen es punto fijo y la derivada allí vale cero. Mira la gráfica de $f$, decide qué hace el punto y elige una de las cuatro respuestas: solo entonces aparecen las flechas y las soluciones. Cambia de campo y repite. Con el deslizador de $|x_0|$ puedes ver cuánto tarda cada solución en moverse, y compararla con lo que haría un punto hiperbólico.
>
> Antes de mirar nada, apuesta: ¿qué hace el punto x* = 0?
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-lab-3

Lo que se vio es que la derivada nula no permite concluir nada: con el mismo valor $f'(0)=0$ caben todos los comportamientos. Lo que sí decide es el signo de $f$ a cada lado.

**Proposición 2.4** (criterio de los signos). Sea $x^*$ un punto fijo aislado (sin otros ceros de $f$ cerca) de [(2.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#eq:sd02-auto).

1. Si $f>0$ a la izquierda y $f<0$ a la derecha, $x^*$ es asintóticamente estable.
2. Si $f<0$ a la izquierda y $f>0$ a la derecha, es inestable y repele por ambos lados.
3. Si $f$ tiene el mismo signo a ambos lados, es semiestable.

**Demostración · [Proposición 2.4](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-signos).** Sea $[x^*-r,\,x^*+r]$ un intervalo donde $x^*$ es el único cero. *1.* Para $x_0\in(x^*-r,x^*)$ la solución crece mientras esté en el intervalo ($x'>0$), y no puede alcanzar $x^*$ porque por unicidad no cruza la solución constante. Así que se queda en $[x_0,x^*)$: está acotada, es creciente y tiene un límite $L\in(x_0,x^*]$. Un límite de una solución es un punto fijo ([cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html)), y el único posible es $x^*$. Del otro lado es simétrico. Además $|x(t)-x^*|$ no aumenta, así que es estable. *2.* Cerca de $x^*$ la solución se aleja en monotonía: si $x_0>x^*$ crece, y no puede converger a ningún punto de $(x^*,x^*+r]$ porque allí no hay ceros, así que sale del intervalo; lo mismo a la izquierda. *3.* Con $f>0$ a ambos lados, desde la izquierda la solución sube hacia $x^*$ (como en 1) y desde la derecha se aleja (como en 2); con $f<0$, al revés. $\blacksquare$

∎

El tiempo de llegada también cambia. En $x'=-x^3$ se integra $dx/x^3=-dt$ y se obtiene

$$
x(t)=\frac{x_0}{\sqrt{1+2x_0^2t}},\tag{2.4}
$$

que decae como $1/\sqrt{2t}$ para cualquier $x_0>0$: mucho más lento que cualquier exponencial. En $x'=x^2$ se obtiene $x(t)=x_0/(1-x_0t)$, que desde $x_0>0$ escapa en el tiempo finito $1/x_0$ y desde $x_0<0$ vuelve hacia cero como $-1/t$. Y en $x'=0$ cada punto está quieto: es estable pero no asintóticamente estable, porque lo que empieza cerca ni se va ni vuelve. Este frenado cerca de un punto no hiperbólico se llama **ralentización crítica** (*critical slowing down*), y reaparece en las bifurcaciones del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html).

*Diagrama: **Cuatro campos con la misma linealización.** En todos, $f'(0)=0$. De arriba abajo y de izquierda a derecha: $-x^3$ atrae, $x^3$ repele, $x^2$ es semiestable y el campo nulo deja quieto cada punto. Lo que distingue un caso de otro es el signo de $f$ a cada lado, que es lo que la linealización no conserva.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-4))

Ya se puede analizar cualquier sistema de la recta con un procedimiento fijo:

*Diagrama: **Cómo analizar un sistema en la recta.** Seis pasos: escribir la ecuación, hallar los ceros, derivar, decidir por el signo de la derivada y, si es cero, por el signo de $f$ a cada lado; después dibujar la línea de fase y leer el destino de cada condición inicial. Nunca hace falta resolver la ecuación.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-5))

## El potencial: una bolita en un paisaje con mucho rozamiento

Hay otra manera de ver lo mismo, que reaparecerá en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html).

> **Imagínalo así.** Una bolita en un paisaje de cerros y valles cubierto de miel. La miel frena tanto que la bolita no toma vuelo: avanza en cada instante cuesta abajo, con una velocidad proporcional a la pendiente, y al llegar al fondo de un valle se queda. No pasa de largo ni oscila.

**Definición 2.5** (potencial). Un **potencial** (*potential*) de $x'=f(x)$ es una función $V$ con $f(x)=-V'(x)$. Si $f$ es continua en la recta, siempre existe: $V(x)=-\int_0^x f(s)\,ds$, y es único salvo una constante.

(En este capítulo $V$ es el potencial; en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) la misma letra nombra las funciones de Lyapunov, de las que este es el primer ejemplo.)

**Teorema 2.6** (el potencial baja). A lo largo de toda solución de $x'=-V'(x)$, con $V\in C^2$,

$$
\frac{d}{dt}V(x(t))=-\big(V'(x(t))\big)^2\le 0 .\tag{2.5}
$$

Si la solución no es constante, $V(x(t))$ es estrictamente decreciente.

**Demostración · [Teorema 2.6](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-baja).** Por la regla de la cadena ([Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html)), $\frac{d}{dt}V(x(t))=V'(x(t))\,x'(t)=V'\cdot(-V')=-(V')^2$. Si la solución no es constante, nunca pasa por un punto fijo (por unicidad no toca la solución constante), así que $V'(x(t))\ne0$ para todo $t$ y la derivada es estrictamente negativa. $\blacksquare$

∎

Traducido al paisaje: un **mínimo local** aislado de $V$ es un punto fijo asintóticamente estable ($f=-V'$ pasa de $+$ a $-$, y es el caso 1 de [Proposición 2.4](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-signos)); un **máximo** aislado es inestable; una inflexión con tangente horizontal es semiestable. Y la desigualdad [(2.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#eq:sd02-dv) da de paso una restricción fuerte: como $V$ solo baja, ninguna solución puede volver a un punto por el que ya pasó.

*Diagrama: **El potencial y su línea de fase.** Con $f=x-x^3$ el potencial $V=x^4/4-x^2/2$ tiene dos valles en $\pm1$ y una loma en $0$. La bolita baja hasta el fondo de un valle. Los mínimos de $V$ coinciden con los puntos llenos de abajo y el máximo con el punto hueco.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-6))

> **Laboratorio interactivo: El paisaje del potencial: deforma el potencial y mira dónde se queda la bolita**
>
> El potencial es $V(x)=\tfrac14x^4-\tfrac a2x^2-hx$. Con $a$ controlas la hondura de los valles y con $h$ inclinas el terreno. Coloca la bolita (arrastrando sobre el paisaje) y suéltala: el panel de abajo grafica $V(x(t))$, que solo puede bajar. Arranca con $a=1$, $h=0$, donde $f=x-x^3$. Prueba a dejar la bolita justo en la loma, a ambos lados de ella, y después inclina el terreno hasta que uno de los valles desaparezca. La lectura muestra la velocidad $-V'(x)$ y $dV/dt=-(V')^2$.
>
> Arrastra sobre el paisaje para colocar la bolita. Con h ≠ 0 el terreno se inclina.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-lab-4

El potencial es la versión más simple de una idea que mueve buena parte de la informática: el **descenso por gradiente** (*gradient descent*), con el que se entrenan los modelos, toma pasos $x_{n+1}=x_n-\eta\,V'(x_n)$, que es el **método de Euler** (*Euler's method*: avanzar en pasos pequeños siguiendo la pendiente) aplicado a $x'=-V'(x)$ ([Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/03-retropropagacion.html)). La analogía de la miel es la de este capítulo, y falla cuando el paso $\eta$ es grande.

## Por qué no hay oscilaciones en una dimensión

El potencial vale para todo campo continuo, así que la ausencia de vaivén no depende de la forma de $f$. Este es el teorema central del capítulo.

**Teorema 2.7** (las órbitas de la recta son monótonas). Sea $f\in C^1$ y $x(t)$ una solución de [(2.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#eq:sd02-auto). Entonces $x$ es constante o estrictamente **monótona** (*monotone*: siempre creciente o siempre decreciente).

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-monotona).** Supón que $x'(t_1)=0$ en algún instante $t_1$. Entonces $f(x(t_1))=0$: $x(t_1)$ es un punto fijo, y la función constante igual a $x(t_1)$ es solución. Por unicidad, $x(t)$ coincide con ella para todo $t$. Si en cambio $x'(t)$ no se anula nunca, como $x'(t)=f(x(t))$ es continua, por el teorema del valor intermedio no puede cambiar de signo: $x$ es siempre creciente o siempre decreciente. $\blacksquare$

∎

*Diagrama: **El corazón de la prueba.** A la izquierda, una solución imposible: para dar la vuelta necesitaría velocidad cero, y en ese punto se quedaría para siempre. A la derecha, lo que pasa: entre dos puntos fijos $a<b$ con $f>0$, la solución crece y se acerca a $b$ sin alcanzarlo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-7))

**Corolario 2.8** (no hay órbitas periódicas). En la recta no hay soluciones periódicas no constantes, ni oscilaciones amortiguadas: una función estrictamente monótona no repite valores.

**Teorema 2.9** (el destino de cada condición inicial). Sea $f\in C^1$ y $x(0)=x_0$ con $f(x_0)>0$ (el caso $f(x_0)<0$ es simétrico).

1. Si $b$ es el primer cero de $f$ a la derecha de $x_0$, la solución existe para todo $t\ge0$, se queda en $[x_0,b)$ y $x(t)\to b$.
2. Si no hay ceros a la derecha, $x(t)\to\infty$, quizá en tiempo finito.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-destino).** *1.* La solución no puede tocar la solución constante $b$, así que $x(t)<b$; y crece por el [Teorema 2.7](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-monotona). Acotada, existe para todo $t\ge0$ y tiene un límite $L\in(x_0,b]$, que es punto fijo ([cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html)). El único disponible es $b$. *2.* Si $x(t)$ fuera acotada, tendría un límite $L>x_0$ que sería un punto fijo a la derecha, y no hay. Así que crece sin cota; que el tiempo para llegar al infinito sea finito depende de si $\int dx/f(x)$ converge (ejercicio 7). $\blacksquare$

∎

La recta deja un repertorio corto: una solución va a un punto fijo o escapa. Basta cambiar el espacio o el tipo de sistema para que aparezcan las oscilaciones:

*Diagrama: **Dónde sí se puede oscilar.** En la recta, no: para volver habría que pasar otra vez por el mismo punto en sentido contrario, y la velocidad allí es la misma. En el círculo, avanzando siempre se vuelve al punto de partida ([cap. 13](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html)). En el plano hay órbitas cerradas ([cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)). Y un mapa de la recta puede saltar de un lado al otro de un punto fijo ([cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-8))

**Observación 2.10** (el vaivén del computador). El teorema vale para la ecuación, no para cualquier cálculo de ella. El método de Euler con paso $\Delta t$ sobre $x'=rx(1-x)$ es $x_{n+1}=x_n+\Delta t\,r\,x_n(1-x_n)$. Con el cambio $y=\frac{\Delta t\,r}{1+\Delta t\,r}x$ queda $y_{n+1}=(1+\Delta t\,r)\,y_n(1-y_n)$: el mapa logístico, que con un parámetro mayor que $3$ oscila y después es caótico ([cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html)). Un vaivén que aparece en la simulación de una ecuación que no puede oscilar avisa que el paso es demasiado grande. Los integradores de paso adaptativo, como los de `solve_ivp`, achican el paso para evitarlo, y los problemas **rígidos** (*stiff*) piden métodos especiales.

## Modelos: crecimiento logístico, el láser y la sobrepesca

### El crecimiento logístico

**Observación 2.11** (La galería). **La logística** $x'=rx(1-x/K)$ entró en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): una población que crece como $rx$ cuando es chica y se frena al acercarse a la **capacidad de carga** (*carrying capacity*) $K$.

Los puntos fijos son $0$ y $K$, y $f'(x)=r(1-2x/K)$ da $f'(0)=r>0$ (inestable) y $f'(K)=-r<0$ (estable, con escala de tiempo $1/r$). Toda población positiva termina en $K$. El crecimiento es máximo en $x=K/2$, donde $f$ alcanza su máximo $rK/4$, y por eso las curvas en el tiempo tienen forma de S: aceleran hasta $K/2$ y después frenan. La fórmula existe,

$$
x(t)=\frac{K}{1+\left(\frac K{x_0}-1\right)e^{-rt}},\tag{2.6}
$$

y con $r=K=1$ y $x_0=0{,}1$ da $x(2)=0{,}450853$ y $x(5)=0{,}942826$. El dibujo ya había dicho lo esencial.

### El láser

Un **láser** (*LASER*, de *Light Amplification by Stimulated Emission of Radiation*: amplificación de luz por emisión estimulada de radiación) recibe energía («bombeo») que excita átomos, y los átomos excitados emiten fotones (*photons*, partículas de luz) cuando otro fotón los estimula. Si $n$ es el número de fotones y $N$ el de átomos excitados, la ganancia es proporcional a $N\,n$, las pérdidas a $n$, y los átomos que emiten fotones dejan de estar excitados. Poniendo $N=N_0-\alpha n$ se llega a una ecuación de la forma $n'=(\text{ganancia}-\text{pérdida})\,n-\beta n^2$. Reescalada:

$$
x'=rx-x^2,\qquad x\ge0 .\tag{2.7}
$$

**Observación 2.12** (La galería). **El láser** $x'=rx-x^2$ entra aquí: $x$ es el número de fotones (reescalado) y $r$ crece con el bombeo. El umbral está en $r=0$. Vuelve en el [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html).

Los ceros son $x=0$ y $x=r$, con $f'(0)=r$ y $f'(r)=-r$. Con $r<0$ solo el origen es físico y es estable: cualquier destello se apaga. Con $r>0$ el origen se vuelve inestable y aparece un estado estable $x=r$: el láser emite. Basta una fluctuación para arrancar, y la intensidad crece proporcionalmente a $r$, lo que se ve en la curva de potencia contra corriente de un diodo láser, con su **corriente de umbral** (*threshold current*). Las ecuaciones reales acoplan fotones y portadores; la versión de una variable es una simplificación.

*Diagrama: **El láser antes y después del umbral.** A la izquierda ($r<0$), la única línea de fase útil apunta a cero. A la derecha ($r>0$), el cero repele y $x=r$ atrae: la luz se enciende. El paso de una situación a la otra es la bifurcación del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-9))

### La sobrepesca

Ahora una población que crece según la logística (con $r=K=1$) y de la que se saca una **cuota** (*quota*) constante $h$ por unidad de tiempo:

$$
x'=x(1-x)-h .\tag{2.8}
$$

Aquí $x$ se mide en fracción de la capacidad de carga, y $h$ no depende de cuántos peces queden. La pregunta es cuánto se puede sacar sin destruir la población. Búscalo.

> **Laboratorio interactivo: Sobrepesca: mueve la tasa de captura y mira cuándo la población deja de tener un equilibrio sostenible**
>
> Antes de tocar la cuota, pon tu apuesta. El laboratorio arranca con $h=0{,}2$ y $x_0=1$. Sube $h$ de a poco: arriba, la curva $x(1-x)-h$ y sus puntos fijos; abajo, la población en el tiempo desde varias condiciones iniciales. Busca el mayor valor de $h$ para el que todavía queda un punto fijo, prueba qué pasa un paso más allá y qué pasa con una población inicial chica incluso con una cuota moderada. Cuando tengas una respuesta, comprueba tu apuesta.
>
> Sube la cuota de a poco y mira los puntos fijos. Cuando creas haber hallado el límite, compruébalo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-lab-5

**Observación 2.13** (La galería). **La pesca con cuota** $x'=x(1-x)-h$ entra aquí, con cuota crítica $h_c=\tfrac14$. Vuelve en el [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html), donde es el ejemplo de silla-nodo.

**Proposición 2.14** (la cuota crítica). Para $0<h<\tfrac14$ hay dos puntos fijos $x_\pm=\tfrac12\pm\tfrac12\sqrt{1-4h}$, con $x_-$ inestable y $x_+$ estable. Para $h=\tfrac14$ hay uno, $x^*=\tfrac12$, semiestable. Para $h>\tfrac14$ no hay ninguno, y toda población se extingue en tiempo finito.

**Demostración · [Proposición 2.14](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-pesca-prop).** $x^2-x+h=0$ da $x=\tfrac12\pm\tfrac12\sqrt{1-4h}$, con dos raíces reales si $h<\tfrac14$, una si $h=\tfrac14$ y ninguna si $h>\tfrac14$. Como $f'(x)=1-2x$, $f'(x_\pm)=\mp\sqrt{1-4h}$: $x_+$ es estable y $x_-$ inestable por el [Teorema 2.3](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-derivada). En $h=\tfrac14$, $f(x)=-(x-\tfrac12)^2\le0$: mismo signo a ambos lados, semiestable por [Proposición 2.4](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-signos). Si $h>\tfrac14$, $x(1-x)\le\tfrac14$ da $x'\le-(h-\tfrac14)<0$, así que $x(t)\le x_0-(h-\tfrac14)t$ y la población llega a cero en un tiempo de a lo sumo $x_0/(h-\tfrac14)$. $\blacksquare$

∎

Tres lecciones. Primera: el valor máximo, $h=\tfrac14$, es el **rendimiento máximo sostenible** (*maximum sustainable yield*) de este modelo, alcanzado con la población en la mitad de la capacidad. Operar justo allí es peligroso: el punto $x^*=\tfrac12$ es semiestable, y cualquier caída por debajo lleva a la extinción. Segunda: antes del límite ya hay riesgo, porque una población menor que $x_-$ colapsa aunque la cuota sea «sostenible». Tercera: al cruzar $h_c$ los dos equilibrios no se mueven poco a poco hacia cero, sino que chocan y desaparecen, y el sistema salta de golpe a otro comportamiento. Ese cambio es una **bifurcación** (*bifurcation*), el tema del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html). (Un modelo así no puede tomarse al pie de la letra: cuando $x=0$ la ecuación seguiría restando, y la captura debe detenerse.)

*Diagrama: **La cuota como una recta horizontal.** Los puntos fijos son los cortes de la parábola $x(1-x)$ con la recta de altura $h$. Con $h=0{,}16$ hay dos, con $h=\tfrac14$ la recta es tangente y con $h=0{,}32$ no hay corte: la velocidad es negativa en todas partes. Abajo, la línea de fase para $h=0{,}16$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#02-diagrama-10))

### Práctica (en la terminal): Equilibrios y tiempo de colapso de la pesca con cuota

Vas a calcular los puntos fijos para varias cuotas y el tiempo que tarda en extinguirse la población al pasar la crítica. Usa la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con su módulo `dinamica.py`, y activa el entorno virtual.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `pesca.py` en la carpeta `dinamica` y ejecútalo con `python pesca.py`.

```
"""Pesca con cuota: x' = x(1 - x) - h. Equilibrios y tiempo de colapso al pasar la cuota crítica.

Uso: python pesca.py
"""
import sys

import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

from dinamica import integrar, punto_fijo

HC = 0.25  # cuota crítica: el máximo de x(1 - x)
sys.stdout.reconfigure(encoding="utf-8")

def campo(h):
    return lambda x: [x[0] * (1 - x[0]) - h]

def vaciado(t, x):
    """Evento: la población llega a cero."""
    return x[0]

vaciado.terminal = True
vaciado.direction = -1

def colapso(h, x0=1.0):
    """Tiempo en que la población se extingue, o None si sobrevive hasta t = 1000."""
    s = solve_ivp(lambda t, x: campo(h)(x), (0, 1000), [x0], events=vaciado, rtol=1e-10, atol=1e-12)
    return s.t_events[0][0] if s.t_events[0].size else None

def formula(h, x0=1.0):
    """El mismo tiempo, integrando dt = dx / (x^2 - x + h) para h > 1/4."""
    w = np.sqrt(h - HC)
    return (np.arctan((x0 - 0.5) / w) + np.arctan(0.5 / w)) / w

print("Equilibrios y su estabilidad (el signo de f'(x*) = 1 - 2x*)")
for h in (0.1, 0.2, 0.24):
    for semilla in (0.05, 0.95):
        p, lam = punto_fijo(campo(h), [semilla])
        tipo = "estable" if lam[0].real < 0 else "inestable"
        print(f"  h = {h:<5} x* = {p[0]:.6f}  f'(x*) = {lam[0].real:+.4f}  {tipo}")

print("Con la cuota por encima de 1/4, desde x0 = 1")
print("      h     T (solve_ivp)   T (fórmula)   pi/sqrt(h - 1/4)")
for h in (0.251, 0.26, 0.27, 0.3, 0.35):
    print(f"  {h:<6} {colapso(h):12.3f} {formula(h):13.3f} {np.pi / np.sqrt(h - HC):15.3f}")

print("Con h = 0.2, desde debajo del equilibrio inestable (x0 = 0.25): T =", f"{colapso(0.2, 0.25):.3f}")

fig, (a, b) = plt.subplots(1, 2, figsize=(11, 4))
x = np.linspace(0, 1.1, 300)
for h, color in ((0.2, "tab:green"), (0.25, "tab:orange"), (0.3, "tab:red")):
    a.plot(x, x * (1 - x) - h, color=color, label=f"h = {h}")
    T = colapso(h) or 60
    t, y = integrar(campo(h), [1.0], min(T, 60))
    b.plot(t, y[0], color=color, label=f"h = {h}")
a.axhline(0, color="k", lw=0.8)
a.set_xlabel("x")
a.set_ylabel("x' = x(1 - x) - h")
b.set_xlabel("t")
b.set_ylabel("población x(t)")
a.legend()
b.legend()
fig.tight_layout()
plt.savefig("pesca.png", dpi=120)
plt.show()
```

2. Compara la salida. En esta máquina fue:

```
Equilibrios y su estabilidad (el signo de f'(x*) = 1 - 2x*)
  h = 0.1   x* = 0.112702  f'(x*) = +0.7746  inestable
  h = 0.1   x* = 0.887298  f'(x*) = -0.7746  estable
  h = 0.2   x* = 0.276393  f'(x*) = +0.4472  inestable
  h = 0.2   x* = 0.723607  f'(x*) = -0.4472  estable
  h = 0.24  x* = 0.400000  f'(x*) = +0.2000  inestable
  h = 0.24  x* = 0.600000  f'(x*) = -0.2000  estable
Con la cuota por encima de 1/4, desde x0 = 1
      h     T (solve_ivp)   T (fórmula)   pi/sqrt(h - 1/4)
  0.251        95.351        95.351          99.346
  0.26         27.468        27.468          31.416
  0.27         18.316        18.316          22.214
  0.3          10.288        10.288          14.050
  0.35          6.368         6.368           9.935
Con h = 0.2, desde debajo del equilibrio inestable (x0 = 0.25): T = 4.304
```

**Qué observar:** al acercarse $h$ a $\tfrac14$ por encima, el tiempo hasta la extinción crece sin límite, como $\pi/\sqrt{h-1/4}$: la población se demora en el «cuello» que dejaron los dos equilibrios al chocar. Con $h=0{,}251$ pasan $95$ unidades de tiempo de apariencia casi estable antes del derrumbe. La última línea muestra que una población chica se extingue incluso con una cuota menor que la crítica.

> **En la práctica.** El esquema logístico con capturas es el núcleo de los **modelos de producción excedente** (*surplus production models*) de la ciencia pesquera, que se ajustan a datos de capturas y esfuerzo; la gestión real usa modelos por edades y deja márgenes por la incertidumbre. La línea de fase aparece también en la cinética química de una sola concentración, en la descarga de un condensador, en la curva de potencia de un láser y en el control de un sistema de primer orden, donde «la derivada negativa en el punto deseado» es la condición de estabilidad que se busca. En código, los eventos de `solve_ivp` (como el `vaciado` de la práctica) detectan el instante en que un estado cruza un valor crítico.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Dibuja la línea de fase de $x'=x(x-1)(x-3)$, clasifica sus puntos fijos y di adónde van las soluciones con $x_0=0{,}5$, $2$ y $4$.

**Pista.** Evalúa el signo de $f$ en $-1$, $\tfrac12$, $2$ y $4$.

**Solución.** Los ceros son $0$, $1$ y $3$, con signos $-,+,-,+$ en los cuatro intervalos. Entonces $0$ es inestable, $1$ estable y $3$ inestable. Desde $0{,}5$ sube a $1$; desde $2$ baja a $1$; desde $4$ escapa hacia $+\infty$.

**Ejercicio 2.2** ★☆☆. En la logística, ¿cuánto tarda la población en pasar de $K/10$ a $9K/10$?

**Pista.** Usa [(2.6)](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#eq:sd02-logistica) en la forma $K/x(t)-1=(K/x_0-1)e^{-rt}$.

**Solución.** En $x_0=K/10$ se tiene $K/x_0-1=9$, y en $x=9K/10$, $K/x-1=\tfrac19$. Entonces $\tfrac19=9e^{-rt}$, $t=\ln 81/r\approx4{,}39/r$.

**Ejercicio 2.3** ★☆☆. Halla un potencial de $x'=\operatorname{sen}x$ y comprueba que sus mínimos son los puntos estables.

**Solución.** $V(x)=\cos x$ cumple $-V'=\operatorname{sen}x$. Sus mínimos están en $x=(2k+1)\pi$, que son los puntos estables de la línea de fase ($f'=\cos x=-1$), y sus máximos en $x=2k\pi$, inestables.

**Ejercicio 2.4** ★★☆. Demuestra que $0$ es asintóticamente estable para $x'=-x^3$ y que, sin embargo, no hay constantes $C,c>0$ con $|x(t)|\le C|x_0|e^{-ct}$ para todo $x_0$ cercano a $0$.

**Pista.** Usa [(2.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#eq:sd02-cubo) y compara $x(t)$ con una exponencial cuando $t\to\infty$.

**Solución.** El signo de $f$ pasa de $+$ a $-$ en $0$, así que es asintóticamente estable por [Proposición 2.4](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-signos). Si la cota exponencial valiera para un $x_0\ne0$, tendríamos $1/\sqrt{1+2x_0^2t}\le Ce^{-ct}$, es decir $e^{ct}\le C\sqrt{1+2x_0^2t}$ para todo $t$. El lado izquierdo crece exponencialmente y el derecho como $\sqrt t$: contradicción.

**Ejercicio 2.5** ★★☆. Se pesca con esfuerzo constante, $x'=x(1-x)-Ex$ (se saca una fracción $E$ de la población). Halla los equilibrios, la captura en equilibrio y el esfuerzo que la maximiza. ¿Hay salto de colapso al subir $E$?

**Pista.** El equilibrio no trivial es lineal en $E$.

**Solución.** $x(1-E-x)=0$ da $0$ y $x^*=1-E$. Para $E<1$, $f'(x^*)=E-1<0$: estable. La captura es $Y=Ex^*=E(1-E)$, máxima en $E=\tfrac12$, con $Y=\tfrac14$. Al subir $E$ hasta $1$, $x^*$ baja de forma continua a cero: no hay salto. Es la diferencia entre pescar una cuota fija y pescar una proporción.

**Ejercicio 2.6** ★★★. Para $h>\tfrac14$, deduce el tiempo de extinción desde $x_0$ y prueba que $T\approx\pi/\sqrt{h-1/4}$ cuando $h\to\tfrac14^+$.

**Pista.** $x^2-x+h=(x-\tfrac12)^2+\omega^2$ con $\omega^2=h-\tfrac14$.

**Solución.** Como $dt=dx/(x(1-x)-h)=-dx/((x-\tfrac12)^2+\omega^2)$, integrando de $x_0$ a $0$:

$$
T=\int_0^{x_0}\frac{dx}{(x-\frac12)^2+\omega^2}=\frac1\omega\left[\arctan\frac{x_0-\frac12}{\omega}+\arctan\frac{1}{2\omega}\right].
$$

Cuando $\omega\to0$, los dos arcotangentes tienden a $\pi/2$ (si $x_0>\tfrac12$), así que $\omega T\to\pi$.

**Ejercicio 2.7** ★★★. Sea $f>0$ en $[x_0,\infty)$. Demuestra que la solución llega a infinito en tiempo finito si y solo si $\int_{x_0}^\infty dx/f(x)<\infty$, y aplícalo a $x'=1+x^2$ y a $x'=x$.

**Pista.** Como $x(t)$ es creciente, puedes escribir $t$ en función de $x$.

**Solución.** Por el [Teorema 2.7](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html#sd02-monotona), $x(t)$ es estrictamente creciente y tiene inversa $t(x)$ con $dt/dx=1/f(x)$, así que $t(X)=\int_{x_0}^X dx/f(x)$. El tiempo de escape es $\lim_{X\to\infty}t(X)$, finito exactamente si la integral converge. Con $f=1+x^2$ y $x_0=0$ da $\arctan X\to\pi/2$: escapa en $t=\pi/2$. Con $f=x$, $\ln(X/x_0)\to\infty$: la exponencial no escapa en tiempo finito.

**Ejercicio 2.8** ★★☆. Resuelve el láser $x'=rx-x^2$ para $r>0$ y para $r=0$, y compara la velocidad de llegada al equilibrio.

**Solución.** Para $r>0$ es una logística con capacidad $K=r$ y tasa $r$: $x(t)=r/(1+(r/x_0-1)e^{-rt})$, que se acerca a $r$ como $e^{-rt}$. Para $r=0$, $x'=-x^2$ da $x(t)=x_0/(1+x_0t)$, que se acerca a $0$ como $1/t$: justo en el umbral la respuesta es lenta, la ralentización crítica de la sección anterior.

## Con la IA

### Prompt para la IA: Practica la línea de fase

```
Dame un campo $f(x)$ de la forma que quieras (polinomio de grado 3 o 4, o una combinación con $\operatorname{sen}x$). Yo diré los puntos fijos, su estabilidad y el destino de tres condiciones iniciales. Corrige cada paso y, si me equivoco, muéstrame solo dónde miré mal el signo de $f$.
```

### Prompt para la IA: Revisa mi demostración de estabilidad

```
Voy a pegar una demostración de que un punto fijo de $x'=f(x)$ es asintóticamente estable. Comprueba que distinga «estable» de «atractor», que justifique por qué la solución no sale del intervalo y que no use la linealización cuando $f'(x^*)=0$. Señala el primer error sin darme la demostración correcta.
```

## La idea clave

En una dimensión todo se decide por el signo de $f$: las órbitas solo pueden ir hacia un punto fijo o escapar. La derivada $f'(x^*)$ decide la estabilidad cuando no es cero; si es cero, hay que volver a los signos. El potencial $V$ con $f=-V'$ traduce la estabilidad en valles y lomas y explica por qué no hay vaivén. **En la recta, el dibujo de $f$ es la solución.**

## Pruébate

### Pruébate

- **¿Cómo se decide hacia dónde se mueve $x$ sin resolver la ecuación?**
  Respuesta: Por el signo de $f(x)$: positivo, hacia la derecha; negativo, hacia la izquierda.
- **¿Qué dice $f'(x^*)<0$?**
  Respuesta: Que $x^*$ es asintóticamente estable, con tiempo característico $1/|f'(x^*)|$.
- **¿Y si $f'(x^*)=0$?**
  Respuesta: La linealización no decide; hay que mirar el signo de $f$ a cada lado.
- **¿Por qué no puede haber oscilaciones en la recta?**
  Respuesta: Para dar la vuelta la velocidad tendría que ser cero, y allí la solución se quedaría para siempre.
- **¿Qué le pasa a la pesca cuando la cuota supera $h_c=\tfrac14$?**
  Respuesta: No quedan puntos fijos y la población llega a cero en tiempo finito.
- **¿Qué relación hay entre los mínimos del potencial y la estabilidad?**
  Respuesta: Un mínimo aislado de $V$ es un punto fijo asintóticamente estable.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la inversión de población y por qué, sin ella, un medio absorbe la luz en lugar de amplificarla?
   Pista: busca «population inversion absorption gain laser medium».
2. ¿Cómo se usa la ralentización crítica como señal de alerta temprana en ecosistemas y climas, y cuándo falla?
   Pista: busca «early warning signals critical slowing down».
3. ¿Qué es el efecto Allee y cómo cambia la línea de fase de una población pequeña?
   Pista: busca «Allee effect».
4. ¿Qué es el método de Euler implícito y por qué soporta pasos grandes en problemas rígidos?
   Pista: busca «implicit Euler A-stability stiff».
5. ¿Cómo estiman los biólogos pesqueros la capacidad de carga y la tasa de crecimiento a partir de capturas?
   Pista: busca «Schaefer surplus production model fitting».

## Para saber más

### Para saber más

- [Phase line (mathematics)](https://en.wikipedia.org/wiki/Phase_line_%28mathematics%29) · la línea de fase de una ecuación autónoma, en inglés
- [MIT OpenCourseWare 18.03SC](https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/) · el curso de ecuaciones diferenciales del MIT, con ecuaciones autónomas y líneas de fase, en inglés
- [Collapse of the Atlantic northwest cod fishery](https://en.wikipedia.org/wiki/Collapse_of_the_Atlantic_northwest_cod_fishery) · la historia del colapso del bacalao de Terranova, en inglés
- [Maximum sustainable yield](https://en.wikipedia.org/wiki/Maximum_sustainable_yield) · el rendimiento máximo sostenible y sus críticas, en inglés
- [Lasing threshold](https://en.wikipedia.org/wiki/Lasing_threshold) · el umbral de un láser, en inglés
- [Laser diode rate equations](https://en.wikipedia.org/wiki/Laser_diode_rate_equations) · las ecuaciones de fotones y portadores de un diodo láser, en inglés
- [scipy.integrate.solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · el integrador de SciPy y sus eventos, en inglés

---

# Bifurcaciones en una dimensión: silla-nodo, transcrítica y horquilla

*Una pesquería aguanta una cuota un poco mayor cada año y de pronto se derrumba. Un láser apagado se enciende al pasar un umbral. Un bosque vive décadas con pocas orugas y en una temporada queda arrasado. En los tres casos un parámetro cambió poco a poco y el comportamiento cambió de golpe. Este capítulo define qué es una bifurcación, demuestra cómo son las tres básicas de la recta (silla-nodo, transcrítica y horquilla) con sus condiciones exactas, dibuja sus diagramas y explica la histéresis, la imperfección y el modelo de la oruga del abeto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una flota pesquera saca cada año una cuota fija de un caladero. Con una cuota de $0{,}20$ la población se mantiene en torno a $0{,}72$ de su capacidad; con $0{,}24$ baja a $0{,}60$. Con $0{,}26$ no se estabiliza en ningún valor: la población se hunde hasta cero. Nadie rompió nada entre $0{,}24$ y $0{,}26$; lo que desapareció es el nivel donde la pesca y el crecimiento se compensaban. Es la pesca con cuota del [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), $x'=x(1-x)-h$: la logística $x'=x(1-x)$ con una resta constante. En ese capítulo una ecuación $x'=f(x)$ quedaba resuelta con la geometría: los puntos fijos (donde $f=0$) y el signo de $f$ entre ellos dicen todo. Aquí la ecuación lleva una perilla, un **parámetro** (*parameter*) $r$: $x'=f(x,r)$ (en la pesca, $h$ hace de $r$). Al girarla, los puntos fijos se mueven, y la mayor parte del tiempo nada importante cambia. En algunos valores especiales, en cambio, nacen, desaparecen o cambian de estabilidad. Esos valores son las **bifurcaciones** (*bifurcation*).

La leyenda del curso se mantiene: punto **estable**, círculo lleno; **inestable**, hueco; **semiestable**, medio lleno. En un diagrama de bifurcación, la **rama estable** es una línea continua y la **inestable**, con guiones ([cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html)).

## Qué es una bifurcación: el comportamiento cambia de golpe

> **Imagínalo así.** Una mesa con un libro apoyado en el borde: puedes empujarlo un milímetro, otro y otro, y sigue ahí. En cierto milímetro se cae. El empuje fue igual de pequeño que los anteriores; lo que cambió fue que dejó de existir una posición de reposo. Una bifurcación es ese milímetro.

Para decir «el comportamiento cambia» hace falta saber cuándo dos sistemas de la recta se comportan igual. Si cada uno tiene una cantidad finita de puntos fijos, basta compararlos: tienen el mismo comportamiento cuando tienen **la misma cantidad de puntos fijos** y **los mismos signos de $f$, en el mismo orden**, entre ellos. En lenguaje preciso, son **topológicamente equivalentes** (*topologically equivalent*): hay un cambio de coordenadas continuo y creciente que lleva las órbitas de uno a las del otro sin cambiar el sentido del tiempo.

**Definición 3.1** (valor de bifurcación). Sea $x'=f(x,r)$ con $f$ suave. Un valor $r_0$ es de **bifurcación** (cerca de un punto $x_0$) si, en todo intervalo alrededor de $x_0$, hay valores de $r$ tan cercanos a $r_0$ como se quiera cuyo flujo en ese intervalo no es equivalente al de $r_0$.

El ejemplo que hay que tener en la cabeza es $x'=r+x^2$. Con $r<0$ hay dos puntos fijos; con $r=0$, uno; con $r>0$, ninguno.

*Diagrama: **La misma ecuación, tres comportamientos.** Arriba, la parábola $f(x)=r+x^2$ para $r<0$, $r=0$ y $r>0$; abajo, la recta de fases de cada caso. Los puntos fijos están donde la parábola toca el eje. Al subir $r$, los dos puntos se acercan, se funden en uno semiestable y desaparecen.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-1))

No cualquier punto puede bifurcar. La siguiente proposición dice dónde no hace falta mirar.

**Proposición 3.2** (los puntos fijos simples persisten). Sean $f$ de clase $C^1$ y $I=[-M,M]$. Si todos los ceros de $f(\cdot,r_0)$ en $I$ cumplen $f_x\neq0$ y además $f(\pm M,r_0)\neq0$, entonces, para $r$ cerca de $r_0$, $f(\cdot,r)$ tiene en $I$ la misma cantidad de ceros, cada uno cerca de uno original y con el mismo signo de $f_x$.

**Demostración · [Proposición 3.2](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-hiperbolico).** Los ceros simples son aislados y, como $I$ es compacto, hay una cantidad finita: $x_1,\dots,x_n$. Por el [teorema de la función implícita](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html), cerca de cada $(x_i,r_0)$ los ceros forman una curva continua $x=X_i(r)$, única en un entorno pequeño $J_i$, y por continuidad $f_x(X_i(r),r)$ conserva el signo. Fuera de $\bigcup J_i$, en el conjunto compacto restante de $I$, $|f(x,r_0)|$ tiene un mínimo positivo (los extremos $\pm M$ no son ceros), y por continuidad uniforme $f(x,r)$ sigue sin anularse para $r$ cercano. Quedan exactamente $n$ ceros. $\blacksquare$

∎

Un punto fijo con $f_x(x^*)\neq0$ se llama **hiperbólico** (*hyperbolic*). La conclusión: una bifurcación en la recta solo puede ocurrir donde, a la vez,

$$
f(x_0,r_0)=f_x(x_0,r_0)=0 .\tag{3.1}
$$

Aquí $f_x$ es la derivada parcial respecto de $x$. La condición es necesaria pero no suficiente: $x'=r-x^3$ la cumple en $(0,0)$ y sin embargo tiene siempre un único punto fijo, estable. Para que haya cambio hacen falta dos tipos de condiciones más: de **no degeneración** (*non-degeneracy*: el primer término que no se anula tiene el orden esperado) y de **transversalidad** (*transversality*: el parámetro de verdad empuja la curva a través del punto crítico).

## Silla-nodo: dos equilibrios que chocan y desaparecen

La pesca con cuota del [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), $x'=x(1-x)-h$, ya la tenía: con $h<\tfrac14$ hay dos equilibrios, con $h>\tfrac14$ ninguno.

**Observación 3.3** (La galería). **Pesca con cuota** $x'=x(1-x)-h$ (entró en el [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html)): con $h=0{,}2$ los equilibrios son $0{,}276393$ y $0{,}723607$; con $h=0{,}24$, $0{,}4$ y $0{,}6$; con $h=h_c=\tfrac14$ se funden en $x=\tfrac12$.

Esa forma de morir es la **silla-nodo** (*saddle-node*; también **pliegue**, *fold*): un equilibrio estable y uno inestable se acercan, chocan y se aniquilan. El nombre viene del plano, donde los que chocan son una silla y un nodo.

**Teorema 3.4** (silla-nodo). Sea $f$ de clase $C^2$ y supongamos que en $(x_0,r_0)$:

1. $f=0$ y $f_x=0$ (el candidato [(3.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#eq:sd03-candidato));
2. **no degeneración:** $a=\tfrac12 f_{xx}(x_0,r_0)\neq0$;
3. **transversalidad:** $b=f_r(x_0,r_0)\neq0$.

Entonces hay un entorno de $(x_0,r_0)$ donde los puntos fijos son los puntos de una curva $r=R(x)$, con $R(x_0)=r_0$, $R'(x_0)=0$ y $R''(x_0)=-2a/b\neq0$. Para $r$ de un lado de $r_0$ (el de $(r-r_0)\,ab<0$) hay dos puntos fijos, uno estable y uno inestable; del otro lado no hay ninguno; en $r=r_0$ hay uno, semiestable. Además $x^*_\pm\approx x_0\pm\sqrt{-(b/a)(r-r_0)}$.

La idea es resolver al revés: como $f$ depende de verdad de $r$, en lugar de despejar $x$ se despeja $r$.

**Demostración · [Teorema 3.4](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-sn).** Como $f_r(x_0,r_0)=b\neq0$, el teorema de la función implícita da, cerca del punto, una única función $R$ de clase $C^2$ con $f(x,R(x))=0$ y $R(x_0)=r_0$. Derivando una vez, $f_x+f_r R'=0$, y en $x_0$, con $f_x=0$, queda $R'(x_0)=0$. Derivando otra vez, $f_{xx}+2f_{xr}R'+f_{rr}R'^2+f_rR''=0$, y en $x_0$: $2a+bR''(x_0)=0$.

Como $R''(x_0)\neq0$, $R'$ cambia de signo en $x_0$: $R$ es estrictamente monótona a cada lado y tiene en $x_0$ un extremo estricto, un mínimo si $-2a/b>0$ y un máximo si es negativo. Por el valor intermedio, cada $r$ cercano a $r_0$ del lado del recorrido de $R$ se toma exactamente dos veces, en $x_-<x_0<x_+$; del otro lado, nunca. Ese lado es el de $(r-r_0)$ con el signo de $-a/b$, es decir $(r-r_0)ab<0$.

Estabilidad: de la primera derivada, $f_x(x,R(x))=-f_r(x,R(x))\,R'(x)$. Cerca del punto, $f_r$ tiene el signo constante de $b$ y $R'$ tiene signos opuestos a cada lado de $x_0$: un punto fijo tiene $f_x<0$ (estable) y el otro $f_x>0$ (inestable). En $r=r_0$, $f(x,r_0)=a(x-x_0)^2+o((x-x_0)^2)$ no cambia de signo: es semiestable. La fórmula de $x^*_\pm$ sale de $R(x)-r_0\approx-(a/b)(x-x_0)^2$. $\blacksquare$

∎

Comprobación con la pesca ($h$ hace de $r$): en $(\tfrac12,\tfrac14)$, $f_x=1-2x=0$, $f_{xx}=-2$ y $f_h=-1$. Las tres condiciones se cumplen y hay puntos fijos del lado $(h-\tfrac14)(-1)(-1)<0$, o sea $h<\tfrac14$.

*Diagrama: **El diagrama de la silla-nodo $x'=r+x^2$.** En horizontal el parámetro, en vertical los puntos fijos. Las dos ramas, estable abajo (continua) e inestable arriba (guiones), se unen en el pliegue. Las flechas verticales son el flujo: a la derecha del pliegue todo sube.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-2))

### El fantasma: el paso lento después del choque

Pasado el valor crítico no queda ningún punto fijo, pero el sistema no lo olvida de inmediato. Donde estaba el choque la velocidad es casi cero.

**Proposición 3.5** (el tiempo del cuello de botella). Para $r>0$, la solución de $x'=r+x^2$ recorre toda la recta, de $-\infty$ a $+\infty$, en un tiempo $T=\pi/\sqrt r$.

**Demostración · [Proposición 3.5](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-cuello).** Como $x'>0$, se puede medir el tiempo en función de $x$: $dt=dx/(r+x^2)$. Entonces

$$
T=\int_{-\infty}^{\infty}\frac{dx}{r+x^2}=\frac1{\sqrt r}\Big[\arctan\frac{x}{\sqrt r}\Big]_{-\infty}^{\infty}=\frac{\pi}{\sqrt r}.\qquad\blacksquare
$$

∎

Con $r=0{,}1$, $0{,}01$ y $0{,}001$ salen $T=9{,}934588$, $31{,}415927$ y $99{,}345883$: cien veces más cerca del crítico, diez veces más tiempo. Casi todo ese tiempo se gasta cerca de $x=0$, el **fantasma** (*ghost*) de los equilibrios que ya no están. Ese frenado cerca de la bifurcación se llama **ralentización crítica** (*critical slowing down*). En una silla-nodo general, con $\mu=r-r_0$ y $ab\mu>0$, el paso tarda aproximadamente $\pi/\sqrt{ab\mu}$.

*Diagrama: **La meseta del cuello.** Soluciones de $x'=r+x^2$ desde $x=-3$. Con $r=0{,}01$ la curva se queda casi plana mucho más tiempo que con $r=0{,}1$. Antes y después de la meseta, el movimiento es rápido.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-3))

## Transcrítica: dos equilibrios que intercambian estabilidad

La **transcrítica** (*transcritical*) aparece en modelos con un equilibrio que no puede desaparecer: sin peces no nacen peces, sin fotones no hay emisión estimulada. Si ese equilibrio $x=0$ existe para todo $r$, la silla-nodo está prohibida y aparece otra cosa.

**Observación 3.6** (La galería). **El láser** $x'=rx-x^2$ (entró en el [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html)): $x$ es el número de fotones, reescalado, y $r=0$ es el umbral. Solo tiene sentido físico $x\ge0$.

**Teorema 3.7** (transcrítica). Sea $f$ de clase $C^2$ con $f(x_0,r)=0$ para todo $r$ cerca de $r_0$ (hay una rama que existe siempre) y supongamos que en $(x_0,r_0)$:

1. $f_x=0$;
2. **no degeneración:** $a=\tfrac12 f_{xx}\neq0$;
3. **transversalidad:** $b=f_{xr}\neq0$.

Entonces cerca del punto hay exactamente dos ramas de equilibrios: $x=x_0$ y $x=X(r)$, con $X(r_0)=x_0$ y $X'(r_0)=-b/a$. Se cruzan en $r_0$ e **intercambian la estabilidad**.

**Demostración · [Teorema 3.7](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-tc).** Tomemos $x_0=0$ y $r_0=0$. Como $f(0,r)=0$, se puede sacar un factor $x$: $f(x,r)=x\,g(x,r)$, con $g(x,r)=\int_0^1f_x(tx,r)\,dt$, de clase $C^1$. Además $g(0,0)=f_x(0,0)=0$, $g_x(0,0)=\int_0^1 t f_{xx}\,dt=a$ y $g_r(0,0)=b$. Los equilibrios son $x=0$ o $g=0$. Como $g_x=a\neq0$, la función implícita da $x=X(r)$ única con $g(X(r),r)=0$, y $X'(0)=-g_r/g_x=-b/a\neq0$: para $r\neq0$, $X(r)\neq0$.

Estabilidad. En $x=0$: $f_x(0,r)=g(0,r)=br+o(r)$. En $x=X(r)$: $f_x=g+x\,g_x=X(r)\,g_x(X(r),r)$, que es $(-br/a)\cdot a+o(r)=-br+o(r)$. Los dos signos son opuestos, y se dan vuelta al cruzar $r=0$. $\blacksquare$

∎

En el láser $f_{xx}=-2$ y $f_{xr}=1$. Con $r<0$ el cero es estable (no hay luz) y la rama $x=r$, negativa, no es física. Con $r>0$ el cero es inestable y el láser se enciende con intensidad $r$, que crece de a poco desde cero.

Un ejemplo corto con la logística: si la flota pesca en proporción a lo que hay, $q\,x$ en lugar de una cuota fija, queda $x'=x(1-x)-qx=(1-q)x-x^2$. Es el láser con $r=1-q$: el cero siempre es equilibrio, y en $q=1$ (pescar tanto como lo que la población crece) el equilibrio $x=1-q$ cruza el cero. Con $q<1$ la población se sostiene en $1-q$; con $q>1$ se extingue. Aquí el colapso es gradual, a diferencia de la cuota fija, que la hunde de golpe.

*Diagrama: **La transcrítica $x'=rx-x^2$.** La recta $x=0$ (horizontal) y la recta $x=r$ (diagonal) se cruzan en el origen. Cada una es continua donde es estable y con guiones donde es inestable: cambian de papel en el cruce.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-4))

## Horquilla supercrítica y subcrítica

Muchos sistemas tienen una simetría izquierda-derecha: una regla apretada por las puntas puede pandear hacia un lado o hacia el otro. Si $x$ describe cuánto se dobló, la ecuación no cambia al reemplazar $x$ por $-x$, es decir, $f$ es **impar** (*odd function*): $f(-x,r)=-f(x,r)$. Entonces $x=0$ siempre es equilibrio, y $f_{xx}(0,r)=0$: la transcrítica queda excluida. Aparece la **horquilla** (*pitchfork*).

**Teorema 3.8** (horquilla). Sea $f$ de clase $C^3$, impar en $x$, y supongamos que en $(0,r_0)$:

1. $f_x=0$;
2. **no degeneración:** $c=\tfrac16 f_{xxx}\neq0$;
3. **transversalidad:** $b=f_{xr}\neq0$.

Entonces, cerca del punto, los equilibrios son $x=0$ y una curva simétrica $r=R(x)$ con $R(x)=r_0-(c/b)x^2+o(x^2)$. El cero cambia de estabilidad en $r_0$, y los dos equilibrios que nacen a los lados son **estables si $c<0$** (horquilla **supercrítica**, *supercritical*) e **inestables si $c>0$** (**subcrítica**, *subcritical*).

**Demostración · [Teorema 3.8](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-pf).** Sea $r_0=0$. Como antes, $f=x\,g(x,r)$ con $g=\int_0^1f_x(tx,r)\,dt$, ahora de clase $C^2$ y **par** en $x$ (porque $f_x$ lo es). Se tiene $g(0,0)=0$, $g_r(0,0)=b$, $g_x(0,0)=0$ y $g_{xx}(0,0)=\int_0^1t^2f_{xxx}\,dt=2c$. Como $g_r\neq0$, la ecuación $g=0$ define $r=R(x)$, par porque $g$ lo es, con $R(0)=0$, $R'(0)=0$ y, derivando dos veces, $R''(0)=-g_{xx}/g_r=-2c/b$. De ahí $R(x)=-(c/b)x^2+o(x^2)$: los equilibrios no nulos existen solo del lado $r\,(c/b)<0$, y vienen de a pares $\pm x$.

En el cero, $f_x(0,r)=g(0,r)=br+o(r)$ cambia de signo. En la rama, $f_x=g+x\,g_x=x\,g_x$. Derivando $g(x,R(x))=0$ sale $g_x=-g_rR'(x)=2cx+o(x)$, así que $f_x=2cx^2+o(x^2)$: tiene el signo de $c$. $\blacksquare$

∎

La diferencia práctica es enorme. En la **supercrítica** $x'=rx-x^3$, al pasar $r=0$ el cero se vuelve inestable y el estado se desliza suavemente a $\pm\sqrt r$. En la **subcrítica** $x'=rx+x^3$, las dos ramas inestables encierran la **cuenca de atracción** (*basin of attraction*) del cero, el conjunto de estados que terminan en él, que se va achicando hasta desaparecer: pasado $r=0$ no queda ningún equilibrio estable cerca y el estado se escapa lejos.

*Diagrama: **Las dos horquillas.** A la izquierda, la supercrítica: nacen dos ramas estables alrededor de un cero que se volvió inestable. A la derecha, la subcrítica: dos ramas inestables se cierran sobre el cero estable y lo dejan sin protección.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-5))

El laboratorio pone las tres bifurcaciones una al lado de la otra.

> **Laboratorio interactivo: Las tres bifurcaciones: elige el tipo, mueve el parámetro y mira cómo nacen, chocan o se intercambian los equilibrios**
>
> Elige una forma normal y mueve $r$ de $-1$ a $1$. La gráfica muestra $f(x)$: los puntos fijos son los cruces con el eje, y la lectura da $x^*$ y $f'(x^*)$. Fíjate en qué pasa con la pendiente justo en el valor crítico. «Soltar partículas» reparte puntos por la recta y los deja obedecer $x'=f(x)$.
>
> La curva es f(x). Donde está por encima del eje, x crece; por debajo, decrece. Las partículas obedecen x' = f(x).
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-lab-1

## Formas normales y el diagrama de bifurcación

Cerca de una bifurcación, casi todos los términos de $f$ son irrelevantes: mandan los de orden más bajo que no se anulan. Cambiando de escala, la ecuación se reduce a una **forma normal** (*normal form*), la más simple con el mismo comportamiento.

**Observación 3.9** (La galería). **Las formas normales** (entran aquí; vuelven en los [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) y [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html)): silla-nodo $r+x^2$; transcrítica $rx-x^2$; horquilla supercrítica $rx-x^3$ y subcrítica $rx+x^3$, con histéresis $rx+x^3-x^5$; imperfecta $h+rx-x^3$.

Se ve cómo se llega a ellas con $\mu=r-r_0$ y $x$ medido desde $x_0$. Para la silla-nodo, $x'\approx b\mu+ax^2$; con $y=ax$ y $s=ab\mu$ queda $y'=s+y^2$. Para la transcrítica, $x'\approx b\mu x+ax^2$; con $y=-ax$ y $s=b\mu$ queda $y'=sy-y^2$. Para la horquilla, $x'\approx b\mu x+cx^3$; con $y=\sqrt{|c|}\,x$ queda $y'=sy\pm y^3$, con el signo de $c$. Que los términos descartados no cambian nada (salvo una equivalencia local) es el teorema de las formas normales, que se enuncia aquí sin demostración; la demostración está en los textos de teoría de bifurcaciones, como el de Kuznetsov.

**Proposición 3.10** (equilibrios y estabilidad de las formas normales)

- **$r+x^2$:** si $r<0$, $-\sqrt{-r}$ estable y $\sqrt{-r}$ inestable; si $r=0$, $0$ semiestable; si $r>0$, ninguno.
- **$rx-x^2$:** si $r<0$, $0$ estable y $r$ inestable; si $r=0$, $0$ semiestable; si $r>0$, $0$ inestable y $r$ estable.
- **$rx-x^3$:** si $r\le0$, solo $0$, estable; si $r>0$, $0$ inestable y $\pm\sqrt r$ estables.
- **$rx+x^3$:** si $r<0$, $0$ estable y $\pm\sqrt{-r}$ inestables; si $r\ge0$, solo $0$, inestable.

**Demostración · [Proposición 3.10](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-normales).** Los equilibrios salen de factorizar, y la estabilidad del signo de $f'$. Silla-nodo: $x^2=-r$, con $f'=2x$. Transcrítica: $x(r-x)=0$, con $f'=r-2x$, que vale $r$ en $0$ y $-r$ en $x=r$. Horquillas: $x(r\mp x^2)=0$, con $f'=r\mp3x^2$, que vale $r$ en $0$ y $-2r$ en $x^2=\pm r$. Cuando $f'=0$ (los casos $r=0$) se mira el signo de $f$: $x^2$ y $-x^2$ no cambian de signo (semiestable); $-x^3$ empuja hacia el cero (estable) y $x^3$ lo aleja (inestable). $\blacksquare$

∎

El **diagrama de bifurcación** (*bifurcation diagram*) es el mapa de todo esto: el parámetro en horizontal, los puntos fijos en vertical. Cada columna es la recta de fases de un valor de $r$. El siguiente diagrama de flujo sirve para reconocer el tipo sin dibujarlo.

*Diagrama: **Cómo reconocer una bifurcación.** Primero los candidatos ($f=0$ y $f_x=0$). Si el parámetro mueve la curva ($f_r\neq0$), es silla-nodo. Si no, mira si una rama existe siempre y si hay simetría impar.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-6))

> **Laboratorio interactivo: Diagrama de bifurcación: barre el parámetro y mira dibujarse las ramas estables e inestables**
>
> Elige una familia y pulsa «Barrer desde el principio», o mueve el deslizador. Arriba está $f(x)$ para el valor actual; abajo el diagrama se va construyendo columna por columna. Arranca en la pesca con $h=0{,}2$: compara los dos puntos fijos de la lectura con los de la galería y sigue subiendo $h$.
>
> Arriba, f(x) para el valor actual. Abajo, el diagrama se va dibujando: cada punto fijo de arriba es un punto de la columna actual.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-lab-2

## Histéresis, catástrofes e imperfección

Una horquilla subcrítica sola es un modelo incompleto: deja escapar el estado hacia el infinito. En sistemas reales un término de orden superior lo detiene. El más simple es $x'=rx+x^3-x^5$.

**Proposición 3.11** (las ramas de r x + x³ − x⁵). Los puntos fijos no nulos cumplen $x^2=\tfrac{1\pm\sqrt{1+4r}}2$. Las ramas con $x^2>\tfrac12$ son estables, las de $0<x^2<\tfrac12$ inestables, y $x=0$ es estable si $r<0$. Hay dos sillas-nodo en $r=-\tfrac14$, $x=\pm1/\sqrt2\approx\pm0{,}707107$, y una horquilla subcrítica en $r=0$.

**Demostración · [Proposición 3.11](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-hist).** Para $x\neq0$, $f=0$ equivale a $x^4-x^2-r=0$, de donde sale la fórmula en $x^2$. Sobre esas ramas $r=x^4-x^2$, así que $f'=r+3x^2-5x^4=2x^2-4x^4=2x^2(1-2x^2)$: negativa si $x^2>\tfrac12$ y positiva si $x^2<\tfrac12$. En $x=0$, $f'=r$. La curva $r=x^4-x^2$ tiene su mínimo $-\tfrac14$ en $x^2=\tfrac12$, donde $f_{xx}\neq0$ y $f_r=x\neq0$: silla-nodo. En $(0,0)$, $f$ es impar, $f_{xr}=1$ y $c=1>0$: subcrítica. $\blacksquare$

∎

Ahora se hace variar $r$ muy despacio. Subiendo desde valores negativos, el sistema espera en $x=0$ hasta que $r=0$ lo vuelve inestable y entonces **salta** a $x=\pm1$. Al bajar, no regresa: sigue en la rama grande, que es estable, hasta $r=-\tfrac14$, donde desaparece y cae a $0$. El camino de ida no es el de vuelta. Eso es **histéresis** (*hysteresis*): el estado actual depende de la historia y no solo del parámetro.

*Diagrama: **El ciclo de histéresis.** Entre $r=-\tfrac14$ y $r=0$ conviven dos estados estables: el reposo y la rama grande. Las flechas son los dos saltos, uno al subir y otro al bajar, en lugares distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-7))

> **Laboratorio interactivo: Histéresis: sube y baja el parámetro despacio y mira que el sistema no vuelve por el mismo camino**
>
> Usa «Subir despacio» y «Bajar despacio», o el deslizador. El punto negro es el estado y la traza muestra por dónde pasó. Comprueba que salta al subir en un valor de $r$ y cae al bajar en otro, y que con $r=-0{,}1$ puede estar en dos estados distintos según de dónde venga. «Otra semilla» cambia el ruido que decide si el salto es hacia arriba o hacia abajo.
>
> El punto negro es el estado. El sistema siempre tiene un ruido diminuto, así que se queda en una rama mientras sea estable. La traza azul es al subir r y la naranja al bajar.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-lab-3

### Imperfección: la simetría nunca es exacta

Ninguna regla es perfectamente recta. Una pequeña asimetría $h$ convierte la horquilla supercrítica en

$$
x'=h+rx-x^3 .\tag{3.2}
$$

**Proposición 3.12** (la imperfecta y su curva crítica). Si $r\le0$, [(3.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#eq:sd03-imperfecta) tiene un solo punto fijo. Si $r>0$, sea

$$
h_c(r)=\frac{2}{3\sqrt3}\,r^{3/2}.\tag{3.3}
$$

Hay tres puntos fijos si $|h|<h_c(r)$ (estable, inestable, estable), uno si $|h|>h_c(r)$ y dos si $|h|=h_c(r)$.

**Demostración · [Proposición 3.12](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-hc).** $f'(x)=r-3x^2$. Si $r\le0$, $f$ es estrictamente decreciente y va de $+\infty$ a $-\infty$: un solo cero. Si $r>0$, $f$ baja hasta $x=-\sqrt{r/3}$, sube hasta $x=\sqrt{r/3}$ y vuelve a bajar. En el mínimo, $f=h-\tfrac{2r}{3}\sqrt{r/3}=h-h_c$; en el máximo, $f=h+h_c$. Hay tres ceros si el mínimo es negativo y el máximo positivo, o sea $|h|<h_c$; en cada tramo decreciente el cero es estable y en el creciente, inestable. Si $|h|>h_c$ el mínimo y el máximo tienen el mismo signo y queda uno. Si $|h|=h_c$, uno de los extremos toca el eje: es un cero doble, además del cero simple del otro lado. $\blacksquare$

∎

En $r=1$, $h_c=0{,}384900$. La curva $27h^2=4r^3$, que es lo mismo que $|h|=h_c(r)$, separa en el plano $(r,h)$ las zonas de uno y de tres equilibrios. Sus dos brazos se unen en el origen en punta, una **cúspide** (*cusp*). Cruzar un brazo es una silla-nodo (con $h$ como parámetro, $f_h=1$ y $f_{xx}=-6x\neq0$). René Thom llamó **catástrofes** (*catastrophe*) a estos saltos, y esta es la catástrofe de la cúspide.

*Diagrama: **La horquilla rota.** Arriba, el plano de parámetros con la cúspide. Abajo, el diagrama para $h=0{,}1$: la rama de arriba continúa sin sobresaltos y el par inferior nace aparte, en una silla-nodo en $r=3\,(h/2)^{2/3}=0{,}407$. La horquilla perfecta era un caso frágil.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-8))

> **Laboratorio interactivo: Imperfección: agrega una pequeña asimetría a la horquilla y mira cómo se rompe**
>
> Mueve la asimetría $h$ y el parámetro $r$; también puedes arrastrar el punto en el plano $(r,h)$. Empieza en $h=0{,}1$, $r=1$, donde $|h|<h_c$. Pulsa «Quitar la asimetría» para recuperar la horquilla y vuelve a poner $h$ muy chico, positivo y negativo: compara qué rama queda unida al equilibrio de la izquierda en cada caso.
>
> Arriba, x* contra r para la asimetría elegida. Abajo, el plano (r, h): arrastra el punto o usa los deslizadores.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-lab-4

### Práctica (en la terminal): Calcula un diagrama de bifurcación resolviendo los puntos fijos para cada parámetro

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a hallar con NumPy las raíces de $rx+x^3-x^5$ para muchos valores de $r$, clasificarlas por el signo de la derivada y dibujarlas.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `diagrama_bifurcacion.py` y ejecútalo con `python diagrama_bifurcacion.py`.

```
"""Diagrama de bifurcación de x' = r x + x^3 - x^5: los puntos fijos para cada r.

Uso: python diagrama_bifurcacion.py
"""
import sys

import matplotlib.pyplot as plt
import numpy as np

sys.stdout.reconfigure(encoding="utf-8")

def coeficientes(r):
    """f(x, r) como polinomio en x, del grado más alto al término constante."""
    return [-1, 0, 1, 0, r, 0]

def puntos_fijos(r):
    """Raíces reales de f y si cada una es estable (f' < 0)."""
    c = coeficientes(r)
    reales = sorted(z.real for z in np.roots(c) if abs(z.imag) < 1e-7)
    derivada = np.polyder(c)
    return [(x, np.polyval(derivada, x) < 0) for x in reales]

for r in (-0.3, -0.2, -0.1, 0.1):
    texto = ", ".join(f"{x:+.6f} ({'estable' if e else 'inestable'})" for x, e in puntos_fijos(r))
    print(f"r = {r:+.2f}: {texto}")

# los valores de r donde cambia la cantidad de puntos fijos
rs = np.linspace(-0.4, 0.3, 7001) + 5e-5
cuantos = [len(puntos_fijos(r)) for r in rs]
for a, b, na, nb in zip(rs, rs[1:], cuantos, cuantos[1:]):
    if na != nb:
        print(f"la cantidad pasa de {na} a {nb} cerca de r = {(a + b) / 2:+.4f}")

r_est, x_est, r_ine, x_ine = [], [], [], []
for r in np.linspace(-0.4, 0.3, 1401):
    for x, estable in puntos_fijos(r):
        (r_est if estable else r_ine).append(r)
        (x_est if estable else x_ine).append(x)

fig, ax = plt.subplots(figsize=(6.5, 4.5))
ax.plot(r_est, x_est, ".", ms=2.5, color="tab:green", label="estable")
ax.plot(r_ine, x_ine, ".", ms=1.2, color="tab:red", label="inestable")
ax.set_xlabel("r")
ax.set_ylabel("x*")
ax.set_title("x' = r x + x³ − x⁵")
ax.legend()
fig.tight_layout()
plt.savefig("diagrama_bifurcacion.png", dpi=120)
plt.show()
```

2. En esta máquina la salida fue la siguiente. Después cambia `coeficientes` por una forma normal, por ejemplo `[1, 0, r]` para $r+x^2$, y vuelve a correrlo.

```
r = -0.30: +0.000000 (estable)
r = -0.20: -0.850651 (estable), -0.525731 (inestable), +0.000000 (estable), +0.525731 (inestable), +0.850651 (estable)
r = -0.10: -0.941965 (estable), -0.335711 (inestable), +0.000000 (estable), +0.335711 (inestable), +0.941965 (estable)
r = +0.10: -1.044800 (estable), +0.000000 (inestable), +1.044800 (estable)
la cantidad pasa de 1 a 5 cerca de r = -0.2500
la cantidad pasa de 5 a 3 cerca de r = -0.0000
```

**Qué observar:** la cuenta cambia solo en $r=-\tfrac14$ (dos sillas-nodo a la vez, una arriba y otra abajo) y en $r=0$ (una horquilla subcrítica). En la figura no se unen los puntos con líneas, así que las ramas se ven sin saltos falsos entre una y otra.

## Un insecto que arrasa un bosque: el modelo de la oruga del abeto

La **oruga de las yemas del abeto** (*spruce budworm*) vive durante décadas en densidades bajas en los bosques del este de Canadá y, cada tanto, en pocos años se multiplica y deja los árboles sin follaje. Ludwig, Jones y Holling propusieron en 1978 explicarlo así: la población cambia en meses y el bosque en años, de modo que, para la oruga, el bosque es un parámetro que se mueve despacio. Las aves la comen, pero se sacian cuando hay muchas. Reescalada, la ecuación es

$$
x'=rx\Big(1-\frac xk\Big)-\frac{x^2}{1+x^2},\tag{3.4}
$$

con $x$ la población, $r$ la tasa de crecimiento, $k$ la capacidad de soporte y el último término la depredación, que se acerca a $1$ cuando $x$ es grande. Para simplificar, aquí se mueve $r$ (el bosque que crece) y se deja $k$ fijo.

**Observación 3.13** (La galería). **La oruga del abeto** $x'=rx(1-x/k)-\dfrac{x^2}{1+x^2}$ (entra aquí; vuelve en el [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)), con $k=10$. El valor $k=10$ es el de este curso, para que las curvas se vean bien; las estimaciones del artículo dan una capacidad bastante mayor.

Además de $x=0$ (inestable, porque $f'(0)=r>0$), los equilibrios positivos cumplen $r(1-x/k)=x/(1+x^2)$: son los cruces de una recta con una curva que sube y baja. Girar la recta (cambiar $r$) crea o destruye cruces.

*Diagrama: **La recta y la curva.** Con $k=10$ y $r=0{,}5$ hay tres cruces: $0{,}683375$ (estable), $2$ (inestable) y $7{,}316625$ (estable). Las rectas con guiones, $r=0{,}384$ y $r=0{,}560$, son tangentes a la curva: ahí un par de cruces se funde en una silla-nodo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-9))

**Proposición 3.14** (la curva de bifurcación de la oruga). Las sillas-nodo de [(3.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#eq:sd03-oruga) forman, para $x>1$, la curva paramétrica

$$
\begin{gathered}k(x)=\frac{2x^3}{x^2-1},\\ r(x)=\frac{2x^3}{(1+x^2)^2}.\end{gathered}\tag{3.5}
$$

Su cúspide está en $x=\sqrt3$, con $k=3\sqrt3\approx5{,}196152$ y $r=3\sqrt3/8\approx0{,}649519$. Si $k\le3\sqrt3$ hay un solo equilibrio positivo para todo $r$. Si $k>3\sqrt3$, sean $a<\sqrt3<b$ las dos soluciones de $k(x)=k$; hay tres equilibrios positivos exactamente cuando $r(b)<r<r(a)$.

**Demostración · [Proposición 3.14](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#sd03-pliegues).** Para $0<x<k$ define $p(x)=\dfrac{x}{(1+x^2)(1-x/k)}$. Entonces $f(x)=x(1-x/k)\,\big(r-p(x)\big)$: los equilibrios son las soluciones de $p(x)=r$ (no puede haber ninguno con $x\ge k$), y $f>0$ donde $p<r$. Derivando, el signo de $p'$ es el de $k-kx^2+2x^3$. Si $x\le1$ es positivo. Si $x>1$, es positivo justo cuando $k<\kappa(x)=2x^3/(x^2-1)$. Como $\kappa'(x)=2x^2(x^2-3)/(x^2-1)^2$, $\kappa$ tiene su mínimo $3\sqrt3$ en $x=\sqrt3$.

Si $k\le3\sqrt3$, $p$ es estrictamente creciente de $0$ a $\infty$: un solo equilibrio. Si $k>3\sqrt3$, $p$ sube en $(0,a)$, baja en $(a,b)$ y sube en $(b,k)$, así que hay tres soluciones si y solo si $p(b)<r<p(a)$; como $f$ tiene el signo de $r-p$, el primero y el tercero son estables y el del medio inestable. En un pliegue $p'=0$ (o sea $k=\kappa(x)$) y $r=p(x)$; sustituyendo $k$ en $p$ sale $r=2x^3/(1+x^2)^2$. Las dos ramas $x<\sqrt3$ y $x>\sqrt3$ se juntan donde $\kappa'=0$. $\blacksquare$

∎

Con $k=10$, $a=1{,}137805$ con $r=0{,}559525$, y $b=4{,}781284$ con $r=0{,}383971$. Ahí está el brote:

1. Con poco follaje ($r<0{,}384$) solo existe el equilibrio bajo, el **refugio** (*refuge*).
2. El bosque crece y $r$ sube. Aparece un equilibrio alto, pero la población no se entera: sigue en el refugio.
3. En $r=0{,}559525$ el refugio choca con el equilibrio intermedio y desaparece. La población **salta** de $x\approx1{,}14$ a $x\approx7{,}72$: el brote.
4. Para volver no basta con bajar $r$ un poco: la población sigue arriba hasta $r=0{,}383971$, y entonces cae de $x\approx4{,}78$ a $x\approx0{,}44$. En el bosque real el brote destruye el follaje y es eso lo que baja $r$, y el ciclo recomienza.

Con $r=0{,}5$, el mismo bosque admite $0{,}683375$ o $7{,}316625$: el equilibrio intermedio, $2$, es el **umbral** (*threshold*). Una inmigración de orugas que lo supere basta para disparar el brote.

*Diagrama: **El salto y la histéresis de la oruga.** Arriba, los equilibrios contra $r$ forman una S: el salto de subida ocurre en el pliegue derecho y el de bajada en el izquierdo. Abajo, el plano $(k,r)$: la línea punteada es el corte $k=10$, y las dos curvas de [(3.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#eq:sd03-param) encierran la región de tres equilibrios.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-diagrama-10))

> **Laboratorio interactivo: La oruga: mueve r y k y mira los equilibrios en la intersección de las dos curvas y la región de tres en el plano (k, r)**
>
> Mueve $r$ y $k$, o arrastra el punto en el plano de abajo. Arranca en $k=10$, $r=0{,}5$, con tres equilibrios positivos. Baja $r$ hasta que se fundan dos cruces y luego súbelo hasta que se funda el otro par; después lleva $k$ por debajo de $3\sqrt3$ y comprueba que ya no hay tres para ningún $r$.
>
> Arriba, los cruces de la recta con la curva. Abajo, el plano (k, r): arrastra el punto o usa los deslizadores. La región sombreada tiene tres puntos fijos positivos.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html#03-lab-5

> **En la práctica.** **Dónde se usan estas bifurcaciones.** El umbral de un láser es una transcrítica; el pandeo de una columna bajo carga (*buckling*) se modela con una horquilla. Los programas de **continuación numérica** (*numerical continuation*), como AUTO-07p, MatCont, PyDSTool o BifurcationKit.jl en Julia, siguen una rama de equilibrios al variar un parámetro y detectan los pliegues y los cruces, sin tener que resolver punto por punto. En ecología y en biología celular se estudian los cambios de régimen con histéresis, justamente porque deshacerlos cuesta mucho más que provocarlos.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Estudia $x'=r-x^2$: puntos fijos, estabilidad y tipo de bifurcación. ¿Del lado de qué valores de $r$ hay equilibrios?

**Pista.** Compara con la silla-nodo y mira el signo de $f'$.

**Solución.** Si $r>0$ hay $\pm\sqrt r$; como $f'=-2x$, $\sqrt r$ es estable y $-\sqrt r$ inestable. En $r=0$ hay un punto semiestable y si $r<0$, ninguno. Es una silla-nodo con $a=-1$, $b=1$: equilibrios del lado $(r-0)ab<0$, o sea $r>0$.

**Ejercicio 3.2** ★☆☆. Verifica que la pesca $x'=x(1-x)-h$ cumple las hipótesis de la silla-nodo y estima cuánto tarda la población en cruzar el cuello si $h=0{,}26$.

**Pista.** Escribe $f=-(x-\tfrac12)^2-(h-\tfrac14)$.

**Solución.** En $(\tfrac12,\tfrac14)$: $f=0$, $f_x=0$, $f_{xx}=-2\neq0$ y $f_h=-1\neq0$. Con $u=x-\tfrac12$ y $\mu=h-\tfrac14=0{,}01$, $u'=-(u^2+\mu)$: la población baja, y el paso completo tarda $\pi/\sqrt\mu=31{,}415927$ unidades de tiempo.

**Ejercicio 3.3** ★★☆. Muestra que $x'=rx-\ln(1+x)$ tiene una transcrítica en $(0,1)$, aproxima la segunda rama y da la estabilidad.

**Pista.** Calcula $f_x$, $f_{xx}$ y $f_{xr}$ en $(0,1)$.

**Solución.** $f(0,r)=0$ para todo $r$, $f_x=r-\tfrac1{1+x}$ se anula en $(0,1)$, $f_{xx}=1$ (así $a=\tfrac12$) y $f_{xr}=1$. La otra rama es $X(r)\approx-(b/a)(r-1)=-2(r-1)$. El cero es estable si $r<1$ ($f_x=r-1<0$) e inestable si $r>1$; la otra rama hace lo contrario.

**Ejercicio 3.4** ★★☆. ¿Qué bifurcación tiene $x'=rx-\operatorname{sen}x$ en $x=0$, $r=1$? Da la forma de las ramas nuevas.

**Pista.** Es impar en $x$. ¿Cuál es el signo de $f_{xxx}(0,1)$?

**Solución.** $f$ es impar, $f_x=r-\cos x=0$ en $(0,1)$, $f_{xr}=1$ y $f_{xxx}=\cos x=1$, así $c=\tfrac16>0$: horquilla subcrítica. Las ramas nuevas cumplen $r=\operatorname{sen}x/x\approx1-x^2/6$: existen para $r<1$ y son inestables.

**Ejercicio 3.5** ★★☆. Demuestra que $x'=r-x^3$ no tiene bifurcación en $r=0$, aunque $f=f_x=0$ en el origen. ¿Qué hipótesis de la silla-nodo falla?

**Pista.** Mira la monotonía de $f$ en $x$.

**Solución.** Para todo $r$, $f$ es estrictamente decreciente y tiene un único cero, $x^*=\sqrt[3]r$, con $f>0$ antes y $f<0$ después: estable. Todos los flujos tienen un punto estable y los mismos signos, así que son equivalentes. Falla la no degeneración: $f_{xx}(0,0)=0$ (sí vale $f_r=1\neq0$).

**Ejercicio 3.6** ★★★. Para $r=1$ y $h=h_c$ en $x'=h+rx-x^3$, halla los dos puntos fijos y clasifícalos.

**Pista.** El cero doble está donde $f'=0$.

**Solución.** $h_c=\tfrac2{3\sqrt3}=0{,}384900$. El cero doble está en $x=-1/\sqrt3\approx-0{,}577350$, donde $f'=0$. El otro sale de la suma de las raíces de $x^3-x-h_c$, que es $0$: $x=2/\sqrt3\approx1{,}154701$. Este es estable ($f'=1-3x^2<0$). El doble es el mínimo local de $f$ y vale $0$: $f\ge0$ cerca, así que las soluciones lo atraviesan acercándose por la izquierda y alejándose por la derecha: semiestable.

**Ejercicio 3.7** ★★★. Muestra que cuando $k\to\infty$ el pliegue de subida de la oruga tiende a $r=\tfrac12$ y el de bajada a $r=0$. ¿Qué significa?

**Pista.** Las soluciones de $\kappa(x)=k$ son $a\to1$ y $b\approx k/2$.

**Solución.** $\kappa(x)\to\infty$ cuando $x\to1^+$ y $\kappa(x)\approx2x$ para $x$ grande, así que $a\to1$ y $b\approx k/2$. Entonces $r(a)\to2/(1+1)^2=\tfrac12$ y $r(b)=2b^3/(1+b^2)^2\approx2/b\approx4/k\to0$. Con una capacidad grande, el brote es casi irreversible: hay que bajar muchísimo $r$ para volver al refugio.

**Ejercicio 3.8** ★★★. En $x'=rx+x^3-x^5$ sea $V$ el potencial, $f=-V'$, con $V(0)=0$. ¿En qué $r$ valen lo mismo el reposo y las ramas grandes?

**Pista.** Pide a la vez $V(x)=0$ y $V'(x)=0$ con $x\neq0$.

**Solución.** $V=-\tfrac r2x^2-\tfrac14x^4+\tfrac16x^6$. $V'=0$ con $x\neq0$ da $r=x^4-x^2$. $V=0$ da $-\tfrac r2-\tfrac{x^2}4+\tfrac{x^4}6=0$. Sustituyendo, $\tfrac{x^2}4=\tfrac{x^4}3$, de donde $x^2=\tfrac34$ y $r=-\tfrac3{16}$. En ese valor los tres pozos están a la misma altura; no coincide con ninguno de los dos saltos, que ocurren cuando un pozo desaparece.

## Con la IA

### Prompt para la IA: Ponme una familia y yo digo qué bifurcación es

```
Dame una ecuación x' = f(x, r) que no sea una forma normal. Yo diré dónde están los candidatos, qué condiciones de no degeneración y transversalidad se cumplen y de qué tipo es la bifurcación. Corrige cada paso y avisa si me salté una hipótesis.
```

### Prompt para la IA: Cambios de régimen con histéresis en la vida real

```
Ayúdame a pensar un ejemplo (ecología, economía o ingeniería) donde haya dos estados estables y un salto. Pregúntame cuál es el parámetro lento, cuál la variable rápida y qué tendría que pasar para volver atrás. No des datos numéricos que no puedas citar.
```

## La idea clave

Un parámetro que cambia poco a poco casi nunca cambia el comportamiento: los equilibrios simples persisten. Los cambios ocurren donde $f=0$ y $f_x=0$, y son de pocos tipos: la silla-nodo crea o destruye un par, la transcrítica intercambia estabilidades, la horquilla divide un equilibrio en tres y la imperfección la rompe. Cuando hay dos estados estables, el sistema recuerda su historia. **Un cambio pequeño en un parámetro puede cambiar el comportamiento entero: eso es una bifurcación.**

## Pruébate

### Pruébate

- **¿Qué condición debe cumplir un punto para que pueda haber bifurcación ahí?**
  Respuesta: $f=0$ y $f_x=0$; un equilibrio con $f_x\neq0$ persiste.
- **¿Cuáles son las condiciones de una silla-nodo además de la anterior?**
  Respuesta: $f_{xx}\neq0$ (no degeneración) y $f_r\neq0$ (transversalidad).
- **¿Cuánto tarda en cruzar el cuello $x'=r+x^2$ si $r=0{,}01$?**
  Respuesta: $\pi/\sqrt r=31{,}415927$.
- **¿Qué distingue la horquilla supercrítica de la subcrítica?**
  Respuesta: El signo de $f_{xxx}$: si es negativo nacen ramas estables y el cambio es suave; si es positivo, ramas inestables y hay salto.
- **¿Por qué la oruga no vuelve al refugio apenas $r$ baja de $0{,}56$?**
  Respuesta: Hay histéresis: la rama alta sigue siendo estable hasta $r=0{,}383971$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una bifurcación global y en qué se distingue de las locales de este capítulo?
   Pista: busca «global bifurcation homoclinic heteroclinic».
2. ¿Cuáles son las siete catástrofes elementales de Thom?
   Pista: busca «elementary catastrophes fold cusp swallowtail».
3. ¿Cómo sigue un programa de continuación una rama que da la vuelta en un pliegue, donde ya no se puede parametrizar por $r$?
   Pista: busca «pseudo-arclength continuation».
4. ¿Qué pasa con la horquilla cuando la simetría la tiene un sistema de varias variables, como una red de neuronas?
   Pista: busca «symmetry breaking bifurcation equivariant».
5. ¿Qué es la carga crítica de Euler y de dónde sale?
   Pista: busca «Euler critical load column buckling».

## Para saber más

### Para saber más

- [Bifurcation theory](https://en.wikipedia.org/wiki/Bifurcation_theory) · panorama de bifurcaciones locales y globales, en inglés
- [Saddle-node bifurcation en Scholarpedia](http://www.scholarpedia.org/article/Saddle-node_bifurcation) · las condiciones y la forma normal, en inglés
- [Cusp bifurcation en Scholarpedia](http://www.scholarpedia.org/article/Cusp_bifurcation) · la cúspide y la histéresis, en inglés
- [Pitchfork bifurcation](https://en.wikipedia.org/wiki/Pitchfork_bifurcation) · horquilla supercrítica y subcrítica, en inglés
- [Ludwig, Jones y Holling, 1978](https://doi.org/10.2307/3939) · el artículo original de la oruga y el bosque, en inglés
- [AUTO-07p](https://github.com/auto-07p/auto-07p) · continuación y bifurcaciones, con código abierto
- [numpy.roots](https://numpy.org/doc/stable/reference/generated/numpy.roots.html) · las raíces de un polinomio, como en la práctica

---

# Del lineal al no lineal: linealización, Hartman-Grobman y variedades

*Dos especies comen el mismo pasto. Según cuántos conejos y cuántas ovejas haya al principio, sobreviven unos u otras, y la frontera entre los dos destinos es una curva que pasa por un equilibrio donde nadie se queda. Para entender esa curva basta mirar de cerca: junto a casi todo punto fijo, un sistema no lineal se ve como su aproximación lineal. Este capítulo repasa la clasificación de los sistemas lineales del plano, define el jacobiano y los puntos hiperbólicos, demuestra que valores propios con parte real negativa dan estabilidad y enuncia (y prueba en una dimensión) el teorema de Hartman-Grobman, muestra cuándo la linealización no decide y calcula las variedades estable e inestable, las separatrices y las cuencas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un campo tiene conejos y ovejas. Los dos comen el mismo pasto, así que cada especie frena a la otra además de frenarse a sí misma. Empiezas con la mitad de cada una y al final solo quedan conejos; con unas ovejas más al principio, solo quedan ovejas. En medio hay un punto donde las dos poblaciones pueden quedarse quietas, pero cualquier empujón las saca. Ese punto y las curvas que pasan por él organizan todo el dibujo, y para hallarlas no hace falta resolver ninguna ecuación: basta aproximar el sistema por uno lineal cerca de cada equilibrio. La aproximación a veces dice la verdad completa y a veces nada; saber cuándo es el tema de este capítulo.

Se usa la leyenda del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): punto estable lleno, repulsor (*repeller*, punto del que se alejan las órbitas) hueco, silla hueca con cruz y centro con un punto; la variedad estable va con guiones y la inestable, gruesa. El flujo se escribe $\varphi_t(\mathbf x)$ y un campo plano, $\mathbf x'=\mathbf f(\mathbf x)$, con $\mathbf x\in\mathbb R^2$.

## Repaso: el diagrama de traza y determinante (a fondo en «Ecuaciones diferenciales»)

> **Imagínalo así.** Antes de cruzar una ciudad con calles curvas, se aprende a leer el plano de una cuadrícula. Los sistemas lineales son la cuadrícula: se resuelven del todo y solo hay un puñado de dibujos posibles. Cerca de un punto, una ciudad curva se parece a una cuadrícula.

Un **sistema lineal** (*linear system*) del plano es $\mathbf x'=A\mathbf x$ con $A$ una matriz real de $2\times2$. El origen es siempre punto fijo, y el dibujo lo deciden los **valores propios** (*eigenvalues*, los $\lambda$ con $A\mathbf v=\lambda\mathbf v$ para un $\mathbf v\neq0$, el **vector propio**, *eigenvector*; ver [Álgebra lineal, valores propios](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html)). Cada par propio da una solución $e^{\lambda t}\mathbf v$. Los métodos de solución están en [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html); aquí solo se necesita el mapa.

Con la **traza** (*trace*) $\tau$ y el **determinante** (*determinant*) $\Delta$ de $A$,

$$
\lambda^2-\tau\lambda+\Delta=0,\qquad\lambda=\frac{\tau\pm\sqrt{\tau^2-4\Delta}}{2},\qquad\lambda_1\lambda_2=\Delta,\quad\lambda_1+\lambda_2=\tau .\tag{4.1}
$$

**Proposición 4.1** (clasificación por traza y determinante). Sea $A$ de $2\times2$.

- Si $\Delta<0$: valores propios reales de signos opuestos (**silla**, *saddle*).
- Si $\Delta>0$ y $\tau^2-4\Delta\ge0$: reales del mismo signo que $\tau$ (**nodo**, *node*; si $\tau^2=4\Delta$, nodo degenerado o **estrella**, *star node*, donde todas las direcciones son propias).
- Si $\Delta>0$ y $\tau^2-4\Delta<0$: un par complejo conjugado con parte real $\tau/2$: **foco** o espiral (*focus, spiral*) si $\tau\ne0$ y **centro** (*center*) si $\tau=0$.
- Si $\Delta=0$: un valor propio es cero y los puntos fijos no son aislados.

En nodos y focos, $\tau<0$ da estabilidad y $\tau>0$ inestabilidad.

**Demostración · [Proposición 4.1](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-clasif).** Todo sale de [(4.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#eq:sd04-caract). Si $\Delta<0$, el discriminante $\tau^2-4\Delta$ es positivo y el producto de las raíces es negativo. Si $\Delta>0$ y las raíces son reales, tienen el mismo signo (su producto es positivo), que es el de su suma $\tau$. Si el discriminante es negativo, las raíces son $\tau/2\pm i\sqrt{4\Delta-\tau^2}/2$. Si $\Delta=0$, $\lambda=0$ es raíz y existe $\mathbf v\ne0$ con $A\mathbf v=0$: toda la recta $\mathbb R\mathbf v$ son puntos fijos. $\blacksquare$

∎

*Diagrama: **El plano de traza y determinante.** Debajo del eje, las sillas; encima, nodos y focos separados por la parábola $\Delta=\tau^2/4$; a la izquierda estables, a la derecha inestables, y en el semieje vertical los centros. Abajo, cinco retratos.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-1))

> **Laboratorio interactivo: Traza y determinante: arrastra la matriz por el diagrama y mira el retrato de fase cambiar de tipo**
>
> Arranca en la silla de conejos y ovejas, $\tau=-2$, $\Delta=-1$, con $\lambda=-1\pm\sqrt2$. Arrastra el punto por el plano $(\tau,\Delta)$ o usa los deslizadores, cruza la parábola y el eje $\tau=0$ y observa qué cambia en el retrato. Prueba las otras formas de la matriz: el mismo $(\tau,\Delta)$ da dibujos con formas distintas pero del mismo tipo.
>
> Arrastra el punto del primer dibujo o usa los deslizadores. Abajo, el retrato de fase de la matriz.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-1

**Ejemplo 4.2** (una matriz de la galería). Para $A=\begin{pmatrix}-1&-2\\-1&-1\end{pmatrix}$ se tiene $\tau=-2$ y $\Delta=(-1)(-1)-(-2)(-1)=-1<0$: es una silla, con $\lambda=-1\pm\sqrt2$, es decir $0{,}414214$ y $-2{,}414214$. Resolviendo $(A-\lambda I)\mathbf v=0$, el vector inestable es $(1,-1/\sqrt2)$ y el estable, $(1,1/\sqrt2)$. Las soluciones se acercan al origen por la dirección estable y se alejan por la inestable.

## El jacobiano y la linealización alrededor de un punto fijo

Sea $\mathbf x^*$ un punto fijo de $\mathbf x'=\mathbf f(\mathbf x)$, con $\mathbf f$ de clase $C^1$. Escribe $\mathbf x=\mathbf x^*+\mathbf u$. Como $\mathbf f(\mathbf x^*)=0$, la [regla de Taylor](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) da

$$
\mathbf u'=A\mathbf u+\mathbf r(\mathbf u),\qquad A=D\mathbf f(\mathbf x^*),\qquad\frac{|\mathbf r(\mathbf u)|}{|\mathbf u|}\to0\ \text{si}\ \mathbf u\to0 .\tag{4.2}
$$

**Definición 4.3** (jacobiano y linealización). La matriz $D\mathbf f(\mathbf x^*)$ de derivadas parciales, $a_{ij}=\partial f_i/\partial x_j(\mathbf x^*)$, es el **jacobiano** (*Jacobian*) de $\mathbf f$ en $\mathbf x^*$. El sistema $\mathbf u'=A\mathbf u$ es su **linealización** (*linearization*).

El resto $\mathbf r$ no es un detalle: es todo lo no lineal. Si $\mathbf f$ es de clase $C^2$, además $|\mathbf r(\mathbf u)|\le C|\mathbf u|^2$ cerca de $0$. La pregunta del capítulo es: ¿cuándo el retrato de $\mathbf u'=A\mathbf u$ es el del sistema verdadero cerca de $\mathbf x^*$?

**Observación 4.4** (La galería). **Conejos y ovejas** (entran aquí; vuelven en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) y el [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)): $x'=x(3-x-2y)$, $y'=y(2-x-y)$, con $x$ los conejos e $y$ las ovejas, en unidades reescaladas.

**Ejemplo 4.5** (los cuatro puntos fijos de conejos y ovejas). El jacobiano es

$$
D\mathbf f=\begin{pmatrix}3-2x-2y&-2x\\-y&2-x-2y\end{pmatrix}.
$$

Los puntos fijos salen de $x(3-x-2y)=0$ y $y(2-x-y)=0$: $(0,0)$, $(3,0)$, $(0,2)$ y $(1,1)$. Sus jacobianos, escritos por filas, son $[3,0;\,0,2]$, $[-3,-6;\,0,-1]$, $[-1,0;\,-2,-2]$ y $[-1,-2;\,-1,-1]$.

| Punto | $\lambda_1$, $\lambda_2$ | Tipo |
|---|---|---|
| $(0,0)$ | $3$, $2$ | nodo inestable |
| $(3,0)$ | $-3$, $-1$ | nodo estable |
| $(0,2)$ | $-1$, $-2$ | nodo estable |
| $(1,1)$ | $-1\pm\sqrt2$ | silla |

Sin resolver nada: el origen repele, cada especie sola es un **atractor** (*attractor*, punto al que tienden las órbitas cercanas; el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) lo define con rigor) local y la coexistencia es una silla.

*Diagrama: **Cómo analizar un sistema plano.** Puntos fijos, jacobiano, clasificación, la pregunta de hiperbolicidad, isóclinas y variedades de las sillas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-2))

Las **isóclinas** (*nullclines*) son las curvas donde una componente del campo se anula. En ellas las órbitas cruzan en vertical o en horizontal, y donde se cortan hay un punto fijo.

### Práctica (en la terminal): Jacobiano, puntos fijos y clasificación con SymPy

Vas a dejar que la computadora haga las cuentas del ejemplo y a dibujar las variedades. Usa la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con su módulo `dinamica.py`, y activa su entorno.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `jacobiano.py` en esa carpeta y ejecútalo con `python jacobiano.py`.

```
"""Puntos fijos, jacobiano y clasificación con SymPy, y el retrato de fase con las variedades de la silla.

Uso: python jacobiano.py   (con dinamica.py en la misma carpeta)
"""
import sys

import matplotlib.pyplot as plt
import numpy as np
import sympy as sp
from scipy.integrate import solve_ivp

from dinamica import retrato

sys.stdout.reconfigure(encoding="utf-8")

x, y = sp.symbols("x y", real=True)
F = sp.Matrix([x * (3 - x - 2 * y), y * (2 - x - y)])
J = F.jacobian([x, y])
print("Jacobiano:", J)

def clasificar(A):
    tau, det = A.trace(), A.det()
    disc = tau**2 - 4 * det
    if det < 0:
        return "silla"
    if det == 0 or tau == 0:
        return "no hiperbólico o sin decidir"
    forma = "nodo" if disc >= 0 else "foco"
    return forma + (" estable" if tau < 0 else " inestable")

fijos = sorted(sp.solve(F, [x, y], dict=True), key=lambda p: (float(p[x]), float(p[y])))
for p in fijos:
    A = J.subs(p)
    print(f"\n({p[x]}, {p[y]}): {clasificar(A)}   traza = {A.trace()}, det = {A.det()}")
    for valor, _, vectores in A.eigenvects():
        v = vectores[0] / vectores[0].norm()
        print(f"   λ = {valor} = {float(valor):.6f}   v = ({float(v[0]):.4f}, {float(v[1]):.4f})")

# Dibujo: las órbitas y las variedades de la silla (1, 1)
numerico = sp.lambdify((x, y), [F[0], F[1]], "numpy")
f = lambda u: numerico(u[0], u[1])
ax = retrato(f, (0, 3.5), (0, 2.8), [(0.2, 0.1), (0.1, 0.2), (3.4, 0.6), (3.4, 2.6), (1.6, 2.7), (0.5, 2.7)], T=20)

def salir(t, u):  # se detiene al salir del recuadro
    return min(u[0] + 0.05, u[1] + 0.05, 4 - u[0], 3.5 - u[1])

salir.terminal = True
valores, vectores = np.linalg.eig(np.array(J.subs({x: 1, y: 1}), dtype=float))
for lam, v in zip(valores.real, vectores.real.T):
    T = 60 if lam > 0 else -60  # inestable hacia adelante, estable hacia atrás
    for signo in (1, -1):
        s = solve_ivp(lambda t, u: f(u), (0, T), np.array([1.0, 1.0]) + signo * 1e-5 * v,
                      events=salir, rtol=1e-9, atol=1e-11, max_step=0.05)
        ax.plot(s.y[0], s.y[1], "C3--" if lam < 0 else "C0", lw=2.5)
ax.plot([0, 3, 0, 1], [0, 0, 2, 1], "ko")
ax.set_title("Conejos (x) y ovejas (y): variedades de la silla")
plt.savefig("jacobiano.png", dpi=120)
plt.show()
```

2. Cambia el `2 * y` de la primera ecuación por `y / 2`, la segunda por `y * (2 - x / 2 - y)` y vuelve a ejecutarlo (ajusta el punto `{x: 1, y: 1}` y la lista `[0, 3, 0, 1], [0, 0, 2, 1]` a los nuevos equilibrios que imprima).

Con el programa sin cambios, la salida empieza así:

```
Jacobiano: Matrix([[-2*x - 2*y + 3, -2*x], [-y, -x - 2*y + 2]])

(0, 0): nodo inestable   traza = 5, det = 6
   λ = 2 = 2.000000   v = (0.0000, 1.0000)
   λ = 3 = 3.000000   v = (1.0000, 0.0000)

(0, 2): nodo estable   traza = -3, det = 2
   λ = -2 = -2.000000   v = (0.0000, 1.0000)
   λ = -1 = -1.000000   v = (-0.4472, 0.8944)

(1, 1): silla   traza = -2, det = -1
   λ = -1 + sqrt(2) = 0.414214   v = (-0.8165, 0.5774)
   λ = -sqrt(2) - 1 = -2.414214   v = (0.8165, 0.5774)
```

**Qué observar:** SymPy da los valores propios exactos; los vectores pueden salir con el signo cambiado respecto del texto, porque $\mathbf v$ y $-\mathbf v$ son la misma dirección. En la figura, la curva roja de guiones separa las órbitas que terminan en un eje de las que terminan en el otro.

## Puntos hiperbólicos y el teorema de Hartman-Grobman

**Definición 4.6** (punto fijo hiperbólico). $\mathbf x^*$ es **hiperbólico** (*hyperbolic*) si ningún valor propio de $D\mathbf f(\mathbf x^*)$ tiene parte real cero. En el plano: $\Delta\ne0$ y no se da a la vez $\Delta>0$, $\tau=0$.

Hiperbólico quiere decir que las direcciones se contraen o se estiran, ninguna es neutra. Por eso un resto pequeño no puede cambiar la conclusión. La primera prueba es la estabilidad. Recuerda que $\mathbf x^*$ es **estable** (*stable*) si toda órbita que empieza cerca se queda cerca, y **asintóticamente estable** (*asymptotically stable*) si además tiende a $\mathbf x^*$.

**Teorema 4.7** (estabilidad por la linealización). Si todos los valores propios de $A=D\mathbf f(\mathbf x^*)$ tienen parte real negativa, $\mathbf x^*$ es asintóticamente estable y las soluciones cercanas convergen exponencialmente.

La idea: construir una «energía» cuadrática que el sistema lineal disipa, y ver que el resto no alcanza para reponerla.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-estab).** Traslada $\mathbf x^*$ a $0$, de modo que $\mathbf u'=A\mathbf u+\mathbf r(\mathbf u)$. La [forma de Jordan](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html) da constantes $C,\alpha>0$ con $\|e^{At}\|\le Ce^{-\alpha t}$, así que converge

$$
P=\int_0^\infty e^{A^{\mathsf T}t}e^{At}\,dt .
$$

$P$ es simétrica y $\mathbf u^{\mathsf T}P\mathbf u=\int_0^\infty|e^{At}\mathbf u|^2dt>0$ si $\mathbf u\ne0$. Además

$$
A^{\mathsf T}P+PA=\int_0^\infty\frac{d}{dt}\big(e^{A^{\mathsf T}t}e^{At}\big)dt=0-I=-I .
$$

Sea $V(\mathbf u)=\mathbf u^{\mathsf T}P\mathbf u$, con $\mu_m|\mathbf u|^2\le V\le\mu_M|\mathbf u|^2$ (menor y mayor valor propio de $P$; se llaman $\mu$ para no confundirlos con los $\lambda$ de $A$). A lo largo de las soluciones,

$$
V'=\mathbf u^{\mathsf T}(A^{\mathsf T}P+PA)\mathbf u+2\mathbf u^{\mathsf T}P\,\mathbf r(\mathbf u)\le-|\mathbf u|^2+2\mu_M|\mathbf u|\,|\mathbf r(\mathbf u)| .
$$

Por [(4.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#eq:sd04-taylor) hay $\delta>0$ con $|\mathbf r(\mathbf u)|\le|\mathbf u|/(4\mu_M)$ si $|\mathbf u|\le\delta$; allí $V'\le-|\mathbf u|^2/2\le-V/(2\mu_M)$. Sea $c=\mu_m\delta^2$: el conjunto $\{V\le c\}$ está dentro del disco $|\mathbf u|\le\delta$. Una solución que empieza en él no puede salir, porque $V$ no crece mientras está dentro; en consecuencia existe para todo $t\ge0$. Integrando, $V(t)\le V(0)e^{-t/(2\mu_M)}$, y entonces

$$
|\mathbf u(t)|\le\sqrt{\mu_M/\mu_m}\;|\mathbf u(0)|\,e^{-t/(4\mu_M)} .\qquad\blacksquare
$$

∎

*Diagrama: **La prueba en un dibujo.** El disco donde el resto es chico, dentro una elipse $V\le c$ y una órbita que entra hacia $\mathbf x^*$ sin volver a salir.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-3))

Esta $V$ es una **función de Lyapunov** (*Lyapunov function*), tema del [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html). Si algún valor propio tiene parte real positiva, el punto es inestable (Perko, sección 2.9). En la galería, $(3,0)$ y $(0,2)$ son asintóticamente estables.

La estabilidad es solo una parte: el teorema siguiente dice que se conserva **todo el retrato**.

**Teorema 4.8** (Hartman-Grobman). Sea $\mathbf f$ de clase $C^1$ y $\mathbf x^*$ un punto fijo hiperbólico, con $A=D\mathbf f(\mathbf x^*)$. Hay entornos $U$ de $\mathbf x^*$ y $W$ de $0$ y un **homeomorfismo** (*homeomorphism*, una aplicación continua con inversa continua) $h:U\to W$, con $h(\mathbf x^*)=0$, tal que

$$
h(\varphi_t(\mathbf x))=e^{At}h(\mathbf x)
$$

mientras la órbita siga en $U$. Se dice que el flujo es **topológicamente conjugado** (*topologically conjugate*) a su linealización.

La demostración general está en Hartman, Grobman o Perko (sección 2.8). Observa qué promete y qué no: un homeomorfismo lleva órbitas en órbitas respetando el sentido del tiempo, pero **no** tiene por qué ser derivable; si lo fuera, con inversa derivable, sería un **difeomorfismo** (*diffeomorphism*). No conserva ángulos, formas ni velocidades de aproximación. La prueba en dimensión 1 muestra de dónde sale $h$.

**Proposición 4.9** (Hartman-Grobman en la recta). Si $f$ es $C^1$, $f(0)=0$ y $a=f'(0)\ne0$, entonces cerca de $0$ el flujo de $x'=f(x)$ es conjugado al de $x'=ax$.

**Demostración · [Proposición 4.9](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-hg1).** Basta el caso $a<0$ (si $a>0$, se invierte el tiempo). Hay $\delta>0$ tal que $f<0$ en $(0,\delta]$, $f>0$ en $[-\delta,0)$ y $|f(x)|\le2|a|\,|x|$ en $[-\delta,\delta]$. Para $x\in(0,\delta]$ sea $T(x)=\int_\delta^xds/f(s)\ge0$, el tiempo que tarda la solución que sale de $\delta$ en llegar a $x$. Como $|f(s)|\le2|a|s$, $T(x)\ge\frac1{2|a|}\ln(\delta/x)\to\infty$ si $x\to0^+$. Define

$$
h(x)=\delta\,e^{aT(x)}\quad(x>0),\qquad h(0)=0,
$$

y de modo simétrico $h(x)=-\delta e^{aT_-(x)}$ para $x<0$, con $T_-(x)=\int_{-\delta}^xds/f(s)$. Como $a<0$ y $T\to\infty$, $h$ es continua en $0$. Fuera de $0$ es derivable con $h'(x)=a\,h(x)/f(x)>0$, porque $ah$ y $f$ tienen el mismo signo. Así $h$ es estrictamente creciente, con $h(\pm\delta)=\pm\delta$: es un homeomorfismo de $[-\delta,\delta]$.

Conjugación: para $t\ge0$ y $x>0$, la solución desde $x$ sigue en $(0,\delta]$ y el tiempo desde $\delta$ hasta $\varphi_t(x)$ es $T(x)+t$. Luego $h(\varphi_t(x))=\delta e^{a(T(x)+t)}=e^{at}h(x)$. Con $x<0$ es igual, y para $t<0$ vale mientras la órbita siga en el intervalo. $\blacksquare$

∎

**Ejemplo 4.10** (un nodo y un foco son conjugados). Sean el nodo $\mathbf x'=-\mathbf x$ y el foco $\mathbf x'=B\mathbf x$, con $B=\begin{pmatrix}-1&-1\\1&-1\end{pmatrix}$. En polares $(\rho,\theta)$, los flujos son $(\rho e^{-t},\theta)$ y $(\rho e^{-t},\theta+t)$. La aplicación $h(\rho,\theta)=(\rho,\theta-\ln\rho)$, con $h(0)=0$, es continua e invertible, y

$$
h(\rho e^{-t},\theta)=(\rho e^{-t},\theta-\ln\rho+t),
$$

que es el flujo del foco aplicado a $h(\rho,\theta)$. Topológicamente, nodo y foco estables son lo mismo; en el dibujo, muy distintos. $h$ no es derivable en $0$: enrolla infinitas vueltas.

*Diagrama: **Un homeomorfismo, no un difeomorfismo.** Los rayos del nodo se convierten en las espirales del foco con $h(\rho,\theta)=(\rho,\theta-\ln\rho)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-4))

En el plano, por tanto, hay tres clases hiperbólicas: atractores, repulsores y sillas, según cuántos valores propios tienen parte real negativa (dos, ninguno o uno). Es la clasificación topológica de los sistemas lineales hiperbólicos, que se cita sin demostrar (Perko, sección 2.8); junto con Hartman-Grobman, cada punto hiperbólico queda en una de las tres.

> **Laboratorio interactivo: Zoom al punto fijo: compara el sistema no lineal con su linealización a distintas escalas**
>
> La ventana tiene radio $r$ alrededor del punto fijo y se amplía para llenar el dibujo. Elige un punto, sube el zoom y compara las órbitas continuas (no lineales) con las de guiones (lineales). La lectura da el máximo del error relativo $|\mathbf f(\mathbf x^*+\mathbf u)-A\mathbf u|/|\mathbf u|$ en $|\mathbf u|=r$; en la silla $(1,1)$ vale $1{,}813958$ con $r=1$ y $0{,}181396$ con $r=0{,}1$. Prueba también el centro dudoso, que no es hiperbólico.
>
> Sube el deslizador para acercarte. La ventana se amplía, así que la linealización se ve siempre igual: lo que cambia es el sistema no lineal.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-2

*Diagrama: **Acercarse endereza.** La silla $(1,1)$ de conejos y ovejas a dos escalas, con su linealización en guiones.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-5))

## Cuando la linealización falla: centros y casos no hiperbólicos

Si $\mathbf x^*$ no es hiperbólico, el resto $\mathbf r$, por pequeño que sea, puede decidirlo todo. El caso clásico es el centro lineal.

**Observación 4.11** (La galería). **El centro dudoso** (entra aquí; vuelve en el [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html)): $x'=-y+ax(x^2+y^2)$, $y'=x+ay(x^2+y^2)$, con $a$ constante.

**Proposición 4.12** (el centro dudoso). Para todo $a$, la linealización en el origen es el centro $\begin{pmatrix}0&-1\\1&0\end{pmatrix}$. El sistema no lineal es un foco estable si $a<0$, un centro si $a=0$ y un foco inestable si $a>0$.

**Demostración · [Proposición 4.12](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-centro).** Los términos con $a$ son cúbicos y no tocan las derivadas en $0$. En polares, con $\rho\rho'=xx'+yy'$ y $\rho^2\theta'=xy'-yx'$,

$$
\rho\rho'=a\rho^4\ \Rightarrow\ \rho'=a\rho^3,\qquad\theta'=1 .
$$

Se separan variables: $\rho(t)=\rho_0/\sqrt{1-2a\rho_0^2t}$. Si $a<0$, $\rho\to0$ con $\theta$ creciendo sin parar (espiral hacia dentro). Si $a=0$, $\rho=\rho_0$. Si $a>0$, $\rho$ crece y escapa a infinito en $t^*=1/(2a\rho_0^2)$. $\blacksquare$

∎

*Diagrama: **Misma linealización, tres destinos.** Retratos con $a<0$, $a=0$ y $a>0$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-6))

> **Laboratorio interactivo: El centro dudoso: el término que la linealización no ve**
>
> Mueve $a$ y la distancia inicial $\rho_0$. El círculo en guiones es lo que predice la linealización. Con $a=-0{,}1$ y $\rho_0=1$, $\rho(10)=0{,}577350$. Pulsa «Animar» y compara lo lento de esta espiral con la contracción exponencial de un foco lineal.
>
> Con cualquier valor de a la linealización en el origen es la misma rotación.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-3

Dos detalles. Primero, con $a<0$ el origen es asintóticamente estable aunque el [Teorema 4.7](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-estab) no se aplique: la convergencia es como $1/\sqrt t$. Segundo, en casos como este la linealización no se **equivoca**: solo no sabe. Otros casos no hiperbólicos, con $\Delta=0$: $x'=x^2$, $y'=-y$ es un punto semiestable (una silla-nodo, como en el [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html)), y $x'=\mp x^3$, $y'=-y$ es estable o silla según el signo, con la misma linealización.

Para que un centro sea seguro hacen falta razones propias del sistema, como una cantidad que se conserva o una simetría de inversión del tiempo: son el tema del [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html).

## Las variedades estable e inestable y el teorema de la variedad

**Definición 4.13** (variedades estable e inestable). Para un punto fijo $\mathbf x^*$,

$$
W^s(\mathbf x^*)=\{\mathbf x:\varphi_t(\mathbf x)\to\mathbf x^*\ \text{si}\ t\to\infty\},\qquad W^u(\mathbf x^*)=\{\mathbf x:\varphi_t(\mathbf x)\to\mathbf x^*\ \text{si}\ t\to-\infty\},
$$

la **variedad estable** (*stable manifold*) y la **inestable** (*unstable manifold*). Son conjuntos invariantes.

En un sistema lineal con silla son dos rectas: los espacios propios $E^s$ (estable) y $E^u$ (inestable). En el no lineal se curvan.

**Teorema 4.14** (de la variedad estable). Sea $\mathbf f$ de clase $C^k$ ($k\ge1$) y $\mathbf x^*$ una silla del plano. En un entorno $U$ de $\mathbf x^*$, los puntos cuya órbita futura se queda en $U$ y tiende a $\mathbf x^*$ forman una curva $C^k$ que pasa por $\mathbf x^*$ y es **tangente** a $E^s$; lo mismo para el pasado, tangente a $E^u$. $W^s$ y $W^u$ completas se obtienen dejando fluir esas curvas locales.

Se enuncia sin demostración (Perko, sección 2.7; vale en cualquier dimensión). Un ejemplo donde se calcula a mano:

**Ejemplo 4.15** (una variedad exacta). Sea $x'=-x$, $y'=y+x^2$. El origen es una silla con $E^s$ el eje $x$ y $E^u$ el eje $y$. Se resuelve: $x=x_0e^{-t}$, y $y'-y=x_0^2e^{-2t}$ da

$$
y(t)=\Big(y_0+\frac{x_0^2}{3}\Big)e^{t}-\frac{x_0^2}{3}e^{-2t}.
$$

Hacia el futuro, $y\to0$ exactamente si $y_0=-x_0^2/3$: $W^s$ es la parábola $y=-x^2/3$, tangente al eje $x$. Hacia el pasado, $x\to0$ solo si $x_0=0$: $W^u$ es el eje $y$. Además $(y+x^2/3)'=y+x^2/3$: el signo de $y+x^2/3$ no cambia a lo largo de una órbita.

*Diagrama: **Una variedad que se ve.** $W^s$ es $y=-x^2/3$ (guiones), tangente a $E^s$ en el origen; $W^u$, el eje $y$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-7))

Como las órbitas no se cruzan ([cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), por la unicidad), ninguna atraviesa $W^s$ ni $W^u$: las variedades son barreras. Para calcularlas cuando no hay fórmula se usa que son órbitas. Se sale a una distancia $\varepsilon$ de la silla sobre un vector propio: para $W^u$ se integra **hacia adelante** y para $W^s$ **hacia atrás**, donde la dirección estable pasa a ser la que se aleja. Integrar $W^s$ hacia adelante sería inútil: cualquier error crece como $e^{\lambda_ut}$ y la órbita se escapa de la curva.

*Diagrama: **Calcular las variedades de una silla.** Vectores propios, semillas a distancia $\varepsilon$ e integrar hacia adelante (inestable) o hacia atrás (estable).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-8))

## Separatrices y cuencas de atracción

**Definición 4.16** (cuenca de atracción y separatriz). Si $\mathbf x^*$ es asintóticamente estable, su **cuenca de atracción** (*basin of attraction*) es $B(\mathbf x^*)=\{\mathbf x:\varphi_t(\mathbf x)\to\mathbf x^*\}$. Una **separatriz** (*separatrix*) es una órbita, o la curva que forman varias, que separa zonas de comportamiento distinto.

**Proposición 4.17** (las cuencas son abiertas e invariantes). $B(\mathbf x^*)$ es un conjunto abierto e invariante.

**Demostración · [Proposición 4.17](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-abierta).** Invariante: $\varphi_t(\varphi_s\mathbf x)=\varphi_{t+s}\mathbf x$, así que el límite en $t\to\infty$ no cambia. Abierta: por la estabilidad asintótica hay un disco $D$ alrededor de $\mathbf x^*$ contenido en $B(\mathbf x^*)$. Si $\mathbf x\in B(\mathbf x^*)$, hay $T$ con $\varphi_T(\mathbf x)$ en el interior de $D$. Como $\varphi_T$ es continua respecto de la condición inicial, $\varphi_T(\mathbf y)\in D$ para todo $\mathbf y$ cerca de $\mathbf x$, y entonces $\mathbf y\in B(\mathbf x^*)$. $\blacksquare$

∎

Esto tiene una consecuencia fuerte. Si dos cuencas son no vacías, no pueden cubrir toda una región conexa: dos abiertos disjuntos no vacíos no forman un conjunto [conexo](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html) (*connected*, de una sola pieza). Entre ellas queda una frontera de puntos que no van a ninguna de las dos, y en el plano esa frontera suele ser la variedad estable de una silla.

> **Laboratorio interactivo: Variedades: dibuja la variedad estable e inestable de una silla y mira cómo separan las cuencas**
>
> Arrastra el punto negro y sigue su órbita. En conejos y ovejas, las zonas de colores son las dos cuencas y la curva de guiones es $W^s$ de la silla. El sistema exacto permite comprobar que la curva calculada es $y=-x^2/3$. El tercero es un **interruptor de dos genes** (*toggle switch*, dos genes que se reprimen entre sí): $x'=\frac{3}{1+y^2}-x$, $y'=\frac{\alpha_2}{1+x^2}-y$; mueve $\alpha_2$ y mira qué pasa con la silla y con las cuencas.
>
> Arrastra el punto negro. La órbita puede acercarse a la variedad estable, pero no la cruza.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-4

**Observación 4.18** (La galería). **El interruptor de dos genes** (entra aquí): $x'=\dfrac{3}{1+y^2}-x$, $y'=\dfrac{\alpha_2}{1+x^2}-y$, con $\alpha_2=3$: silla en $(1{,}213412;\,1{,}213412)$, con la diagonal como $W^s$.

En el interruptor, con $\alpha_2=3$, la simetría $x\leftrightarrow y$ hace invariante la diagonal, que es la $W^s$ de la silla $(1{,}213412;\,1{,}213412)$: el estado final dice qué gen quedó encendido. Es una memoria de un bit.

## Conejos contra ovejas: competencia y exclusión

Ahora se juntan las piezas. En $x'=x(3-x-2y)$, cada conejo baja la tasa de crecimiento de los conejos en $1$ y cada oveja en $2$; en $y'=y(2-x-y)$, los conejos frenan a las ovejas en $1$ y las ovejas entre sí en $1$. Los ejes son invariantes (si $x=0$, $x'=0$), así que las poblaciones nunca se vuelven negativas; y como $x'\le x(3-x)$ e $y'\le y(2-y)$, tampoco crecen sin límite.

Las isóclinas son $x=0$, $x+2y=3$ (donde $x'=0$), $y=0$ y $x+y=2$ (donde $y'=0$). La silla $(1,1)$ tiene $W^s$ que sale del origen y sigue hacia el infinito; calculada, pasa por $y=0{,}614814$ en $x=0{,}5$ y por $y=1{,}639331$ en $x=2$. Debajo ganan los conejos y arriba las ovejas:

| Comienzo $(x_0,y_0)$ | Destino |
|---|---|
| $(0{,}5;\,0{,}5)$, $(1{,}5;\,1)$, $(0{,}5;\,0{,}3)$ | $(3,0)$: ganan los conejos |
| $(1;\,1{,}5)$, $(0{,}3;\,0{,}5)$ | $(0,2)$: ganan las ovejas |

*Diagrama: **El retrato completo.** Isóclinas, cuatro puntos fijos, la variedad estable (guiones) que separa las dos cuencas y la inestable que las conecta.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-9))

La **exclusión competitiva** (*competitive exclusion*) es eso: cuando dos especies usan el mismo recurso y la competencia entre ellas es fuerte, una desaparece. Pero no es inevitable. El laboratorio generaliza las tasas cruzadas: $x'=x(3-x-ay)$, $y'=y(2-bx-y)$.

> **Laboratorio interactivo: Competencia: cambia las tasas de competencia y mira qué especie sobrevive según la condición inicial**
>
> Arranca en la galería, $a=2$, $b=1$, desde $(0{,}5;\,0{,}5)$. Mueve $a$ y $b$ y arrastra el comienzo. Busca los valores en que las dos especies conviven y los valores en que el destino ya no depende del comienzo.
>
> Arrastra el punto negro o usa los deslizadores. Punteadas, las isóclinas: donde una de las dos poblaciones no cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-5

El equilibrio interior, cuando existe, es $x=\frac{3-2a}{1-ab}$, $y=\frac{2-3b}{1-ab}$. En $(3,0)$ los valores propios son $-3$ y $2-3b$; en $(0,2)$, $3-2a$ y $-2$. El signo de $2-3b$ y el de $3-2a$ dan los cuatro resultados:

*Diagrama: **Cuatro resultados de la competencia.** Coexistencia, **biestabilidad** (*bistability*: dos estados estables, según el comienzo) y las dos exclusiones.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-10))

Coexisten si la competencia cruzada es débil ($a<\tfrac32$ y $b<\tfrac23$). En las fronteras $a=\tfrac32$ o $b=\tfrac23$ un equilibrio deja de ser hiperbólico y los puntos chocan: es la bifurcación transcrítica del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html). Que ninguna órbita oscile para siempre (no hay ciclos) se justifica en el [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html).

> **En la práctica.** **Dónde se usa.** Los programas de continuación como MatCont y XPPAUT calculan jacobianos y variedades de modelos biológicos y de circuitos. En control, `python-control` ofrece [`linearize`](https://python-control.readthedocs.io/en/latest/generated/control.linearize.html) para obtener el modelo lineal de un robot o un dron alrededor de un punto de operación, y diseñar el controlador sobre él: el [Teorema 4.7](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-estab) garantiza que, si los **polos del lazo cerrado** (*closed-loop poles*, los valores propios del sistema ya con el controlador) tienen parte real negativa, el sistema real es estable cerca del punto. En biología sintética, el interruptor de Gardner, Cantor y Collins (2000) es un circuito de dos genes que se reprimen, con dos cuencas y una silla entre ellas.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Clasifica el origen para $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$, $B=\begin{pmatrix}1&-2\\1&-1\end{pmatrix}$ y $C=\begin{pmatrix}2&1\\3&0\end{pmatrix}$.

**Pista.** Calcula $\tau$, $\Delta$ y $\tau^2-4\Delta$.

**Solución.** $A$: $\tau=-3$, $\Delta=2$, disc. $1$: nodo estable ($-1$, $-2$). $B$: $\tau=0$, $\Delta=1$: centro. $C$: $\tau=2$, $\Delta=-3$: silla ($3$, $-1$).

**Ejercicio 4.2** ★☆☆. Calcula el jacobiano de conejos y ovejas en $(0,2)$ y sus vectores propios. ¿Por qué dirección llegan casi todas las órbitas cercanas?

**Pista.** El valor propio de menor módulo domina al final.

**Solución.** $D\mathbf f(0,2)=\begin{pmatrix}-1&0\\-2&-2\end{pmatrix}$. Para $\lambda=-1$: $-2v_1-v_2=0$, $\mathbf v=(1,-2)$. Para $\lambda=-2$: $\mathbf v=(0,1)$. La componente $e^{-2t}$ muere antes, así que casi todas las órbitas llegan tangentes a $(1,-2)$.

**Ejercicio 4.3** ★★☆. En el centro dudoso con $a=-0{,}1$ y $\rho_0=1$, ¿cuánto tarda $\rho$ en bajar a $0{,}1$? Compara con un foco lineal $\rho'=-0{,}1\rho$.

**Pista.** Usa la fórmula de $\rho(t)$.

**Solución.** $\rho^2=1/(1+0{,}2t)=0{,}01$ da $t=495$. En el foco lineal, $e^{-0{,}1t}=0{,}1$ da $t=10\ln10\approx23{,}03$. La estabilidad no hiperbólica es mucho más lenta.

**Ejercicio 4.4** ★★☆. Halla $W^s$ y $W^u$ del origen de $x'=x$, $y'=-y+x^2$.

**Pista.** Prueba con una parábola $y=cx^2$ invariante.

**Solución.** Sobre $y=cx^2$, $y'=2cxx'=2cx^2$, y también $-y+x^2=(1-c)x^2$. Así $2c=1-c$, $c=\tfrac13$. Sobre esa parábola $x'=x$: el punto tiende a $0$ cuando $t\to-\infty$, así que $W^u$ es $y=x^2/3$. El eje $y$ es invariante con $y'=-y$: es $W^s$.

**Ejercicio 4.5** ★★☆. Para $x'=-x$, $y'=y+x^2$, demuestra que $h(x,y)=(x,\,y+x^2/3)$ conjuga el flujo con el de su linealización.

**Pista.** Aplica $h$ a la solución explícita.

**Solución.** De la solución, $y(t)+x(t)^2/3=(y_0+x_0^2/3)e^t$ y $x(t)=x_0e^{-t}$. Luego $h(\varphi_t(x_0,y_0))=(x_0e^{-t},(y_0+x_0^2/3)e^t)=e^{At}h(x_0,y_0)$. $h$ es un difeomorfismo global (su inversa es $(x,y-x^2/3)$): aquí se puede pedir más que Hartman-Grobman.

**Ejercicio 4.6** ★★☆. En la competencia con $a=1$, $b=\tfrac12$, halla el equilibrio interior y clasifícalo.

**Pista.** El jacobiano en el interior es $\begin{pmatrix}-x&-ax\\-by&-y\end{pmatrix}$.

**Solución.** $x=\frac{1}{0{,}5}=2$, $y=\frac{0{,}5}{0{,}5}=1$. $D\mathbf f=\begin{pmatrix}-2&-2\\-0{,}5&-1\end{pmatrix}$: $\tau=-3$, $\Delta=1$, disc. $5$: nodo estable, $\lambda=(-3\pm\sqrt5)/2$, es decir $-0{,}381966$ y $-2{,}618034$. Las especies coexisten.

**Ejercicio 4.7** ★★★. Demuestra que en conejos y ovejas hay condiciones iniciales con $x,y>0$ que no van ni a $(3,0)$ ni a $(0,2)$.

**Pista.** El cuadrante abierto es conexo.

**Solución.** Sea $Q=\{x>0,y>0\}$, invariante. Las cuencas $B(3,0)$ y $B(0,2)$ son abiertas ([Proposición 4.17](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-abierta)) y disjuntas (el límite es único), y ambas cortan a $Q$: contienen $(0{,}5;\,0{,}5)$ y $(1;\,1{,}5)$. Si cubrieran $Q$, $Q$ sería unión de dos abiertos disjuntos no vacíos, lo que contradice la conexidad. Por ejemplo, $(1,1)$ no está en ninguna.

**Ejercicio 4.8** ★★★. Demuestra que los flujos de $x'=-x$ y $x'=-2x$ son conjugados, pero no por un difeomorfismo.

**Pista.** Prueba con $h(x)=x|x|$; para lo segundo, deriva la conjugación en $x=0$.

**Solución.** $h(x)=x|x|$ es un homeomorfismo de $\mathbb R$ y $h(xe^{-t})=e^{-2t}x|x|$, que es el flujo de $x'=-2x$ desde $h(x)$. Si $g$ fuera un difeomorfismo con $g(xe^{-t})=e^{-2t}g(x)$, al derivar en $x=0$ (con $g(0)=0$, porque el punto fijo va al punto fijo) quedaría $e^{-t}g'(0)=e^{-2t}g'(0)$ para todo $t$, así que $g'(0)=0$, imposible para un difeomorfismo.

## Con la IA

### Prompt para la IA: Ponme a clasificar puntos fijos

```
Dame un sistema plano no lineal sencillo (dos ecuaciones polinómicas). Yo hallaré los puntos fijos, el jacobiano y el tipo de cada uno, y diré si Hartman-Grobman se aplica. Corrige cada paso y, si alguno es no hiperbólico, pídeme argumentar por qué la linealización no decide.
```

### Prompt para la IA: Dibujemos las variedades

```
Proponme un sistema con una silla. Describiré con palabras hacia dónde van W^s y W^u, cuál es la tangente en la silla y qué órbitas separan. Señala si mi descripción cruza alguna trayectoria o contradice la dirección del tiempo.
```

## La idea clave

Cerca de un punto fijo hiperbólico el sistema se ve como su linealización: la estabilidad se lee en el signo de las partes reales y el retrato, en el jacobiano. En las sillas, las variedades estable e inestable organizan el dibujo y separan las cuencas. En los puntos no hiperbólicos la linealización no decide. **Cerca de un punto fijo hiperbólico, el sistema no lineal se ve como su linealización.**

## Pruébate

### Pruébate

- **¿Qué signo de $\Delta$ da una silla?**
  Respuesta: Negativo: valores propios reales de signos opuestos.
- **¿Qué es un punto fijo hiperbólico?**
  Respuesta: Ningún valor propio del jacobiano tiene parte real cero.
- **¿Qué asegura Hartman-Grobman y qué no?**
  Respuesta: Una conjugación por un homeomorfismo cerca del punto; no conserva ángulos ni formas, y no vale sin hiperbolicidad.
- **¿Cómo se calcula $W^s$ de una silla?**
  Respuesta: Saliendo a distancia $\varepsilon$ sobre el vector estable e integrando hacia atrás.
- **En el centro dudoso, ¿qué dice la linealización con $a<0$?**
  Respuesta: Nada sobre la estabilidad: es un centro lineal, pero el sistema es un foco estable.
- **¿Puede una órbita cruzar $W^s$?**
  Respuesta: No: $W^s$ está formada por órbitas y las órbitas no se cruzan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la variedad central y cómo permite decidir la estabilidad cuando hay valores propios con parte real cero?
   Pista: busca «center manifold theorem».
2. ¿Cuándo se puede pedir que la conjugación sea derivable, y qué son las resonancias entre valores propios?
   Pista: busca «Sternberg linearization theorem resonance».
3. ¿Cómo se calculan variedades inestables de dimensión dos, por ejemplo en el sistema de Lorenz?
   Pista: busca «computing two-dimensional invariant manifolds Krauskopf Osinga».
4. ¿Qué experimentos con protozoos llevaron a Gause al principio de exclusión competitiva?
   Pista: busca «Gause Paramecium experiments».

## Para saber más

### Para saber más

- [Hartman–Grobman theorem](https://en.wikipedia.org/wiki/Hartman%E2%80%93Grobman_theorem) · el enunciado y sus hipótesis, en inglés
- [Stable manifold theorem](https://en.wikipedia.org/wiki/Stable_manifold_theorem) · variedades estable e inestable, en inglés
- [Competitive Lotka–Volterra equations](https://en.wikipedia.org/wiki/Competitive_Lotka%E2%80%93Volterra_equations) · el modelo de competencia con más especies, en inglés
- [Competitive exclusion principle](https://en.wikipedia.org/wiki/Competitive_exclusion_principle) · la exclusión en ecología, en inglés
- [Synthetic biological circuit](https://en.wikipedia.org/wiki/Synthetic_biological_circuit) · los circuitos genéticos, entre ellos los interruptores de dos estados, en inglés
- [Jacobiano en SymPy](https://docs.sympy.org/latest/modules/matrices/matrices.html) · matrices, jacobian y valores propios, en inglés
- [solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · los integradores de SciPy, en inglés

---

# Sistemas conservativos y reversibles: energía, centros y el péndulo

*Un péndulo sin rozamiento repite su vaivén para siempre, y con un empujón más fuerte da vueltas sin parar. No hace falta resolver la ecuación para saberlo: hay una cantidad, la energía, que no cambia, y las órbitas están obligadas a seguir sus curvas de nivel. Este capítulo convierte esa idea en teoremas: cuándo un mínimo de la energía garantiza un centro, por qué un sistema conservativo no tiene atractores, por qué un flujo hamiltoniano no cambia las áreas, cómo la simetría por inversión del tiempo produce centros y cómo son las órbitas que van de una silla a otra. El ejemplo que manda es el péndulo, con su período como integral elíptica y su separatriz escrita con una fórmula.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Empuja suave un péndulo sin rozamiento y va y viene. Empújalo más y sube casi hasta arriba, se detiene un momento y baja. Más aún, y gira sin parar. Entre el vaivén y la vuelta completa hay un empujón exacto con el que el péndulo se acerca a la posición vertical y **nunca llega**. Con $\theta$ el ángulo y $\omega=\theta'$ la velocidad (con las unidades elegidas para que la constante sea $1$), el sistema es

$$
\theta'=\omega,\qquad \omega'=-\operatorname{sen}\theta .\tag{5.1}
$$

No hay fórmula elemental para sus soluciones, pero sí una **cantidad** que no cambia: la energía $E=\tfrac12\omega^2-\cos\theta$. Con ella se dibuja todo el comportamiento sin integrar nada. Los retratos de fase siguen la convención del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): círculo lleno, punto estable; hueco, repulsor (*repeller*); hueco con cruz, silla (*saddle*); hueco con punto, centro.

**Observación 5.1** (La galería). **El péndulo** (entró en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html); vuelve en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) con LaSalle y en el [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html) forzado): $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-b\,\omega$, con $E=\tfrac12\omega^2-\cos\theta$ y separatriz $E=1$. Sin rozamiento $b=0$; con rozamiento el curso usa $b=0{,}2$.

## Cantidades conservadas y curvas de nivel

> **Imagínalo así.** En un mapa de montaña las curvas de nivel unen los puntos de igual altura. Un excursionista que nunca sube ni baja solo puede caminar sobre una de ellas. Si un sistema tiene una cantidad que no cambia con el tiempo, el estado es ese excursionista: se mueve, pero siempre a la misma «altura».

**Definición 5.2** (cantidad conservada). Sea $\mathbf x'=\mathbf f(\mathbf x)$ en un abierto $U\subseteq\mathbb R^n$, con $\mathbf f$ de clase $C^1$. Una **cantidad conservada** o **integral primera** (*conserved quantity*, *first integral*) es una función $E:U\to\mathbb R$ de clase $C^1$, constante a lo largo de cada solución y que **no es constante en ningún abierto** de $U$. Un sistema que admite una se llama **conservativo** (*conservative system*).

La última condición es imprescindible: sin ella, $E\equiv0$ haría conservativo a cualquier sistema. Para comprobar que $E$ se conserva no hace falta conocer las soluciones.

**Proposición 5.3** (el criterio de la derivada). $E$ es constante a lo largo de las soluciones si y solo si $\nabla E(\mathbf x)\cdot\mathbf f(\mathbf x)=0$ en todo $U$. En ese caso cada órbita está contenida en un **conjunto de nivel** (*level set*) $\{E=c\}$.

**Demostración · [Proposición 5.3](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-derivada).** Por la regla de la cadena ([cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html)), si $\mathbf x(t)$ es solución, $\frac d{dt}E(\mathbf x(t))=\nabla E(\mathbf x(t))\cdot\mathbf f(\mathbf x(t))$. Si el producto es cero en todo $U$, la derivada es cero y $E(\mathbf x(t))$ es constante. Recíprocamente, si $E(\mathbf x(t))$ es constante, la derivada en $t=0$ de la solución que sale de $\mathbf x$ da $\nabla E(\mathbf x)\cdot\mathbf f(\mathbf x)=0$. $\blacksquare$

∎

En el péndulo, $\nabla E\cdot\mathbf f=\operatorname{sen}\theta\cdot\omega+\omega\cdot(-\operatorname{sen}\theta)=0$. El mismo cálculo vale para toda ecuación $x''=-V'(x)$: escrita como $x'=y$, $y'=-V'(x)$, conserva $E=\tfrac12y^2+V(x)$, energía cinética más **potencial** (*potential*). Las órbitas salen dibujando el potencial: $y=\pm\sqrt{2(c-V(x))}$, que existe solo donde $V(x)\le c$. Un mínimo de $V$ se ve como un centro y un máximo, como una silla.

*Diagrama: **Del potencial al retrato.** Arriba, $V(x)=\tfrac{x^2}2-\tfrac{x^3}3$ con tres niveles de energía. Abajo, con el mismo eje horizontal, las órbitas: cerradas alrededor del mínimo $x=0$, un lazo que sale de la silla en $x=1$ sobre el nivel $E=\tfrac16=V(1)$, y órbitas que escapan.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-1))

No toda cantidad conservada es una energía mecánica. Para el sistema de **Lotka-Volterra** de presas y depredadores $x'=x(1-y)$, $y'=y(x-1)$ (cuadrante $x,y>0$; lo estudia a fondo el [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)) la cantidad

$$
H(x,y)=x-\ln x+y-\ln y\tag{5.2}
$$

se conserva: $\nabla H\cdot\mathbf f=(1-\tfrac1x)\,x(1-y)+(1-\tfrac1y)\,y(x-1)=(x-1)(1-y)+(y-1)(x-1)=0$. Tiene un mínimo en $(1,1)$, así que sus curvas de nivel son óvalos: las poblaciones oscilan sin apagarse. Desde $(2,1)$, el período es $6{,}608483$.

> **Laboratorio interactivo: Curvas de nivel: dibuja la energía y mira cómo las órbitas siguen sus curvas**
>
> Elige la cantidad conservada y toca el plano (o usa los deslizadores) para poner la condición inicial. En gris aparecen las curvas de nivel; en azul, la órbita integrada con Runge-Kutta. La lectura compara la energía en la condición inicial con la del estado que avanza y muestra la mayor diferencia en toda la órbita. Arranca en el péndulo desde $(1,0)$, con $E=-\cos1=-0{,}540302$.
>
> Toca o arrastra en el plano (o usa los deslizadores). En gris, las curvas de nivel; en azul, la órbita que sale del punto, integrada con Runge-Kutta: cae sobre su curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-1

*Diagrama: **Presas y depredadores.** Las curvas de nivel de $H$ son óvalos alrededor del centro $(1,1)$; el origen es una silla. Cada órbita vuelve exactamente a su punto de partida.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-2))

Un sistema conservativo tiene una limitación estricta, que la analogía del mapa anticipa: no tiene **atractores** (*attractors*), es decir, puntos u órbitas hacia los que se encaminen todas las órbitas vecinas: no puede «olvidar» de dónde salió.

**Teorema 5.4** (no hay atractores). Sea $E$ una cantidad conservada de $\mathbf x'=\mathbf f(\mathbf x)$ y sea $\Gamma$ un punto fijo o una órbita periódica. No existe un abierto de condiciones iniciales cuyas órbitas tiendan todas a $\Gamma$ cuando $t\to\infty$. En particular, un sistema conservativo no tiene puntos fijos asintóticamente estables.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-sin-atractores).** Supón que $W$ es un abierto y que $\operatorname{dist}(\varphi_t(\mathbf x),\Gamma)\to0$ para todo $\mathbf x\in W$. $E$ es constante en $\Gamma$ (es un punto o una sola órbita), con valor $c$, y $\Gamma$ es compacto, así que $E$ es uniformemente continua en un entorno compacto de $\Gamma$. Por lo tanto $E(\varphi_t\mathbf x)\to c$. Como $E(\varphi_t\mathbf x)=E(\mathbf x)$ para todo $t$, resulta $E(\mathbf x)=c$ en todo $W$: $E$ sería constante en un abierto, contra la definición. Si $\mathbf x^*$ fuera asintóticamente estable, un entorno suyo sería ese abierto. $\blacksquare$

∎

Con la misma cuenta hacia $t\to-\infty$ se ve que tampoco hay repulsores de ese tipo. Las definiciones oficiales de atractor y cuenca son del [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html).

## Centros no lineales: cuando la conservación los garantiza

La linealización del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html) da, en el origen del péndulo, valores propios $\pm i$: un **centro lineal**. El punto no es hiperbólico y Hartman-Grobman no dice nada; los términos no lineales podrían convertirlo en un foco que se cierra o se abre muy despacio. La energía descarta esa posibilidad.

**Definición 5.5** (centro). Un punto fijo $\mathbf x^*$ del plano es un **centro** (*center*) si tiene un entorno en el que todas las órbitas distintas de $\mathbf x^*$ son periódicas.

**Teorema 5.6** (un extremo de la cantidad conservada da un centro). Sea $\mathbf x'=\mathbf f(\mathbf x)$ en el plano, con $\mathbf f$ de clase $C^1$, y $E$ una cantidad conservada de clase $C^1$. Sea $\mathbf x^*$ un punto fijo aislado y un punto crítico aislado de $E$ donde $E$ tiene un mínimo (o un máximo) estricto. Entonces $\mathbf x^*$ es un centro y es estable.

La idea: cerca del mínimo, las curvas de nivel son curvas cerradas sin puntos fijos, y una órbita que no puede salir de su curva ni detenerse tiene que recorrerla entera y volver.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia).** Se toma el caso del mínimo (para el máximo, usa $-E$). Sea $B$ un disco cerrado de centro $\mathbf x^*$ en el que no hay otros puntos fijos ni otros puntos críticos de $E$ y donde $E(\mathbf x)>E(\mathbf x^*)$ si $\mathbf x\ne\mathbf x^*$. Sea $m$ el mínimo de $E$ en el borde de $B$; $m>E(\mathbf x^*)$. El conjunto $W=\{\mathbf x\in \text{int}\,B: E(\mathbf x)<m\}$ es un entorno de $\mathbf x^*$, e invariante: una órbita que empieza en $W$ no puede alcanzar el borde, donde $E\ge m$. Aplicando lo mismo con discos cada vez más chicos sale la estabilidad.

Toma $\mathbf x_0\in W$, $\mathbf x_0\ne\mathbf x^*$, y $c=E(\mathbf x_0)\in(E(\mathbf x^*),m)$. Sea $K=\{\mathbf x\in B:E(\mathbf x)=c\}$, compacto, que no toca el borde ni contiene a $\mathbf x^*$. En cada $\mathbf y\in K$ es $\nabla E(\mathbf y)\ne0$, así que el teorema de la función implícita dice que $K$ es, cerca de $\mathbf y$, un arco $C^1$. Sea $C$ la componente conexa de $K$ que contiene a $\mathbf x_0$; la órbita de $\mathbf x_0$ no sale de $C$.

Cerca de $\mathbf y\in C$, los puntos $\varphi_\tau\mathbf y$ con $\lvert\tau\rvert$ pequeño están en $K$ (porque $E$ se conserva) y, como $\mathbf f(\mathbf y)\ne0$ es tangente al arco, cubren un entorno de $\mathbf y$ en el arco. Así, **cada órbita contenida en $C$ es abierta en $C$**. Las órbitas reparten $C$ en abiertos disjuntos y $C$ es conexo: $C$ es una sola órbita.

Falta ver que es periódica. Los conjuntos $A_n=\{\varphi_t\mathbf x_0:\lvert t\rvert<n\}$ son abiertos en $C$ (por el argumento anterior), crecen y cubren $C$. Como $C$ es compacto, $C=A_N$ para algún $N$. Entonces $\varphi_{2N}\mathbf x_0\in C=A_N$, es decir $\varphi_{2N}\mathbf x_0=\varphi_s\mathbf x_0$ con $\lvert s\rvert<N$, y la órbita tiene período $2N-s>0$. $\blacksquare$

∎

*Diagrama: **La demostración en un dibujo.** Dentro del disco $B$, la curva $E=c$ con $c<m$ no puede tocar el borde. La órbita es abierta y cerrada dentro de su componente, así que la recorre toda.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-3))

En el péndulo, $E=\tfrac12\omega^2-\cos\theta$ tiene mínimo estricto $-1$ en $(0,0)$, y $\nabla E=(\operatorname{sen}\theta,\omega)$ solo se anula en $(k\pi,0)$: el origen es un **centro no lineal** (*nonlinear center*). Lo mismo vale en $(1,1)$ para presas y depredadores.

**Ejemplo 5.7** (la linealización no ayuda, la energía sí). En $x''+x^3=0$, el origen de $x'=y$, $y'=-x^3$ tiene matriz linealizada $\begin{pmatrix}0&1\\0&0\end{pmatrix}$, con valor propio doble $0$: la linealización no decide nada. Pero $E=\tfrac12y^2+\tfrac14x^4$ se conserva, tiene un mínimo estricto en el origen y es su único punto crítico. Por el [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia), el origen es un centro.

Hay una segunda ruta, la reversibilidad, que viene dos secciones más adelante. El diagrama resume qué hacer ante un centro lineal.

*Diagrama: **Cómo decidir si un centro lineal es un centro.** Primero, ¿hay una cantidad conservada con extremo estricto? Después, ¿es reversible? Si ninguna sirve, se miran los términos no lineales.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-4))

El centro dudoso del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html), $x'=-y+ax(x^2+y^2)$, $y'=x+ay(x^2+y^2)$, es el contraejemplo: con $a\ne0$ es un foco, no conserva nada y no es reversible.

## Sistemas hamiltonianos y el teorema de Liouville

Hay una clase de sistemas que conservan una cantidad por construcción. Son los de la mecánica sin rozamiento.

**Definición 5.8** (sistema hamiltoniano). Dada $H(q,p)$ de clase $C^2$ en un abierto del plano, el **sistema hamiltoniano** (*Hamiltonian system*) con **hamiltoniano** $H$ es

$$
q'=\frac{\partial H}{\partial p},\qquad p'=-\frac{\partial H}{\partial q}.\tag{5.3}
$$

Aquí $q$ es la posición y $p$ el momento; para el péndulo, $q=\theta$, $p=\omega$ y $H=E$. Que $H$ se conserva es una línea: $H'=H_qq'+H_pp'=H_qH_p-H_pH_q=0$. Los puntos fijos de [(5.3)](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#eq:sd05-ham) son los puntos críticos de $H$, y la matriz linealizada tiene traza $H_{pq}-H_{qp}=0$. Sus valores propios son $\pm\sqrt{-\det\operatorname{Hess}H}$, con $\operatorname{Hess}H$ el **hessiano** (*Hessian*), la matriz de segundas derivadas de $H$, lo que deja solo dos casos genéricos.

**Corolario 5.9** (silla o centro). Un punto fijo de un sistema hamiltoniano del plano con $\det\operatorname{Hess}H\ne0$ es una silla (si el determinante es negativo) o un centro (si es positivo).

**Demostración · [Corolario 5.9](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-silla-centro).** Con determinante negativo los valores propios son reales de signos opuestos: silla hiperbólica ([cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)). Con determinante positivo, el Hessiano es definido y, por Taylor ([extremos](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html)), $H$ tiene un extremo estricto y aislado en ese punto, que además es un punto crítico aislado. Aplica el [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia). $\blacksquare$

∎

Los hamiltonianos hacen algo más que conservar la energía: **conservan el área**. Lo mide la **divergencia** (*divergence*) del campo, $\operatorname{div}\mathbf f=\partial_xf_1+\partial_yf_2$, que dice con qué rapidez se expanden o se comprimen las áreas.

**Teorema 5.10** (Liouville). Sea $\varphi_t$ el flujo de $\mathbf x'=\mathbf f(\mathbf x)$ en el plano, con $\mathbf f$ de clase $C^1$, y $D$ una región acotada con área, con $\varphi_t$ definido en $\overline D$. Entonces

$$
\text{área}(\varphi_tD)=\int_D\exp\Big(\int_0^t\operatorname{div}\mathbf f(\varphi_s\mathbf x)\,ds\Big)\,d\mathbf x .\tag{5.4}
$$

En particular, si $\operatorname{div}\mathbf f=0$, el flujo conserva las áreas. Todo sistema hamiltoniano tiene divergencia cero.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-liouville).** Como $\varphi_t$ es inyectiva, el cambio de variables ([integral](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)) da $\text{área}(\varphi_tD)=\int_D\lvert\det J(t,\mathbf x)\rvert\,d\mathbf x$, con $J=D\varphi_t(\mathbf x)$. $J$ cumple la **ecuación variacional** (*variational equation*) $J'=D\mathbf f(\varphi_t\mathbf x)\,J$, con $J(0)=I$. Fija $\mathbf x$ y escribe $A=D\mathbf f(\varphi_t\mathbf x)$. Entonces $J(t+h)=(I+hA+o(h))\,J(t)$, y para una matriz $2\times2$

$$
\det(I+hA+o(h))=(1+ha_{11})(1+ha_{22})-h^2a_{12}a_{21}+o(h)=1+h\,\text{tr}\,A+o(h).
$$

Luego $\frac d{dt}\det J=\text{tr}A\,\det J=\operatorname{div}\mathbf f(\varphi_t\mathbf x)\det J$. Integrando con $\det J(0)=1$ queda $\det J=\exp\int_0^t\operatorname{div}\mathbf f(\varphi_s\mathbf x)\,ds>0$, y con ello [(5.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#eq:sd05-liouville). Para un hamiltoniano, $\operatorname{div}\mathbf f=\partial_q H_p-\partial_p H_q=0$. $\blacksquare$

∎

Hay un recíproco: si $\operatorname{div}\mathbf f=0$ en un dominio **simplemente conexo**, existe $H$ con $\mathbf f=(H_p,-H_q)$, porque la forma $-f_2\,dq+f_1\,dp$ es cerrada y por tanto exacta ([teorema de Green](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html)). En el plano, conservar áreas y ser hamiltoniano son casi lo mismo.

Con rozamiento el péndulo tiene divergencia $-b$ y [(5.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#eq:sd05-liouville) da $\text{área}(\varphi_tD)=e^{-bt}\,\text{área}(D)$: todas las regiones se aplastan al mismo ritmo.

> **Laboratorio interactivo: Liouville: mueve una región de condiciones iniciales en un sistema hamiltoniano y mira que su área no cambia**
>
> Arrastra el disco, avanza el tiempo y lee su área. Elige péndulo o doble pozo, agrega rozamiento $b$ y compara con la predicción $e^{-bt}$. En «Cómo se integra» puedes cambiar el flujo por Euler explícito (*explicit Euler*, avanzar con la pendiente del punto de partida) o Euler simpléctico con paso $0{,}1$: el primero no conserva el área. Arranca en el péndulo con un disco de radio $0{,}3$ centrado en $(1,0)$.
>
> Arrastra el disco o usa los deslizadores; después mueve el tiempo. En gris punteado, el disco inicial; en azul, su imagen en el tiempo t.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-2

*Diagrama: **El mismo disco, con y sin rozamiento.** Sin rozamiento se deforma y conserva el área; con $b=0{,}3$ el área se multiplica por $e^{-0{,}3t}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-5))

Un método numérico que ignore esta geometría se equivoca de forma sistemática. **Euler explícito** hace $q_{n+1}=q_n+hp_n$, $p_{n+1}=p_n-h\operatorname{sen}q_n$; el jacobiano de ese paso tiene determinante $1+h^2\cos q_n$, que no es $1$. **Euler simpléctico** (*symplectic Euler*) actualiza primero $p$ con la posición vieja y después $q$ con la velocidad nueva. Es la composición de dos **cizallas** (*shears*, deslizamientos en una sola dirección), $(q,p)\mapsto(q,p-h\operatorname{sen}q)$ y $(q,p)\mapsto(q+hp,p)$, cada una con determinante $1$: conserva el área **exactamente**. Un método que lo hace se llama **integrador simpléctico** (*symplectic integrator*).

### Práctica (en la terminal): Euler contra simpléctico en el péndulo: la energía que se inventa

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a integrar el péndulo con los dos métodos y con `integrar`, y a medir la energía y el área.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `energia.py` en `dinamica`, junto a `dinamica.py`, y ejecútalo con `python energia.py`.

```
"""Euler explícito contra Euler simpléctico en el péndulo θ' = ω, ω' = -sen θ.

Uso: python energia.py   (en la carpeta del curso, junto a dinamica.py)
"""
import sys
import numpy as np
import matplotlib.pyplot as plt
from dinamica import integrar

sys.stdout.reconfigure(encoding="utf-8")

def pendulo(x):
    return [x[1], -np.sin(x[0])]

def energia(q, p):
    return p ** 2 / 2 - np.cos(q)

def euler(q, p, h):
    return q + h * p, p - h * np.sin(q)

def simplectico(q, p, h):
    p = p - h * np.sin(q)  # primero la velocidad, con la posición vieja
    return q + h * p, p    # después la posición, con la velocidad nueva

def correr(paso, q0, p0, h, T):
    """Estados en t = 0, h, 2h, ..., T. q0 y p0 pueden ser números o vectores (muchas condiciones a la vez)."""
    n = round(T / h)
    q, p = [q0], [p0]
    for _ in range(n):
        a, b = paso(q[-1], p[-1], h)
        q.append(a)
        p.append(b)
    return np.array(q), np.array(p)

def area(q, p):
    """Área del polígono de vértices (q[i], p[i]) (fórmula del agrimensor)."""
    return 0.5 * abs(np.dot(q, np.roll(p, -1)) - np.dot(p, np.roll(q, -1)))

E0 = energia(1.0, 0.0)
print(f"energía inicial en (1, 0): {E0:.6f}")
print("\n    Δt   método        E(100)    máx |E - E0|")
for h in (0.1, 0.05):
    for nombre, paso in (("Euler", euler), ("simpléctico", simplectico)):
        q, p = correr(paso, 1.0, 0.0, h, 100)
        E = energia(q, p)
        print(f"  {h:<5} {nombre:<12} {E[-1]:9.6f}    {np.max(np.abs(E - E0)):.6f}")

t, x = integrar(pendulo, (1.0, 0.0), 100, n=2001)
print(f"  referencia (integrar, con solve_ivp): E(100) = {energia(x[0, -1], x[1, -1]):.6f}")

# Liouville: un disco de condiciones iniciales y su área en t = 10
a = np.linspace(0, 2 * np.pi, 400, endpoint=False)
q0, p0 = 1 + 0.3 * np.cos(a), 0.3 * np.sin(a)
print(f"\nárea del disco inicial: {area(q0, p0):.6f}")
for nombre, paso in (("Euler", euler), ("simpléctico", simplectico)):
    q, p = correr(paso, q0, p0, 0.1, 10)
    print(f"área en t = 10 con {nombre}: {area(q[-1], p[-1]):.6f}")

fig, (izq, der) = plt.subplots(1, 2, figsize=(11, 4.2))
for nombre, paso, color in (("Euler", euler, "tab:red"), ("simpléctico", simplectico, "tab:blue")):
    q, p = correr(paso, 1.0, 0.0, 0.1, 100)
    izq.plot(q, p, color=color, lw=0.7, label=nombre)
    der.plot(0.1 * np.arange(len(q)), energia(q, p), color=color, label=nombre)
izq.set_xlabel("θ")
izq.set_ylabel("ω")
izq.set_title("Órbita numérica, Δt = 0.1")
der.axhline(E0, color="0.4", ls="--", label="E exacta")
der.set_xlabel("t")
der.set_title("Energía a lo largo de la órbita")
izq.legend()
der.legend()
fig.tight_layout()
plt.savefig("energia.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
energía inicial en (1, 0): -0.540302

    Δt   método        E(100)    máx |E - E0|
  0.1   Euler         4.539153    5.212972
  0.1   simpléctico  -0.524604    0.022622
  0.05  Euler         2.096576    2.647879
  0.05  simpléctico  -0.532293    0.011060
  referencia (integrar, con solve_ivp): E(100) = -0.540302

área del disco inicial: 0.282732
área en t = 10 con Euler: 0.536576
área en t = 10 con simpléctico: 0.282730
```

3. Prueba $h=0{,}2$ y $h=0{,}01$ en la lista `(0.1, 0.05)`.

**Qué observar:** Euler explícito **inventa energía**: en $t=100$ la órbita ya no está ni en el pozo ($E>1$ quiere decir que el péndulo gira). El simpléctico no conserva $E$ exactamente, pero su error no crece: oscila, y se reduce a la mitad al reducir el paso a la mitad. El área dice lo mismo: Euler la agranda un $90\,\%$ y el simpléctico la conserva (la diferencia de la sexta cifra es la del polígono).

*Diagrama: **Dos integradores, la misma ecuación.** La órbita de Euler se abre en espiral; la simpléctica se queda en un óvalo. A la derecha, la energía de cada una.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-6))

> **En la práctica.** **Simulaciones que deben correr millones de pasos.** En mecánica celeste se usan integradores simplécticos: la biblioteca REBOUND incluye WHFast (*Wisdom-Holman rápido*), un método de tipo Wisdom-Holman. En dinámica molecular, GROMACS integra por defecto con *leap-frog*, un simpléctico de segundo orden. `DifferentialEquations.jl`, en Julia, ofrece Euler simpléctico y el método de Verlet (*velocity Verlet*, simpléctico de segundo orden) para ecuaciones de segundo orden. En estadística, el muestreo hamiltoniano de Monte Carlo (*Hamiltonian Monte Carlo*, el de Stan) propone puntos integrando un hamiltoniano con *leapfrog*: conservar el volumen y ser reversible es lo que hace correcta su regla de aceptación. Para una sola trayectoria corta, `scipy.integrate.solve_ivp` sirve; para muy largas, mira si la energía deriva. El error de los métodos es tema de [análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## Sistemas reversibles y su simetría

Filma un péndulo sin rozamiento y pasa la película al revés: es una película igual de posible, con las velocidades cambiadas de signo. Esa simetría se llama reversibilidad y produce centros aun sin ninguna cantidad conservada.

**Definición 5.11** (sistema reversible). Sea $R$ una **involución** (*involution*) lineal del plano ($R^2=I$: aplicarla dos veces no cambia nada), por ejemplo la reflexión $R(x,y)=(x,-y)$. El sistema $\mathbf x'=\mathbf f(\mathbf x)$ es **reversible** (*reversible*) respecto de $R$ si $\mathbf f(R\mathbf x)=-R\,\mathbf f(\mathbf x)$.

Para $R(x,y)=(x,-y)$ la condición dice que $f_1$ es impar en $y$ y $f_2$ es par en $y$. El péndulo lo cumple con $(\theta,\omega)\mapsto(\theta,-\omega)$.

**Proposición 5.12** (la película al revés). Si el sistema es reversible y $\mathbf x(t)$ es solución, entonces $\mathbf y(t)=R\,\mathbf x(-t)$ también. En términos del flujo, $\varphi_t(R\mathbf x)=R\,\varphi_{-t}(\mathbf x)$.

**Demostración · [Proposición 5.12](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-simetria).** $\mathbf y'(t)=-R\,\mathbf x'(-t)=-R\,\mathbf f(\mathbf x(-t))=\mathbf f(R\,\mathbf x(-t))=\mathbf f(\mathbf y(t))$. La segunda fórmula sale de comparar las condiciones iniciales y usar la unicidad. $\blacksquare$

∎

Las órbitas salen en pares espejados, con el sentido invertido. Reversible no quiere decir conservativo: el sistema $x'=xy$, $y'=y^2-1+x$ es reversible y, sin embargo, $(0,-1)$ es un **atractor** (matriz linealizada con valores propios $-1$ y $-2$) y su espejo $(0,1)$ es un repulsor. Por el [Teorema 5.4](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-sin-atractores) no conserva nada.

*Diagrama: **Simetría sin conservación.** Reflejar en el eje $x$ e invertir las flechas deja el retrato igual. El atractor de abajo es el espejo del repulsor de arriba; la silla está sobre el eje.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-7))

Un punto sobre el eje de simetría es especial: allí una órbita no puede «elegir» entre espiralar hacia dentro y hacia fuera, porque el espejo haría las dos cosas.

**Teorema 5.13** (centro por reversibilidad). Sea $\mathbf f$ de clase $C^1$, reversible respecto de $R(x,y)=(x,-y)$, y $\mathbf x^*$ un punto fijo sobre el eje $y=0$ cuya matriz linealizada tiene valores propios $\pm i\nu$ con $\nu>0$. Entonces $\mathbf x^*$ es un centro.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-reversible).** Pon $\mathbf x^*$ en el origen. Al derivar la condición $\mathbf f(R\mathbf x)=-R\mathbf f(\mathbf x)$ en $0$ queda $AR=-RA$, así que $A=D\mathbf f(0)=\begin{pmatrix}0&a\\c&0\end{pmatrix}$ con $ac=-\nu^2<0$. Cambiando solo la escala de $y$ (con $Y=ay/\nu$, que no altera la reflexión) el sistema queda $x'=\nu Y+g$, $Y'=-\nu x+k$, donde $g,k=o(\rho)$ y $\rho$ es la distancia al origen. En polares, $(x,Y)=\rho(\cos\theta,\operatorname{sen}\theta)$ ([cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)),

$$
\theta'=-\nu+\frac{x k-Y g}{\rho^2}=-\nu+o(1),\qquad \frac{\rho'}{\rho}=o(1).
$$

Elige $\rho_0$ tal que, si $0<\rho<\rho_0$, sea $\theta'<-\nu/2$ y $\lvert\rho'/\theta'\rvert\le\rho$. Entonces $\theta$ decrece y $\rho$, como función de $\theta$, cumple $\lvert d\rho/d\theta\rvert\le\rho$: al girar un ángulo $\alpha$ crece a lo sumo $e^{\alpha}$ veces. Toma $\mathbf p_0$ en el semieje $x>0$ con $\rho<\rho_0e^{-2\pi}$. Su órbita gira $\pi$ sin salir del disco de radio $\rho_0$ y llega en un tiempo $T>0$ a un punto $\mathbf p_1$ del semieje $x<0$.

Ahora usa la simetría: $\mathbf p_0$ y $\mathbf p_1$ están sobre el eje, así que $R\mathbf p_i=\mathbf p_i$. Por la [Proposición 5.12](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-simetria), $\varphi_T(\mathbf p_1)=\varphi_T(R\mathbf p_1)=R\,\varphi_{-T}(\mathbf p_1)=R\,\mathbf p_0=\mathbf p_0$. Entonces $\varphi_{2T}(\mathbf p_0)=\mathbf p_0$: la órbita es periódica. Y toda órbita que empieza con $\rho<\rho_0e^{-4\pi}$ cruza el semieje $x>0$ antes de girar $2\pi$, todavía con $\rho<\rho_0e^{-2\pi}$, de modo que es una de esas. $\blacksquare$

∎

## El péndulo: libración, rotación y la separatriz

Con todo lo anterior, el retrato completo del péndulo sale de las curvas $\tfrac12\omega^2-\cos\theta=E$. Como $E\ge-1$ siempre, hay cuatro situaciones:

- $E=-1$: reposo abajo, $(2k\pi,0)$, centros.
- $-1<E<1$: **libración** (*libration*): $\theta$ oscila entre $\pm\theta_0$, con $\cos\theta_0=-E$.
- $E=1$: la **separatriz** (*separatrix*), que pasa por las sillas $(\pm\pi,0)$, el péndulo arriba.
- $E>1$: **rotación** (*rotation*): $\omega$ no cambia de signo y el péndulo da vueltas.

Como el ángulo es periódico, el espacio de estados verdadero es un cilindro: $\theta=\pi$ y $\theta=-\pi$ son el mismo punto, y las rotaciones se cierran dando la vuelta.

*Diagrama: **El retrato del péndulo.** Ojos de libración alrededor de los centros, la separatriz de silla a silla y bandas de rotación arriba y abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-8))

¿Cuánto tarda una libración? Para amplitud $\theta_0$ chica, casi $2\pi$, el período del oscilador lineal $\theta''=-\theta$. Para amplitudes grandes, más.

**Teorema 5.14** (el período del péndulo). El período de la libración de amplitud $\theta_0\in(0,\pi)$ es $T(\theta_0)=4K(\operatorname{sen}\tfrac{\theta_0}2)$, donde

$$
K(k)=\int_0^{\pi/2}\frac{du}{\sqrt{1-k^2\operatorname{sen}^2u}}\tag{5.5}
$$

es la **integral elíptica completa de primera especie** (*complete elliptic integral*). Además $T\to2\pi$ si $\theta_0\to0$ y $T\to\infty$ si $\theta_0\to\pi$.

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-periodo).** Sale de $\theta=\theta_0$ con $\omega=0$. Por la simetría $\omega\mapsto-\omega$ y por $\theta\mapsto-\theta$ (el campo es impar), el período son cuatro cuartos iguales, y en el primero, de $\theta_0$ a $0$, $\theta'=-\sqrt{2(\cos\theta-\cos\theta_0)}$. Como $\cos\theta=1-2\operatorname{sen}^2\frac\theta2$, queda $\lvert\theta'\rvert=2\sqrt{k^2-\operatorname{sen}^2\frac\theta2}$ con $k=\operatorname{sen}\frac{\theta_0}2$, y

$$
T=4\int_0^{\theta_0}\frac{d\theta}{2\sqrt{k^2-\operatorname{sen}^2(\theta/2)}} .
$$

Sustituye $\operatorname{sen}\frac\theta2=k\operatorname{sen}u$, con $u\in[0,\tfrac\pi2]$. Entonces $\tfrac12\cos\frac\theta2\,d\theta=k\cos u\,du$, es decir $d\theta=\dfrac{2k\cos u\,du}{\sqrt{1-k^2\operatorname{sen}^2u}}$, y el denominador es $2k\cos u$. El cociente es $\dfrac{du}{\sqrt{1-k^2\operatorname{sen}^2u}}$: queda $T=4K(k)$. Si $k\to0$, el integrando tiende a $1$ uniformemente y $T\to4\cdot\frac\pi2=2\pi$. Si $k\to1$, el integrando crece hacia $1/\cos u$, cuya integral diverge; por convergencia monótona $T\to\infty$. $\blacksquare$

∎

Las cifras de referencia: $T=6{,}295169$ (10°), $7{,}416299$ (90°), $15{,}326968$ (170°) y $24{,}511115$ (179°). Cerca de arriba, $T\approx4\ln\dfrac4{\cos(\theta_0/2)}$, un crecimiento **logarítmico**: el péndulo se demora en la zona casi vertical.

> **Laboratorio interactivo: El péndulo completo: suéltalo con distinta energía y mira libración, separatriz y rotación**
>
> Usa los botones (10°, 90°, 170°, 179°, separatriz, rotación), los deslizadores o toca el plano; después «Soltar el péndulo». Se ve el péndulo de verdad y su punto en el retrato. La lectura da la energía, la clase de movimiento y el período. Arranca en $\theta_0=90°$, con $T=7{,}416299$.
>
> Suelta el péndulo y mira a la vez el balanceo y el punto en el plano. También puedes tocar el plano para elegir la condición inicial.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-3

*Diagrama: **El período crece sin límite.** A la izquierda, $T(\theta_0)$, que parte de $2\pi$. A la derecha, $\theta(t)$ para $45°$, $135°$ y $179°$: con amplitud grande, las mesetas arriba son cada vez más largas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-9))

La separatriz es una de las pocas órbitas que se escriben con funciones elementales.

**Proposición 5.15** (la separatriz explícita). Las soluciones de energía $E=1$ con $\theta(0)=0$ son $\theta(t)=\pm(4\arctan e^{t}-\pi)$, con $\omega(t)=\pm2\operatorname{sech}t$.

**Demostración · [Proposición 5.15](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-separatriz).** Con $E=1$, $\omega^2=2(1+\cos\theta)=4\cos^2\frac\theta2$. Toma $\omega=2\cos\frac\theta2$ y verifica $\theta=4\arctan e^t-\pi$: derivando, $\theta'=\dfrac{4e^t}{1+e^{2t}}=2\operatorname{sech}t$. Con $\alpha=\arctan e^t$, $\cos\frac\theta2=\cos(2\alpha-\tfrac\pi2)=\operatorname{sen}2\alpha=\dfrac{2e^t}{1+e^{2t}}=\operatorname{sech}t$. Así $\theta'=2\cos\frac\theta2=\omega$, y de $\omega=2\operatorname{sech}t$, $\omega'=-2\operatorname{sech}t\tanh t=-\operatorname{sen}\theta$, como debe. La otra rama es la imagen por $(\theta,\omega)\mapsto(-\theta,-\omega)$. $\blacksquare$

∎

Cuando $t\to\pm\infty$, $\theta\to\pm\pi$ y $\omega\to0$: la órbita sale de la silla de la izquierda y llega a la de la derecha, **sin alcanzarla nunca**.

Con rozamiento, $E$ deja de conservarse: $E'=\omega\omega'+\operatorname{sen}\theta\,\theta'=-b\,\omega^2\le0$. La energía baja y los centros se vuelven **espirales estables** (focos). Con $b=0{,}2$, el origen tiene valores propios $-0{,}1\pm0{,}994987i$ y la silla de arriba, $0{,}904988$ y $-1{,}104988$; desde $(2,0)$, en $t=10$ el estado es $(-0{,}523522;\,-0{,}359901)$. La reversibilidad también se rompe.

> **Laboratorio interactivo: Agrega rozamiento: mira cómo los centros se vuelven espirales y la energía baja**
>
> Mueve $b$ (lleva también a $0$) y la condición inicial. Arriba, la órbita en el plano; abajo, la energía contra el tiempo. La lectura da los valores propios del fondo del pozo, el estado en $t=10$ y cuánto queda del área de un disco. Puedes cambiar a doble pozo (con $b=0{,}25$). Arranca en el péndulo con $b=0{,}2$ desde $(2,0)$.
>
> Lleva b a 0 y vuelve a subirlo. Toca el plano para cambiar la condición inicial. Arriba, la órbita; abajo, su energía.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-4

El [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) usa esa energía que baja para probar, con el principio de LaSalle, que casi toda órbita termina en el reposo.

## Órbitas homoclínicas y heteroclínicas

Las órbitas que van de un punto fijo a otro, o que salen de uno y vuelven a él, ordenan todo el retrato.

**Definición 5.16** (homoclínica y heteroclínica). Sea $\mathbf x(t)$ una órbita que no es un punto fijo, con $\mathbf x(t)\to\mathbf p$ si $t\to-\infty$ y $\mathbf x(t)\to\mathbf q$ si $t\to\infty$, con $\mathbf p,\mathbf q$ puntos fijos. Es **homoclínica** (*homoclinic orbit*) si $\mathbf p=\mathbf q$ y **heteroclínica** (*heteroclinic orbit*) si $\mathbf p\ne\mathbf q$.

Son órbitas de la variedad inestable de $\mathbf p$ que también están en la variedad estable de $\mathbf q$ ([cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)). La separatriz del péndulo es heteroclínica en el plano, entre $(-\pi,0)$ y $(\pi,0)$, y homoclínica en el cilindro, donde las dos sillas son una.

**Observación 5.17** (La galería). **El doble pozo** (Duffing; entra aquí y vuelve en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html), con dos cuencas): $x'=y$, $y'=x-x^3-by$, con $E=\tfrac12y^2-\tfrac12x^2+\tfrac14x^4$. Sin rozamiento $b=0$; con rozamiento $b=0{,}25$.

Los puntos fijos son $(0,0)$, silla, y $(\pm1,0)$, centros por el [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia), con $E=-\tfrac14$. El nivel $E=0$ es $y^2=x^2-\tfrac12x^4$: un ocho.

**Proposición 5.18** (las dos homoclínicas). En el doble pozo sin rozamiento, $x(t)=\pm\sqrt2\operatorname{sech}t$, $y(t)=x'(t)=\mp\sqrt2\operatorname{sech}t\tanh t$ son dos órbitas homoclínicas del origen.

**Demostración · [Proposición 5.18](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-pozo).** Con $x=\sqrt2\operatorname{sech}t$, $x''=\sqrt2\operatorname{sech}t\,(\tanh^2t-\operatorname{sech}^2t)=\sqrt2\operatorname{sech}t\,(1-2\operatorname{sech}^2t)=x-x^3$, porque $x^3=2\sqrt2\operatorname{sech}^3t$. Luego $(x,x')$ es solución, con $x,x'\to0$ si $t\to\pm\infty$, así que es homoclínica. La otra es su imagen por $(x,y)\mapsto(-x,-y)$, que también es simetría del sistema. $\blacksquare$

∎

Las tres clases de órbitas son: **dentro de un pozo** ($-\tfrac14<E<0$), una oscilación alrededor de un solo centro; **las homoclínicas** ($E=0$), con período infinito; y **las que rodean los dos pozos** ($E>0$).

> **Laboratorio interactivo: El doble pozo: la energía, la homoclínica y las tres clases de órbitas**
>
> Toca el plano, usa los deslizadores o los botones. Arriba, el potencial $V(x)=-\tfrac12x^2+\tfrac14x^4$ con la línea de la energía $H$; abajo, la órbita con las homoclínicas en naranja. La lectura da $H$, la clase de órbita y su período. Arranca en $(1{,}2;\,0)$, dentro del pozo derecho.
>
> Toca el plano o usa los botones. Arriba, el potencial: la bolita solo llega donde V(x) no supera a H. Abajo, la órbita.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-5

*Diagrama: **Volver o llegar a otra.** A la izquierda, las dos homoclínicas del doble pozo; a la derecha, las dos heteroclínicas del péndulo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-10))

Las conexiones entre sillas son frágiles: basta un rozamiento, por pequeño que sea, para romperlas, porque $E$ deja de ser constante y la órbita que sale de la silla ya no vuelve con la misma energía. Cómo se cortan esas variedades bajo un forzamiento periódico es una puerta al caos del [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html); las homoclínicas que aparecen al mover un parámetro son del [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html).

## Ejercicios

**Ejercicio 5.1** ★☆☆. Para $x''=-x+x^2$ escribe el sistema, halla una cantidad conservada, los puntos fijos y clasifica cada uno.

**Pista.** $V'(x)=x-x^2$. Mira el signo de $V''$ en cada punto fijo.

**Solución.** $x'=y$, $y'=-x+x^2$, con $E=\tfrac12y^2+\tfrac12x^2-\tfrac13x^3$. Puntos fijos $(0,0)$ y $(1,0)$. $V''(x)=1-2x$: en $0$ vale $1>0$ (mínimo de $E$: centro); en $1$ vale $-1<0$ (silla). La energía de la silla es $\tfrac16$.

**Ejercicio 5.2** ★☆☆. Comprueba que $H=x-\ln x+y-\ln y$ tiene un mínimo estricto en $(1,1)$ y concluye que es un centro de presas y depredadores.

**Pista.** Calcula el gradiente y el Hessiano.

**Solución.** $\nabla H=(1-1/x,\,1-1/y)$ se anula solo en $(1,1)$. El Hessiano es $\operatorname{diag}(1/x^2,1/y^2)$, definido positivo: mínimo estricto y punto crítico aislado. $(1,1)$ es el único punto fijo del cuadrante y $H$ se conserva: por el [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia) es un centro.

**Ejercicio 5.3** ★★☆. Verifica que $x(t)=1-\tfrac32\operatorname{sech}^2(t/2)$ es la homoclínica de la silla $(1,0)$ del ejercicio 1.

**Pista.** Con $u=\operatorname{sech}^2(t/2)$, se tiene $u''=u-\tfrac32u^2$.

**Solución.** $x=1-\tfrac32u$, luego $x''=-\tfrac32u''=-\tfrac32u+\tfrac94u^2$. Y $-x+x^2=-1+\tfrac32u+1-3u+\tfrac94u^2=-\tfrac32u+\tfrac94u^2$. Coinciden. Si $t\to\pm\infty$, $u\to0$ y $x\to1$ con $x'\to0$; y en $t=0$, $x=-\tfrac12$, donde $V=\tfrac16$.

**Ejercicio 5.4** ★★☆. Demuestra que Euler simpléctico conserva el área exactamente y que Euler explícito la multiplica en cada paso por $1+h^2\cos q$ (péndulo).

**Pista.** Calcula el determinante de la matriz jacobiana de cada paso; el simpléctico es la composición de dos cizallas.

**Solución.** Euler: el jacobiano es $\begin{pmatrix}1&h\\-h\cos q&1\end{pmatrix}$, de determinante $1+h^2\cos q$. Simpléctico: $(q,p)\mapsto(q,p-h\operatorname{sen}q)$ tiene matriz triangular con unos en la diagonal, y $(q,p)\mapsto(q+hp,p)$ también. El determinante de la composición es $1\cdot1=1$; por el cambio de variables, el área se conserva.

**Ejercicio 5.5** ★★☆. Muestra que $x'=y-y^3$, $y'=-x-y^2$ es reversible y que el origen es un centro.

**Pista.** Reflexión $y\mapsto-y$; después, la matriz en el origen.

**Solución.** $f_1=y-y^3$ es impar en $y$ y $f_2=-x-y^2$ es par en $y$: reversible respecto de $(x,y)\mapsto(x,-y)$. La matriz en el origen es $\begin{pmatrix}0&1\\-1&0\end{pmatrix}$, con valores propios $\pm i$. Por el [Teorema 5.13](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-reversible), centro.

**Ejercicio 5.6** ★★☆. Calcula el período de las oscilaciones pequeñas alrededor de $(1,0)$ en el doble pozo.

**Pista.** $V''(1)$ es la «constante del resorte».

**Solución.** $V''(x)=3x^2-1$ vale $2$ en $x=1$. La linealización es $u''=-2u$, con período $2\pi/\sqrt2=4{,}4429$. Para $x_0=1{,}02$ el laboratorio 5 da $4{,}4442$.

**Ejercicio 5.7** ★★★. Demuestra que en $x''+x^3=0$ la oscilación de amplitud $A$ tiene período $T(A)=C/A$ y expresa $C$ con $K$.

**Pista.** La energía es $A^4/4$; sustituye $x=Au$. Para la integral, prueba $u=\cos\psi$.

**Solución.** $x'^2=\tfrac12(A^4-x^4)$, así que $T=4\sqrt2\displaystyle\int_0^A\frac{dx}{\sqrt{A^4-x^4}}=\frac{4\sqrt2}A\int_0^1\frac{du}{\sqrt{1-u^4}}$. Con $u=\cos\psi$, $1-u^4=\operatorname{sen}^2\psi\,(1+\cos^2\psi)=\operatorname{sen}^2\psi\,(2-\operatorname{sen}^2\psi)$, y la integral es $\tfrac1{\sqrt2}K(1/\sqrt2)$. Luego $C=4K(1/\sqrt2)=7{,}416299$: la misma cifra que el período del péndulo a $90°$, porque allí $k=\operatorname{sen}45°=1/\sqrt2$.

**Ejercicio 5.8** ★★★. Demuestra que el péndulo con rozamiento $b>0$ no tiene órbitas periódicas que encierren una región del plano.

**Pista.** Si hubiera una, ¿qué le pasa al área de la región que encierra?

**Solución.** Sea $D$ la región encerrada por una órbita periódica. El flujo lleva la órbita en sí misma y, por continuidad y unicidad, $\varphi_tD=D$. Pero por el [Teorema 5.10](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-liouville) con $\operatorname{div}\mathbf f=-b$, $\text{área}(\varphi_tD)=e^{-bt}\,\text{área}(D)<\text{área}(D)$ para $t>0$. Contradicción. (Las rotaciones en el cilindro no encierran un disco; hace falta la energía para descartarlas.)

**Ejercicio 5.9** ★★★. En un sistema reversible, demuestra que si $\mathbf x^*$ es asintóticamente estable, entonces $R\mathbf x^*$ es un repulsor (asintóticamente estable para $t\to-\infty$).

**Pista.** Usa $\varphi_t(R\mathbf x)=R\,\varphi_{-t}(\mathbf x)$.

**Solución.** Primero, $\mathbf f(R\mathbf x^*)=-R\mathbf f(\mathbf x^*)=0$. Sea $\mathbf y$ cerca de $R\mathbf x^*$ y $\mathbf x=R\mathbf y$, cerca de $\mathbf x^*$. Entonces $\varphi_{-t}\mathbf y=\varphi_{-t}(R\mathbf x)=R\,\varphi_t\mathbf x\to R\mathbf x^*$ si $t\to\infty$, porque $\mathbf x^*$ atrae. La estabilidad en sentido de Lyapunov se traslada igual, porque $R$ es lineal. Así $R\mathbf x^*$ repele en tiempo directo.

## Con la IA

### Prompt para la IA: Ayúdame a decidir si es un centro

```
Te voy a dar un sistema del plano con un punto fijo de valores propios imaginarios puros. Antes de responder, pídeme que busque una cantidad conservada o una simetría de inversión del tiempo. Revisa cada paso: que la cantidad no sea constante en un abierto, que el extremo sea estricto y aislado, y que la reflexión cumpla f(Rx) = −R f(x). Si nada sirve, ayúdame a pasar a polares, sin darme la respuesta.
```

### Prompt para la IA: Revisa mi cuenta del período

```
Calculé el período de una oscilación conservativa como una integral. Revisa los límites, el factor de simetría (cuatro cuartos o dos mitades) y la sustitución, y señala el primer error sin rehacer todo.
```

## La idea clave

Una cantidad que no cambia convierte una ecuación que no se puede resolver en un dibujo de curvas de nivel. Un extremo estricto garantiza un centro que la linealización solo sugería; una silla de la energía produce separatrices que dividen libración de rotación; y como la energía no se olvida, no hay atractores. Los hamiltonianos además conservan el área, y la reversibilidad da centros sin energía. **Si algo se conserva, las órbitas quedan atrapadas en sus curvas de nivel.**

## Pruébate

### Pruébate

- **¿Por qué se pide que la cantidad conservada no sea constante en ningún abierto?**
  Respuesta: Porque una constante se conservaría en cualquier sistema y la definición no diría nada.
- **¿Puede un sistema conservativo tener un punto fijo asintóticamente estable?**
  Respuesta: No: la cantidad conservada tendría que ser constante en toda su cuenca, que es un abierto.
- **¿Qué tipo de puntos fijos no degenerados tiene un hamiltoniano del plano?**
  Respuesta: Sillas (determinante del Hessiano negativo) y centros (positivo).
- **¿Cuánto cambia el área de una región en el péndulo con $b=0{,}2$ en $t=10$?**
  Respuesta: Se multiplica por $e^{-2}\approx0{,}135$.
- **¿Qué le pasa al período del péndulo al acercarse la amplitud a 180°?**
  Respuesta: Crece sin límite, de forma logarítmica.
- **¿Por qué un atractor puede existir en un sistema reversible?**
  Respuesta: Porque su espejo es un repulsor: la simetría intercambia ambos, y no exige conservar nada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el corchete de Poisson y cómo dice cuándo una cantidad se conserva en un sistema hamiltoniano?
   Pista: busca «Poisson bracket conserved quantity Hamiltonian».
2. ¿Cómo se relaciona cada simetría de un sistema mecánico con una cantidad conservada (teorema de Noether)?
   Pista: busca «Noether theorem symmetry conservation law».
3. ¿Qué es el hamiltoniano modificado de un integrador simpléctico y por qué su energía no deriva?
   Pista: busca «backward error analysis symplectic integrators modified Hamiltonian».
4. ¿Qué afirma el teorema de Kolmogórov-Arnold-Moser (KAM) sobre las órbitas de un hamiltoniano casi integrable?
   Pista: busca «KAM theorem invariant tori».
5. ¿Cómo mide el método de Melnikov si una homoclínica forzada se corta a sí misma?
   Pista: busca «Melnikov method homoclinic tangle».

## Para saber más

### Para saber más

- [Pendulum (mechanics)](https://en.wikipedia.org/wiki/Pendulum_%28mechanics%29) · el período exacto, la integral elíptica y la separatriz, en inglés
- [Liouville's theorem (Hamiltonian)](https://en.wikipedia.org/wiki/Liouville%27s_theorem_%28Hamiltonian%29) · la conservación del volumen en el espacio de fases, en inglés
- [Hamiltonian system](https://en.wikipedia.org/wiki/Hamiltonian_system) · definición y ejemplos, en inglés
- [Reversible dynamics](https://en.wikipedia.org/wiki/Reversible_dynamics) · la reversibilidad temporal, en inglés
- [Homoclinic orbit](https://en.wikipedia.org/wiki/Homoclinic_orbit) · órbitas que salen de una silla y vuelven, en inglés
- [Symplectic integrator](https://en.wikipedia.org/wiki/Symplectic_integrator) · por qué y cómo conservan la estructura, en inglés
- [scipy.special.ellipk](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.ellipk.html) · la integral elíptica en SciPy (su argumento es k^2), en inglés
- [Problemas dinámicos en DifferentialEquations.jl](https://docs.sciml.ai/DiffEqDocs/stable/solvers/dynamical_solve/) · integradores simplécticos en Julia, en inglés
- [Algoritmos de dinámica molecular en GROMACS](https://manual.gromacs.org/current/reference-manual/algorithms/molecular-dynamics.html) · el integrador leap-frog en una simulación real, en inglés
- [REBOUND](https://rebound.readthedocs.io/en/latest/) · integradores para mecánica celeste, en inglés
- [Muestreo de Monte Carlo en Stan](https://mc-stan.org/docs/reference-manual/mcmc.html) · el muestreo hamiltoniano y el integrador leapfrog, en inglés

---

# Ciclos límite: Poincaré-Bendixson, Liénard y la exclusión de órbitas cerradas

*Un corazón late, unas levaduras encienden y apagan su metabolismo y un circuito de válvulas zumba siempre con la misma fuerza, se lo arranque como se lo arranque. Ningún sistema lineal hace eso. Este capítulo define el ciclo límite, muestra cómo descartar que exista (sistemas gradiente y criterio de Dulac), demuestra paso a paso el teorema de Poincaré-Bendixson, que garantiza una órbita periódica dentro de una región atrapante sin puntos fijos, y estudia el oscilador de van der Pol: el teorema de Liénard, las oscilaciones de relajación y su período, y la glucólisis de Sel'kov.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html.

El material de Matemática está en proceso de curado: puede tener errores.

El corazón en reposo late alrededor de una vez por segundo. Si un susto lo acelera o un golpe lo interrumpe, vuelve a su ritmo y a su fuerza de siempre. En los años veinte, Balthasar van der Pol encontró el mismo comportamiento en circuitos con válvulas de vacío y propuso, con Van der Mark, modelar el latido con uno. Un péndulo sin rozamiento también oscila, pero de otra manera: cada empujón distinto produce una oscilación distinta, que se conserva para siempre. El corazón, en cambio, **olvida** cómo empezó. Este capítulo estudia la figura geométrica de ese olvido: una curva cerrada del plano de fase a la que se enroscan las órbitas vecinas.

Figuras y laboratorios usan la convención del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): punto estable lleno, repulsor (*repeller*) hueco, silla hueca con cruz, centro hueco con punto; ciclo estable en trazo grueso verde y ciclo inestable en naranja con guiones. Se supone la linealización del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html) y la energía del [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html).

## Qué es un ciclo límite y por qué no existe en sistemas lineales

> **Imagínalo así.** En una pista de patinaje redonda y vacía se puede girar a cualquier distancia del centro: hay infinitas vueltas posibles, pegadas unas a otras. En una canaleta circular, en cambio, hay **una** vuelta preferida: quien se sale un poco hacia dentro o hacia fuera resbala de regreso. La pista es un centro; la canaleta, un ciclo límite.

En todo el capítulo se estudia un sistema en el plano,

$$
\mathbf x'=\mathbf f(\mathbf x),\quad \mathbf x=(x,y)\in U\subseteq\mathbb R^2,\tag{6.1}
$$

con $U$ abierto y $\mathbf f$ de clase $C^1$, de modo que las soluciones existen y son únicas ([cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html)). Se escribe $\varphi_t(\mathbf x)$ para el estado al tiempo $t$ de la solución que sale de $\mathbf x$.

**Definición 6.1** (órbita cerrada y ciclo límite). Una **órbita periódica** u **órbita cerrada** (*closed orbit*) es la órbita de una solución no constante con $\varphi_{T}(\mathbf x)=\mathbf x$ para algún $T>0$; el menor de esos $T$ es el **período**. Un **ciclo límite** (*limit cycle*) es una órbita cerrada **aislada**: tiene una vecindad que no contiene ninguna otra órbita cerrada. Es **estable** (*stable*) si las órbitas cercanas tienden a él cuando $t\to\infty$, **inestable** (*unstable*) si tienden a él cuando $t\to-\infty$ y **semiestable** (*semi-stable*) si hace una cosa por dentro y la otra por fuera.

**Ejemplo 6.2** (un ciclo que se puede calcular). En polares $(\rho,\theta)$, sea $\rho'=\rho(1-\rho^2)$, $\theta'=1$. El ángulo gira con velocidad constante y el radio es una ecuación en la recta ([cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html)): $\rho'>0$ si $0<\rho<1$ y $\rho'<0$ si $\rho>1$. La circunferencia $\rho=1$ es una órbita de período $2\pi$ y todas las demás, salvo el origen, se enroscan hacia ella: es un ciclo límite estable. Cambiar el signo de $\rho'$ lo vuelve inestable, y $\rho'=\rho(1-\rho)^2$ (positiva a ambos lados), semiestable.

*Diagrama: **Una vuelta entre muchas, o una vuelta aislada.** En el centro lineal hay órbitas cerradas tan juntas como se quiera. En los otros tres cuadros la circunferencia $\rho=1$ es la única: estable, inestable o semiestable según lo que hacen las vecinas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-1))

En la recta no había oscilaciones ([cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html)); en el plano las hay, pero los sistemas lineales no alcanzan para producir ciclos límite.

**Proposición 6.3** (los sistemas lineales no tienen ciclos límite). Ninguna órbita cerrada de $\mathbf x'=A\mathbf x$ está aislada.

**Demostración · [Proposición 6.3](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-lineal).** Sea $\gamma(t)$ una solución periódica no constante y $c>0$. Por linealidad, $c\,\gamma(t)$ también es solución periódica. Si $c\ne1$, su órbita es distinta de la de $\gamma$: el máximo de $\|c\gamma(t)\|$ es $c$ veces el de $\|\gamma(t)\|$, que es positivo. Y con $c$ cerca de $1$ la nueva órbita está tan cerca de la original como se quiera. $\blacksquare$

∎

La consecuencia es fuerte: en un modelo lineal, la amplitud de una oscilación la fija la condición inicial. Una oscilación con **amplitud propia**, como la del latido, exige un término no lineal que inyecte energía si es chica y la quite si es grande.

Antes de buscar ciclos conviene saber dónde pueden estar.

**Proposición 6.4** (toda órbita cerrada encierra un punto fijo). Sea $\Gamma$ una órbita cerrada cuyo interior $D$ está contenido en $U$. Entonces hay un punto fijo en $D$.

**Demostración · [Proposición 6.4](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-encierra).** Por el **teorema de la curva de Jordan** (*Jordan curve theorem*), una curva cerrada simple divide el plano en una parte acotada (el interior) y otra no acotada, y es la frontera de ambas; además, $\overline D=D\cup\Gamma$ es homeomorfo a un disco cerrado (teorema de Schoenflies). Una órbita que empieza en $D$ no puede cruzar $\Gamma$, porque dos órbitas distintas no se tocan: se queda en $\overline D$ y existe para todo $t$. Así, cada $\varphi_t$ lleva $\overline D$ en sí mismo y, por el **teorema del punto fijo de Brouwer** (*Brouwer fixed-point theorem*: toda función continua de un disco cerrado en sí mismo deja algún punto quieto), tiene un punto fijo. Sea $\mathbf p_n$ un punto fijo de $\varphi_{2^{-n}}$; una subsucesión tiende a $\mathbf p\in\overline D$. Si $n\ge m$, $\varphi_{2^{-m}}$ es una potencia de $\varphi_{2^{-n}}$ y fija a $\mathbf p_n$; pasando al límite, fija a $\mathbf p$. Entonces $\varphi_t(\mathbf p)=\mathbf p$ para todo $t=k2^{-m}$ y, por continuidad, para todo $t$: $\mathbf p$ es un punto fijo. No está en $\Gamma$, que no tiene ninguno. $\blacksquare$

∎

Sin puntos fijos no hay órbitas cerradas (en un dominio sin agujeros). La figura resume el orden de las preguntas.

*Diagrama: **¿Hay órbitas cerradas?** Primero los puntos fijos; después los criterios que las descartan y, solo entonces, los que prueban que existen. Si ninguno se aplica, el método no decide.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-2))

## Descartar órbitas cerradas: sistemas gradiente y el criterio de Dulac

Un **sistema gradiente** (*gradient system*) es el que tiene la forma $\mathbf x'=-\nabla V(\mathbf x)$: el estado baja por la pendiente más fuerte de un paisaje $V$, como la bolita con mucho rozamiento del [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html). Bajando siempre no se vuelve al punto de partida.

**Teorema 6.5** (una función que baja excluye las órbitas cerradas). Sea $V$ de clase $C^1$ con $\dot V=\nabla V\cdot\mathbf f\le0$ en $U$, y tal que ninguna solución no constante cumpla $\dot V=0$ durante un intervalo de tiempo entero $[0,T]$. Entonces no hay órbitas cerradas. En particular, **los sistemas gradiente no las tienen**.

**Demostración · [Teorema 6.5](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-gradiente).** Si $\mathbf x(t)$ tiene período $T>0$,

$$
0=V(\mathbf x(T))-V(\mathbf x(0))=\int_0^T\dot V(\mathbf x(t))\,dt .
$$

El integrando es continuo y no positivo, así que es cero en todo $[0,T]$: la solución es constante, contra lo supuesto. Si $\mathbf f=-\nabla V$, $\dot V=-\|\nabla V\|^2=-\|\mathbf x'\|^2$, que es cero en un intervalo solo si la solución no se mueve. $\blacksquare$

∎

En un dominio simplemente conexo (sin agujeros), $\mathbf f=(f,g)$ es un gradiente exactamente cuando $\partial f/\partial y=\partial g/\partial x$. Por ejemplo, $x'=\operatorname{sen}y$, $y'=x\cos y$ cumple la condición con $V=-x\operatorname{sen}y$: no hay oscilaciones.

El segundo criterio mira el área. Se debe a Ivar Bendixson (1901), en el caso $g=1$, y a Henri Dulac, que agregó la función $g$.

**Teorema 6.6** (criterio de Dulac). Sea $D\subseteq U$ abierto y **simplemente conexo**, y $g:D\to\mathbb R$ de clase $C^1$. Si $\nabla\cdot(g\,\mathbf f)$ no cambia de signo en $D$ y no se anula en ningún abierto, entonces no hay ninguna órbita cerrada contenida en $D$. Con $g=1$ es el **criterio de Bendixson**.

**Demostración · [Teorema 6.6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-dulac).** Supongamos que $\Gamma\subset D$ es una órbita cerrada y sea $\Omega$ su interior, que está en $D$ porque $D$ no tiene agujeros. El [teorema de Green](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html) en su forma de flujo da

$$
\iint_\Omega \nabla\cdot(g\mathbf f)\,dA=\oint_\Gamma g\,(\mathbf f\cdot\mathbf n)\,ds ,\tag{6.2}
$$

con $\mathbf n$ la normal exterior. Sobre $\Gamma$ el campo es tangente a la curva, así que $\mathbf f\cdot\mathbf n=0$ y el lado derecho vale $0$. El izquierdo no: el integrando tiene un solo signo y no es idénticamente cero en el abierto $\Omega$. Contradicción. $\blacksquare$

∎

*Diagrama: **La demostración en una figura.** Nada atraviesa la órbita cerrada, porque $\mathbf f$ es tangente a ella; si la divergencia de $g\mathbf f$ tuviera un solo signo dentro, algo tendría que salir o entrar.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-3))

La función $g$ cambia la «velocidad de recorrido» sin cambiar las órbitas, y a veces deja el signo a la vista. No hay receta: se ensayan formas sencillas.

**Observación 6.7** (La galería). Aquí vuelven **conejos y ovejas** ($x'=x(3-x-2y)$, $y'=y(2-x-y)$, entró en el [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)) y, solo en la cuenta a mano de abajo, el **doble pozo** con rozamiento ($x'=y$, $y'=x-x^3-by$, entró en el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html)). El laboratorio prueba además un sistema cuadrático nuevo y **van der Pol** (que entra en su propia galería, más adelante).

> **Laboratorio interactivo: Dulac: prueba funciones candidatas y mira si la divergencia cambia de signo**
>
> Elige uno de los tres sistemas (conejos y ovejas, un cuadrático y van der Pol) y una función $g$. La ventana se pinta según el signo de $\nabla\cdot(g\mathbf f)$ y la lectura da qué porcentaje es positivo y qué porcentaje es negativo. Para cada sistema, decide si alguna de las candidatas descarta las órbitas cerradas, y explica por qué en uno de ellos ninguna puede.
>
> Elige un sistema y una función g. La mancha muestra el signo de ∇·(g f) en cada punto. Busca una g que no cambie de signo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-lab-1

Se comprueba a mano. Para conejos y ovejas, con $g=1/(xy)$ en el primer cuadrante, $g\mathbf f=\big((3-x-2y)/y,\ (2-x-y)/x\big)$ y

$$
\nabla\cdot(g\mathbf f)=-\frac1y-\frac1x<0 ,
$$

así que las dos especies no pueden oscilar. Para el segundo sistema del laboratorio, $x'=y$, $y'=-x-y+x^2+y^2$, la función $g=e^{-2x}$ da $\nabla\cdot(g\mathbf f)=-e^{-2x}<0$ en todo el plano. Y el doble pozo con $b>0$ tiene $\nabla\cdot\mathbf f=-b<0$: ya $g=1$ basta. El criterio **no** dice nada si la divergencia cambia de signo: puede haber órbitas cerradas o no.

## El teorema de Poincaré-Bendixson y la región atrapante

Ahora al revés: **probar que hay** una oscilación sin resolver nada, encerrando el flujo en una región de la que no puede salir y en la que no tiene dónde detenerse.

**Definición 6.8** (región atrapante y conjunto ω-límite). Una **región atrapante** (*trapping region*) es un compacto $K\subset U$ **positivamente invariante** (*positively invariant*): $\varphi_t(K)\subseteq K$ para todo $t\ge0$. El **conjunto ω-límite** (*ω-limit set*) de $\mathbf x$ es el conjunto $\omega(\mathbf x)$ de los puntos $\mathbf p$ tales que $\varphi_{t_n}(\mathbf x)\to\mathbf p$ para alguna sucesión $t_n\to\infty$: los lugares a los que la órbita vuelve una y otra vez.

Para ver que una región es atrapante basta mirar su borde. Si es una curva de nivel $h=c$, con $K$ del lado $h\le c$, y $\nabla h\cdot\mathbf f<0$ en ella, ninguna órbita sale: al salir, $h$ tendría que no decrecer. Si el borde tiene esquinas o puntos donde el flujo es tangente, el **teorema de Nagumo** (*Nagumo's theorem*) dice que alcanza con que $\mathbf f$ apunte en cada punto del borde hacia dentro o a lo largo de la región.

> **Laboratorio interactivo: La región atrapante: dibuja una región y mira si el flujo entra por todo su borde**
>
> El sistema es $x'=x-y-x(x^2+2y^2)$, $y'=x+y-y(x^2+2y^2)$. La región es un anillo con dos bordes que puedes agrandar con los deslizadores o deformar arrastrando sus tiradores. Cada flecha del borde indica si el flujo entra (trazo continuo) o sale (guiones), y la lectura da el porcentaje de cada borde por el que entra. Consigue que sea atrapante y, después, haz el anillo lo más delgado que puedas.
>
> Sistema: x' = x − y − x(x² + 2y²), y' = x + y − y(x² + 2y²). Fija el tamaño con los deslizadores o arrastra los tiradores. La meta: que el flujo entre por todo el borde.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-lab-2

### Tres hechos sobre el ω-límite

**Lema 6.9** (propiedades del ω-límite). Si la órbita positiva de $\mathbf x$ está en un compacto $K\subset U$, entonces $\omega(\mathbf x)$ es no vacío, compacto, conexo, invariante, y $\operatorname{dist}(\varphi_t(\mathbf x),\omega(\mathbf x))\to0$.

**Demostración · [Lema 6.9](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-omega).** Es no vacío porque toda sucesión en $K$ tiene una subsucesión convergente; es compacto por ser la intersección, sobre $\tau\ge0$, de las clausuras de $\{\varphi_t\mathbf x:t\ge\tau\}$. **Invariante:** si $\varphi_{t_n}\mathbf x\to\mathbf p$, por continuidad del flujo $\varphi_{t_n+s}\mathbf x\to\varphi_s\mathbf p$, así que $\varphi_s\mathbf p\in\omega(\mathbf x)$ (la solución por $\mathbf p$ no sale de $K$ y existe para todo $s$). **Distancia:** si no tendiera a $0$, un límite de puntos a distancia $\ge\delta>0$ estaría en $\omega(\mathbf x)$, imposible. **Conexo:** si $\omega(\mathbf x)=A\cup B$ con $A,B$ compactos no vacíos a distancia $\delta>0$, la órbita pasa una y otra vez cerca de $A$ y cerca de $B$; por el [valor intermedio](https://aaramirez.github.io/mate-analisis-real/05-continuidad.html), hay tiempos arbitrariamente grandes a distancia exactamente $\delta/2$ de $A$. Un límite de esos puntos está en $\omega(\mathbf x)$, a distancia $\delta/2$ de $A$ y al menos $\delta/2$ de $B$. Contradicción. $\blacksquare$

∎

El [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) vuelve sobre estos conjuntos en cualquier dimensión.

### Secciones transversales

Lo propio del plano es que un segmento corta el paso. Sea $\mathbf p$ un punto **regular** (*regular point*, $\mathbf f(\mathbf p)\ne\mathbf 0$), $\mathbf n=\mathbf f(\mathbf p)/\|\mathbf f(\mathbf p)\|$ y $\mathbf e$ un vector unitario perpendicular. Un segmento $\Sigma=\{\mathbf p+r\mathbf e:|r|\le\ell\}$ con $\ell$ tan chico que $\mathbf f\cdot\mathbf n>0$ en todo él se llama **sección transversal** (*transversal section*): todas las órbitas lo cruzan en el mismo sentido.

**Lema 6.10** (caja de flujo). Hay $\varepsilon>0$ tal que: (a) entre dos visitas de una órbita a $\Sigma$ pasa un tiempo mayor que $\varepsilon$; (b) si $\mathbf p_0$ es un punto interior de $\Sigma$, todo $\mathbf q$ suficientemente cercano a $\mathbf p_0$ tiene un tiempo pequeño $\tau(\mathbf q)$ con $\varphi_{\tau(\mathbf q)}\mathbf q\in\Sigma$, y $\varphi_{\tau(\mathbf q)}\mathbf q\to\mathbf p_0$ cuando $\mathbf q\to\mathbf p_0$.

**Demostración · [Lema 6.10](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-seccion).** Sea $h(t,\mathbf q)=(\varphi_t\mathbf q-\mathbf p)\cdot\mathbf n$, que vale $0$ cuando $t=0$ y $\mathbf q\in\Sigma$. Su derivada en $t$ es $\mathbf f(\varphi_t\mathbf q)\cdot\mathbf n$, positiva para $\mathbf q$ cerca de $\Sigma$ y $|t|\le\varepsilon$. Entonces, desde $\mathbf q\in\Sigma$, $h>0$ para $0<t\le\varepsilon$ y $h<0$ para $-\varepsilon\le t<0$: eso da (a). (b) Dado $0<\eta\le\varepsilon$, $h(-\eta,\mathbf p_0)<0<h(\eta,\mathbf p_0)$, y por continuidad lo mismo vale para $\mathbf q$ cerca de $\mathbf p_0$. Como $h$ crece en $t$, hay un único $\tau\in(-\eta,\eta)$ con $h(\tau,\mathbf q)=0$. El punto $\varphi_\tau\mathbf q$ está en la recta de $\Sigma$, cerca de $\mathbf p_0$, así que está en el segmento. $\blacksquare$

∎

*Diagrama: **La caja de flujo.** Cerca de un punto regular las órbitas son casi paralelas: todo punto $\mathbf q$ de la vecindad llega a $\Sigma$ con un pequeño ajuste de tiempo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-4))

### La monotonía

**Lema 6.11** (los cruces avanzan en un solo sentido). Los puntos $\mathbf q_1,\mathbf q_2,\mathbf q_3,\dots$ en que una órbita corta sucesivamente a $\Sigma$ son todos iguales (la órbita es periódica) o avanzan estrictamente en un mismo sentido a lo largo del segmento.

**Demostración · [Lema 6.11](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-monotonia).** Sean $t_1<t_2$ los tiempos de dos cruces consecutivos, separados por más de $\varepsilon$. Si $\mathbf q_1=\mathbf q_2$, la órbita es periódica. Si no, el arco de órbita de $\mathbf q_1$ a $\mathbf q_2$ no se corta a sí mismo y solo toca $\Sigma$ en sus extremos, así que junto con el segmento $\overline{\mathbf q_1\mathbf q_2}$ forma una curva cerrada simple $C$. Sea $J$ el segmento abierto entre ambos.

**Los dos lados.** Los puntos que están un instante después de $J$ (tiempos $0<s\le\varepsilon/2$) y los que están un instante antes ($-\varepsilon/2\le s<0$) no tocan $C$: no están en $\Sigma$ por el lema anterior, y tocar el arco exigiría otro cruce por $J$ en esos tiempos, que no hay. Cada conjunto es conexo, así que cae en una componente del complemento de $C$; como $\Sigma$ parte la vecindad de cada punto de $J$ en esos dos semidiscos, las componentes son distintas. Llamemos $I$ a la de «después» y $E$ a la de «antes».

**La trampa.** Justo después de $t_2$ la órbita está en $I$, y para salir tendría que tocar $C$: no puede tocar el arco (sería periódica) ni cruzar $J$, porque los cruces van de $E$ hacia $I$. Queda en $I$ para siempre.

**El siguiente cruce.** Con el mismo argumento, el trozo de $\Sigma$ del lado de $\mathbf q_1$ está en $E$ y el del lado de $\mathbf q_2$, en $I$. Luego $\mathbf q_3$ está más allá de $\mathbf q_2$. Se repite con cada par de cruces. $\blacksquare$

∎

*Diagrama: **La curva de Jordan hace de trampa.** El arco de $\mathbf q_1$ a $\mathbf q_2$ más el trozo de segmento encierran una región en la que la órbita entra y de la que no puede salir.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-5))

**Lema 6.12** (el ω-límite toca una sección a lo sumo una vez). $\omega(\mathbf x)$ tiene a lo sumo un punto en el interior de $\Sigma$.

**Demostración · [Lema 6.12](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-un-punto).** Si $\mathbf p\in\omega(\mathbf x)$ está en el interior de $\Sigma$, la órbita pasa cerca de $\mathbf p$ en tiempos arbitrariamente grandes y, por la caja de flujo, corta a $\Sigma$ en puntos que tienden a $\mathbf p$. Por la monotonía, los cruces forman una sucesión monótona (o constante) en un segmento compacto, que tiene un solo límite. Dos puntos distintos de $\omega(\mathbf x)$ serían dos límites. $\blacksquare$

∎

*Diagrama: **Un solo punto de acumulación.** Los cruces $\mathbf q_1,\mathbf q_2,\dots$ se apilan en $\mathbf z$; no hay manera de que también se apilen en otro punto del mismo segmento.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-6))

### El teorema

**Teorema 6.13** (Poincaré-Bendixson). Supón que la órbita positiva de $\mathbf x$ está en un compacto $K\subset U\subseteq\mathbb R^2$ y que $\omega(\mathbf x)$ no contiene puntos fijos. Entonces $\omega(\mathbf x)$ es una órbita periódica.

**Demostración · [Teorema 6.13](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-pb).** **1. Hay una órbita periódica dentro.** Sea $\mathbf y\in\omega(\mathbf x)$. Por invariancia su órbita está en $\omega(\mathbf x)$, y también $\omega(\mathbf y)$, que es no vacío. Sea $\mathbf z\in\omega(\mathbf y)$; no es un punto fijo, así que hay una sección $\Sigma$ centrada en $\mathbf z$. La órbita de $\mathbf y$ pasa cerca de $\mathbf z$ una y otra vez, y por tanto cruza $\Sigma$ infinitas veces. Todos esos cruces están en $\omega(\mathbf x)\cap\Sigma$, que tiene un solo punto. Entonces la órbita de $\mathbf y$ pasa dos veces por el mismo punto: es periódica. Llamémosla $\Gamma\subseteq\omega(\mathbf x)$; contiene a $\mathbf z$.

**2. No hay nada más.** Supongamos $\omega(\mathbf x)\ne\Gamma$. Como $\omega(\mathbf x)$ es conexo y $\Gamma$ es cerrada, $\Gamma$ no puede estar separada del resto: hay puntos $\mathbf y_n\in\omega(\mathbf x)\setminus\Gamma$ que tienden a un $\mathbf z\in\Gamma$. Con la sección en $\mathbf z$ y la caja de flujo, $\varphi_{\tau_n}\mathbf y_n\in\Sigma$. Ese punto está en $\omega(\mathbf x)\cap\Sigma$, así que es $\mathbf z$. Entonces $\mathbf y_n$ está en la órbita de $\mathbf z$, que es $\Gamma$. Contradicción. $\blacksquare$

∎

**Corolario 6.14** (la región atrapante sin puntos fijos). Una región atrapante sin puntos fijos contiene una órbita periódica.

**Demostración · [Corolario 6.14](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-region).** Para cualquier $\mathbf x\in K$, $\omega(\mathbf x)\subseteq K$ no tiene puntos fijos: es una órbita periódica por el [Teorema 6.13](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-pb). $\blacksquare$

∎

El corolario da una órbita periódica, no que sea única ni aislada (un anillo alrededor de un centro está lleno de ellas). Si hay un repulsor en medio, se le quita un disco.

**Lema 6.15** (quitar un disco alrededor de un repulsor). Si en el punto fijo $\mathbf p$ los dos valores propios de $A=D\mathbf f(\mathbf p)$ tienen parte real positiva, hay elipses tan chicas como se quiera alrededor de $\mathbf p$ que el flujo cruza hacia fuera.

**Demostración · [Lema 6.15](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-repulsor).** Como $-A$ es estable, existe $Q$ simétrica definida positiva con $A^{\mathsf T}Q+QA=\mathbb I$ (la ecuación de Lyapunov, [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html)). Con $V=(\mathbf x-\mathbf p)^{\mathsf T}Q(\mathbf x-\mathbf p)$,

$$
\dot V=(\mathbf x-\mathbf p)^{\mathsf T}(A^{\mathsf T}Q+QA)(\mathbf x-\mathbf p)+o(\|\mathbf x-\mathbf p\|^2)=\|\mathbf x-\mathbf p\|^2+o(\|\mathbf x-\mathbf p\|^2),
$$

positiva en una vecindad perforada de $\mathbf p$. $\blacksquare$

∎

**Observación 6.16** (solo en el plano). El teorema usa la curva de Jordan: vale en el plano y en la esfera, pero no en $\mathbb R^3$, donde aparecen los atractores del [cap. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html), ni en el toro (ejercicio 6). Con puntos fijos en $\omega(\mathbf x)$ hay una tercera posibilidad, sin prueba: puntos fijos unidos por órbitas homoclínicas o heteroclínicas ([cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html)).

## El teorema de Liénard y el oscilador de van der Pol

**Observación 6.17** (La galería). **Van der Pol** entra aquí: $x'=y$, $y'=\mu(1-x^2)y-x$, o sea $x''+\mu(x^2-1)x'+x=0$, con $\mu=1$ salvo que se diga otra cosa. Vuelve invertido en el tiempo en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) y en el [cap. 13](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html).

Es un resorte con un rozamiento tramposo: si $|x|>1$ el coeficiente $\mu(x^2-1)$ frena; si $|x|<1$ es negativo y **empuja**. Las oscilaciones chicas crecen y las grandes se apagan.

> **Laboratorio interactivo: Van der Pol: mueve μ y mira cómo todas las órbitas caen al mismo ciclo y cómo cambia su forma**
>
> Mueve $\mu$ entre $0{,}1$ y $8$ y suelta la órbita oscura desde donde quieras (clic en el plano o deslizadores). La lectura da el período y la amplitud del ciclo; con $\mu=1$ son $6{,}663$ y $2{,}009$. «Animar» recorre tu órbita a la vez en el plano y en el tiempo.
>
> Haz clic en el plano (o usa los deslizadores) para soltar la órbita oscura desde otro punto, y mueve μ.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-lab-3

Alfred-Marie Liénard estudió en 1928 toda una familia de ecuaciones de este tipo.

**Teorema 6.18** (Liénard). En $x''+f(x)x'+g(x)=0$, con $f,g$ de clase $C^1$, $f$ par, $g$ impar y $g(x)>0$ si $x>0$, sea $F(x)=\int_0^xf$. Si $F$ tiene un único cero positivo $a$, es negativa en $(0,a)$, es positiva y no decreciente para $x>a$ y $F(x)\to\infty$, entonces el sistema tiene exactamente una órbita periódica, que rodea al origen y es estable.

La demostración compara la energía que gana y pierde una órbita en cada vuelta; está en *Differential Equations and Dynamical Systems*, de Lawrence Perko. Van der Pol cumple las hipótesis con $g(x)=x$ y $F(x)=\mu(x^3/3-x)$, cuyo cero positivo es $a=\sqrt3$. Así que **para todo $\mu>0$** hay un único ciclo y es estable.

En el **plano de Liénard** (*Liénard plane*), $y=x'+F(x)$, la ecuación queda

$$
x'=y-F(x),\quad y'=-x ,\tag{6.3}
$$

pues $x''=y'-F'(x)x'=-x-f(x)x'$. Ahí la energía $E=\tfrac12(x^2+y^2)$ cuenta la historia:

$$
\begin{aligned}E'&=x\,(y-F(x))-yx=-x\,F(x)\\&=\mu x^2\Big(1-\frac{x^2}{3}\Big).\end{aligned}\tag{6.4}
$$

**Proposición 6.19** (el ciclo sale de la franja). Toda órbita periódica de van der Pol llega a $|x|>\sqrt3$. En particular, ninguna cabe en el disco de radio $\sqrt3$ del plano de Liénard.

**Demostración · [Proposición 6.19](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-sale).** Sobre una órbita de período $T$, $\int_0^TE'\,dt=0$. Si fuera siempre $|x|\le\sqrt3$, tendríamos $E'\ge0$, y por tanto $E'=0$ en todo instante, es decir $x\in\{0,\pm\sqrt3\}$. Por continuidad $x$ sería constante, y entonces [(6.3)](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#eq:sd06-lienard) obliga a $y$ a ser constante: no hay oscilación. $\blacksquare$

∎

*Diagrama: **Dónde se gana y dónde se pierde energía.** Arriba, $F$. Abajo, el plano de Liénard: entre las rectas $x=\pm\sqrt3$ la energía crece y fuera decrece; el ciclo (verde) equilibra las dos cuentas en cada vuelta.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-7))

**Ejemplo 6.20** (la amplitud 2 cuando μ es chico). Con $\mu$ pequeño las órbitas son casi circunferencias, $x\approx A\cos t$, y para que se cierren la energía ganada en una vuelta debe ser cero:

$$
\int_0^{2\pi}\mu A^2\cos^2t\Big(1-\frac{A^2\cos^2t}{3}\Big)dt=\mu\pi A^2\Big(1-\frac{A^2}{4}\Big)=0 ,
$$

de donde $A=2$. Es un cálculo de primer orden, no una demostración; coincide con el valor numérico $2{,}0001$ para $\mu=0{,}1$.

## Oscilaciones de relajación y separación de escalas

Con $\mu$ grande el ciclo deja de parecer una circunferencia: la solución se demora, salta, se demora y salta de vuelta. Son las **oscilaciones de relajación** (*relaxation oscillations*): una tensión se acumula despacio y se libera de golpe, como un balde que se vuelca al llenarse.

Para verlo se reescala la variable vertical del plano de Liénard, $y\mapsto\mu y$, con $F(x)=x^3/3-x$:

$$
\begin{aligned}x'&=\mu\,\big(y-F(x)\big),\\y'&=-x/\mu.\end{aligned}\tag{6.5}
$$

Hay dos **escalas de tiempo** (*time scales*). Lejos de la curva $y=F(x)$, $x$ cambia a velocidad del orden de $\mu$ y $y$ casi no se mueve. Sobre la curva, la **variedad lenta** (*slow manifold*), todo avanza a velocidad del orden de $1/\mu$. Las ramas exteriores ($|x|>1$) atraen; la central repele. La órbita baja por la rama derecha hasta el **codo** (*knee*) $(1,-2/3)$, donde la rama se termina, salta en horizontal hasta $x=-2$ y repite simétricamente.

*Diagrama: **El ciclo de relajación, con $\mu=10$.** Dos tramos lentos pegados a la cúbica y dos saltos horizontales desde los codos.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-8))

> **Laboratorio interactivo: Relajación: mira la oscilación lenta y rápida con una separación grande de escalas**
>
> Sube $\mu$ desde $1$ hasta $30$. Los tramos lentos se dibujan gruesos y los saltos con guiones; la lectura compara el período calculado con la estimación $(3-2\ln2)\,\mu$ y dice qué parte del período se va en saltar.
>
> Sube μ y compara lo que dura cada tramo. En el segundo gráfico, cada período ocupa un tercio del ancho: la escala de tiempo cambia con μ.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-lab-4

**Proposición 6.21** (el período de relajación). El recorrido de las dos ramas lentas, de $|x|=2$ a $|x|=1$, dura $(3-2\ln2)\,\mu$; los saltos, fuera de la vecindad de los codos, duran a lo sumo un tiempo del orden de $1/\mu$.

**Demostración · [Proposición 6.21](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-periodo).** Sobre $y=F(x)$ se tiene $y'=F'(x)\,x'=(x^2-1)\,x'$. Igualando con $y'=-x/\mu$, resulta $dt=-\mu\,\frac{x^2-1}{x}\,dx$. En la rama derecha $x$ va de $2$ a $1$:

$$
t_{\text{lento}}=\mu\int_1^2\Big(x-\frac1x\Big)dx=\mu\Big(\frac32-\ln2\Big).
$$

La rama izquierda es simétrica: en total $(3-2\ln2)\mu$. En un salto, mientras $|y-F(x)|\ge\delta>0$ se cumple $|x'|\ge\mu\delta$, y como $x$ recorre una longitud de a lo sumo $4$, ese trozo dura a lo sumo $4/(\mu\delta)$. $\blacksquare$

∎

Esto calcula el término principal. Que el período real cumpla $T/\mu\to3-2\ln2$ es un teorema de **perturbaciones singulares** (*singular perturbation*) que controla lo que pasa en los codos; allí la órbita se retrasa, y la corrección siguiente es de orden $\mu^{-1/3}$ (con coeficiente $\approx7{,}014$). La convergencia es lenta:

| $\mu$ | período calculado | $(3-2\ln2)\mu$ | cociente |
|---|---|---|---|
| $1$ | $6{,}663$ | $1{,}614$ | $4{,}13$ |
| $5$ | $11{,}612$ | $8{,}069$ | $1{,}44$ |
| $10$ | $19{,}078$ | $16{,}137$ | $1{,}18$ |
| $20$ | $34{,}682$ | $32{,}274$ | $1{,}07$ |

*Diagrama: **Del círculo a la relajación.** El período sale de $2\pi$ y se arrima a la recta $(3-2\ln2)\mu$; con la corrección en $\mu^{-1/3}$ el acuerdo es bueno ya desde $\mu=5$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-9))

Dos escalas tan distintas traen un problema numérico: un sistema es **rígido** (*stiff*) cuando un método explícito necesita un paso minúsculo para no volverse inestable. `scipy.integrate.solve_ivp` ofrece `Radau` y `BDF`, implícitos, y `LSODA`, que cambia solo de método. El error de estos métodos es tema de [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

### Práctica (en la terminal): Medir el período del ciclo de van der Pol en función de μ

Vas a integrar el oscilador, medir el tiempo entre dos cruces de $x=0$ hacia arriba y comparar con la estimación de relajación. Usa la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con su entorno virtual y el módulo `dinamica.py`.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `van_der_pol.py` en esa carpeta y ejecútalo con `python van_der_pol.py`. Tarda menos de un minuto.

```
"""Período del ciclo límite de van der Pol en función de μ.

Uso: python van_der_pol.py
"""
import sys

import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

from dinamica import retrato

sys.stdout.reconfigure(encoding="utf-8")

def campo(mu):
    return lambda x: [x[1], mu * (1 - x[0] ** 2) * x[1] - x[0]]

def periodo(mu, metodo="LSODA"):
    """Período, amplitud de x y número de evaluaciones del campo."""
    f = campo(mu)
    cruce = lambda t, x: x[0]        # x = 0 ...
    cruce.direction = 1              # ... de negativo a positivo
    T = 5 * (7 + 1.7 * mu)           # al menos cinco vueltas
    s = solve_ivp(lambda t, x: f(x), (0, T), [2, 0], method=metodo,
                  rtol=1e-8, atol=1e-10, events=cruce, dense_output=True)
    t1, t2 = s.t_events[0][-2:]
    x = s.sol(np.linspace(t1, t2, 20000))[0]
    return t2 - t1, np.abs(x).max(), s.nfev

mus = [0.1, 1, 2, 5, 10, 20]
print("    μ     período   amplitud   (3-2 ln 2)μ   cociente")
medidos = []
for mu in mus:
    T, A, _ = periodo(mu)
    medidos.append(T)
    est = (3 - 2 * np.log(2)) * mu
    print(f"{mu:5g}  {T:10.6f}  {A:9.4f}  {est:12.4f}  {T / est:9.3f}")

# rigidez: mismo resultado, distinto trabajo
for metodo in ("RK45", "Radau", "LSODA"):
    T, _, nfev = periodo(20, metodo)
    print(f"μ = 20 con {metodo:6s}: T = {T:.4f}, evaluaciones del campo: {nfev}")

fig, (a, b) = plt.subplots(1, 2, figsize=(11, 4.2))
retrato(campo(1), (-4, 4), (-4, 4), [(0.1, 0), (-3, 3), (3, -3)], T=25, ax=a, titulo="μ = 1: todas van al mismo ciclo")
m = np.linspace(0.1, 21, 200)
b.plot(mus, medidos, "o-", label="medido")
b.plot(m, (3 - 2 * np.log(2)) * m, "--", label="(3 − 2 ln 2) μ")
b.axhline(2 * np.pi, ls=":", color="gray", label="2π")
b.set_xlabel("μ")
b.set_ylabel("período")
b.legend()
fig.tight_layout()
plt.savefig("van_der_pol.png", dpi=120)
plt.show()
```

2. En esta máquina la salida fue:

```
    μ     período   amplitud   (3-2 ln 2)μ   cociente
  0.1    6.287111     2.0001        0.1614     38.961
    1    6.663287     2.0086        1.6137      4.129
    2    7.629874     2.0199        3.2274      2.364
    5   11.612230     2.0215        8.0685      1.439
   10   19.078365     2.0143       16.1371      1.182
   20   34.682317     2.0078       32.2741      1.075
μ = 20 con RK45  : T = 34.6823, evaluaciones del campo: 51212
μ = 20 con Radau : T = 34.6823, evaluaciones del campo: 62842
μ = 20 con LSODA : T = 34.6823, evaluaciones del campo: 28453
```

**Qué observar:** la amplitud casi no cambia (entre $2{,}00$ y $2{,}02$) mientras el período se multiplica por cinco. Con $\mu=20$ los tres métodos coinciden y `LSODA` evalúa menos (los conteos varían con la versión de SciPy). Prueba $\mu=100$ y mira cuánto se acerca el cociente a $1$.

## Ritmos biológicos: el corazón, la glucólisis y los circadianos

La **glucólisis** (*glycolysis*), la cadena de reacciones que parte la glucosa, puede oscilar: se ha observado en levaduras y en extractos celulares. En 1968 E. E. Sel'kov propuso un modelo mínimo de dos concentraciones.

**Observación 6.22** (La galería). **La glucólisis de Sel'kov** entra aquí: $x'=-x+ay+x^2y$, $y'=b-ay-x^2y$, con $x$ la concentración de ADP (adenosín difosfato), $y$ la de fructosa-6-fosfato, $a=0{,}08$ y $b=0{,}6$. Vuelve en el [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html).

El producto $x$ acelera su propia producción ($x^2y$), pero gasta el sustrato $y$. Las **isóclinas** (*nullclines*, curvas donde una derivada vale cero) se cruzan en un único punto fijo, $(b,\ b/(a+b^2))$, que aquí es $(0{,}6;\ 1{,}363636)$.

**Proposición 6.23** (cuándo oscila la glucólisis). Para $a,b>0$, el sistema de Sel'kov tiene una órbita periódica si

$$
b^4+(2a-1)b^2+a^2+a<0 .\tag{6.6}
$$

**Demostración · [Proposición 6.23](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-selkov).** **Región atrapante.** Sea $x_1>b$ la abscisa donde la recta $y=b/a-(x-b)$ corta a la isóclina $y=x/(a+x^2)$, y considera el pentágono de vértices $(0,0)$, $(x_1,0)$, $(x_1,y_1)$, $(b,b/a)$ y $(0,b/a)$. En el lado de abajo $y'=b>0$; en el izquierdo $x'=ay\ge0$; en el de arriba $y'=-x^2b/a\le0$; en el oblicuo, $x'+y'=b-x\le0$; en el derecho, $x'\le0$ porque se está bajo la isóclina. El flujo entra o es tangente: por Nagumo, no sale.

**El punto fijo.** El determinante del jacobiano es $a+b^2>0$ y la traza es

$$
\operatorname{tr}=-\frac{b^4+(2a-1)b^2+a(1+a)}{a+b^2}.
$$

Si vale [(6.6)](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#eq:sd06-selkov), la traza es positiva y el punto es un repulsor. Quitando una elipse chica ([Lema 6.15](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-repulsor)) queda una región atrapante sin puntos fijos, y se aplica el [Corolario 6.14](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-region). $\blacksquare$

∎

Con $a=0{,}08$: $0{,}346410<b<0{,}848528$.

*Diagrama: **La región atrapante de Sel'kov**, con $b=0{,}6$. El flujo entra por los cinco lados (es tangente solo en las esquinas) y el repulsor, con su disco quitado, obliga a la órbita a dar vueltas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-diagrama-10))

> **Laboratorio interactivo: La glucólisis: mueve b y mira la isóclina, la región atrapante y el ritmo**
>
> Mueve $b$ entre $0{,}1$ y $1{,}2$. Arriba se ven las isóclinas, el pentágono (elige «la región atrapante completa» para verlo entero) y, si lo hay, el ciclo; abajo, las dos concentraciones en el tiempo. Con $b=0{,}6$ el período es $9{,}623$. Mira qué le pasa al ritmo y a su tamaño al acercarte a los extremos del intervalo de oscilación.
>
> x es la concentración de ADP e y la de fructosa-6-fosfato, en unidades adimensionales; a = 0,08 queda fijo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#06-lab-5

El mismo esquema, una realimentación positiva rápida y un freno lento, aparece en otros ritmos. En el **corazón**, el **nodo sinusal** (*sinoatrial node*) genera los impulsos y se lo modela como oscilador de relajación; FitzHugh y Nagumo simplificaron las ecuaciones de Hodgkin y Huxley del impulso nervioso a un sistema plano pariente de van der Pol. Los **ritmos circadianos** (*circadian rhythms*), de unas 24 horas, nacen de genes cuyas proteínas frenan, con retraso, su propia producción; su modelo más simple usa tres variables, y ahí Poincaré-Bendixson ya no alcanza.

> **En la práctica.** Un **oscilador electrónico**, como el reloj de un microcontrolador, es un ciclo límite diseñado: la amplitud la fija el circuito, no el arranque. Para seguir cómo cambian los ciclos al variar un parámetro se usan programas de continuación como [AUTO-07p](https://github.com/auto-07p/auto-07p) (en Fortran) o MatCont (en MATLAB), y para integrar modelos rígidos, `solve_ivp` en Python o DifferentialEquations.jl en Julia.

## Ejercicios

**Ejercicio 6.1** ★☆☆. En polares, $\rho'=\rho(\rho-1)(2-\rho)$, $\theta'=1$. Halla los ciclos límite y su estabilidad.

**Pista.** Estudia el signo de $\rho'$ como en la recta.

**Solución.** $\rho'<0$ en $(0,1)$, $>0$ en $(1,2)$ y $<0$ para $\rho>2$. El origen es estable, $\rho=1$ es un ciclo inestable y $\rho=2$ uno estable, ambos de período $2\pi$.

**Ejercicio 6.2** ★☆☆. Demuestra que $x'=-2x-2xy^2$, $y'=-2y-2x^2y$ no tiene órbitas cerradas.

**Pista.** ¿Es un gradiente?

**Solución.** $\partial f/\partial y=-4xy=\partial g/\partial x$, y $V=x^2+y^2+x^2y^2$ cumple $\mathbf f=-\nabla V$. Por el [Teorema 6.5](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-gradiente) no hay órbitas cerradas.

**Ejercicio 6.3** ★★☆. Para $x'=x(r-ax-by)$, $y'=y(s-cx-dy)$ con $a,d>0$, demuestra que no hay órbitas cerradas en el primer cuadrante abierto.

**Pista.** Prueba la $g$ que funcionó con conejos y ovejas.

**Solución.** Con $g=1/(xy)$, $g\mathbf f=\big((r-ax-by)/y,\ (s-cx-dy)/x\big)$ y $\nabla\cdot(g\mathbf f)=-a/y-d/x<0$. El cuadrante es simplemente conexo: se aplica el [Teorema 6.6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-dulac).

**Ejercicio 6.4** ★★☆. Para el sistema del laboratorio 2, demuestra que el anillo $0{,}7\le\rho\le1{,}01$ es una región atrapante y que contiene una órbita periódica.

**Pista.** Calcula $\rho\rho'=xx'+yy'$ y $\theta'$.

**Solución.** $\rho\rho'=(x^2+y^2)-(x^2+y^2)(x^2+2y^2)$, o sea $\rho'=\rho\big(1-\rho^2(1+\operatorname{sen}^2\theta)\big)$, y $\theta'=1$. En $\rho=0{,}7$: $\rho^2(1+\operatorname{sen}^2\theta)\le0{,}98<1$, así que $\rho'>0$. En $\rho=1{,}01$: $\rho^2(1+\operatorname{sen}^2\theta)\ge1{,}0201>1$, así que $\rho'<0$. El único punto fijo es el origen (porque $\theta'=1$ fuera de él) y no está en el anillo: [Corolario 6.14](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-region).

**Ejercicio 6.5** ★★☆. Para Sel'kov con $a=0{,}08$, obtén el intervalo de $b$ en que el punto fijo es un repulsor.

**Pista.** En [(6.6)](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#eq:sd06-selkov) pon $u=b^2$.

**Solución.** $u^2-0{,}84\,u+0{,}0864<0$ tiene raíces $u=\dfrac{0{,}84\pm\sqrt{0{,}7056-0{,}3456}}{2}=\dfrac{0{,}84\pm0{,}6}{2}$, es decir $0{,}12$ y $0{,}72$. Luego $\sqrt{0{,}12}=0{,}346410<b<\sqrt{0{,}72}=0{,}848528$.

**Ejercicio 6.6** ★★☆. En el toro de ángulos $(\theta_1,\theta_2)$, sea $\theta_1'=1$, $\theta_2'=\sqrt2$. ¿Hay puntos fijos? ¿Órbitas periódicas? ¿Qué dice esto de Poincaré-Bendixson?

**Pista.** Para que una órbita se cierre, $T$ y $\sqrt2\,T$ tienen que ser múltiplos de $2\pi$.

**Solución.** No hay puntos fijos. Una órbita periódica exigiría $T=2\pi m$ y $\sqrt2T=2\pi n$ con $m,n$ enteros positivos, y entonces $\sqrt2=n/m$, imposible. El toro es compacto e invariante, pero el teorema no vale en él: la curva de Jordan falla (un círculo del toro puede no separar nada).

**Ejercicio 6.7** ★★★. Sea $A$ un anillo (una región con un agujero) y $g$ de clase $C^1$ con $\nabla\cdot(g\mathbf f)$ de un solo signo y no nula en ningún abierto. Demuestra que hay a lo sumo una órbita cerrada en $A$, y concluye que la del ejercicio 4 es única y es un ciclo límite.

**Pista.** Dos órbitas cerradas en $A$ rodean el agujero y están una dentro de otra. Usa Green en la región entre ambas.

**Solución.** Una órbita cerrada de $A$ cuyo interior estuviera entero en $A$ contradice el [Teorema 6.6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#sd06-dulac), así que rodea el agujero. Dos de ellas están anidadas; la región $\Omega$ entre ambas está en $A$ y por [(6.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html#eq:sd06-green), con $\mathbf f\cdot\mathbf n=0$ en las dos curvas, $\iint_\Omega\nabla\cdot(g\mathbf f)=0$. Imposible. En el ejercicio 4, con $g=1$, $\nabla\cdot\mathbf f=2-4x^2-8y^2$. En el anillo $1/\sqrt2\le\rho\le1{,}01$ se tiene $4x^2+8y^2\ge4\rho^2\ge2$: la divergencia es $\le0$ y solo se anula en dos puntos, así que ahí hay a lo sumo una órbita cerrada. Ese anillo es atrapante (en $\rho=1/\sqrt2$ el flujo entra o es tangente) y ninguna órbita periódica baja de él, porque dentro $\rho'>0$. La órbita del ejercicio 4 es única y aislada: un ciclo límite.

**Ejercicio 6.8** ★★★. Calcula el período de relajación, al primer orden en $\mu$, de $x'=\mu(y-x^3+3x)$, $y'=-x/\mu$.

**Pista.** Los codos siguen en $x=\pm1$; busca adónde llega el salto.

**Solución.** $F=x^3-3x$, $F(1)=-2$ y el otro punto con $F=-2$ es $x=-2$. Sobre la rama lenta $dt=-\mu\,\frac{3(x^2-1)}{x}dx$, y $T\approx2\mu\int_1^2\frac{3(x^2-1)}{x}dx=6\mu\big(\tfrac32-\ln2\big)=3\,(3-2\ln2)\,\mu$.

## Con la IA

### Prompt para la IA: Ayúdame a construir una región atrapante

```
Te daré un sistema plano y una región candidata. No me des la respuesta: pídeme el producto del campo con la normal en cada tramo del borde, señala dónde falla y pregúntame qué cambiaría. Al final, verifica que no haya puntos fijos dentro.
```

### Prompt para la IA: Revisa mi prueba de que no hay órbitas cerradas

```
Te paso una demostración con un gradiente o una función de Dulac. Comprueba lo que suelo olvidar: dominio simplemente conexo, g derivable en todo él, divergencia de un solo signo. Si fallan, dame un contraejemplo.
```

## La idea clave

En el plano, una región atrapante sin puntos fijos guarda una órbita periódica (las órbitas no se cruzan y una curva cerrada separa el plano); para llamarla ciclo límite hay que ver además que está aislada (con Dulac en el anillo, o con Liénard). Para descartar oscilaciones se busca algo que solo baje (gradiente, Lyapunov) o una divergencia de un solo signo. Y cuando hay dos escalas de tiempo, la geometría de la curva lenta da la forma y el período de la oscilación.

## Pruébate

### Pruébate

- **¿Qué distingue un ciclo límite de las órbitas de un centro?**
  Respuesta: Está aislado: no hay otras órbitas cerradas cerca, y las vecinas se acercan o se alejan de él.
- **¿Por qué un sistema lineal no tiene ciclos límite?**
  Respuesta: Si γ es periódica, cγ también lo es y está tan cerca como se quiera.
- **Si la divergencia cambia de signo, ¿hay una órbita cerrada?**
  Respuesta: No se sabe: Dulac solo sirve para descartar.
- **¿Qué dos cosas hay que comprobar para usar Poincaré-Bendixson con una región?**
  Respuesta: Que sea compacta y positivamente invariante, y que no contenga puntos fijos.
- **¿Por qué el teorema no vale en tres dimensiones?**
  Respuesta: Porque una curva cerrada no separa el espacio; no hay trampa de Jordan.
- **¿Cómo crece el período de van der Pol con μ grande?**
  Respuesta: Linealmente, como (3 − 2 ln 2)μ, casi todo gastado en los tramos lentos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pregunta la segunda parte del problema 16 de Hilbert sobre los ciclos límite de sistemas polinómicos, y qué se sabe?
   Pista: busca «Hilbert's sixteenth problem limit cycles».
2. ¿Qué es el índice de Poincaré de una curva y por qué obliga a que los puntos fijos encerrados sumen 1?
   Pista: busca «Poincaré index theory vector field».
3. ¿Qué es un canard en un sistema con dos escalas y por qué el ciclo de van der Pol forzado a desplazarse puede crecer de golpe?
   Pista: busca «canard explosion».
4. ¿Cómo describen Tikhonov y Fenichel la variedad lenta de un sistema singularmente perturbado?
   Pista: busca «geometric singular perturbation theory».

## Para saber más

### Para saber más

- [Limit cycle](https://en.wikipedia.org/wiki/Limit_cycle) · definición, tipos y criterios, en inglés
- [Poincaré–Bendixson theorem](https://en.wikipedia.org/wiki/Poincar%C3%A9%E2%80%93Bendixson_theorem) · enunciado, historia y por qué es propio del plano, en inglés
- [Liénard equation](https://en.wikipedia.org/wiki/Li%C3%A9nard_equation) · la ecuación y el teorema, en inglés
- [Van der Pol oscillator](http://www.scholarpedia.org/article/Van_der_Pol_oscillator) · artículo de Scholarpedia sobre el oscilador y sus regímenes, en inglés
- [Glycolytic oscillation](https://en.wikipedia.org/wiki/Glycolytic_oscillation) · las oscilaciones de la glucólisis y sus modelos, en inglés
- [Nonlinear Dynamics and Chaos, MIT OpenCourseWare](https://ocw.mit.edu/courses/18-385j-nonlinear-dynamics-and-chaos-fall-2004/) · curso con apuntes sobre el plano de fase y los ciclos límite, en inglés
- [solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · la documentación de SciPy sobre los métodos explícitos e implícitos, en inglés

---

# Bifurcaciones en el plano: Hopf, homoclínicas y de ciclos

*Una mezcla química quieta empieza de pronto a cambiar de color cada medio minuto, y deja de hacerlo si se la alimenta un poco menos. En el plano aparecen bifurcaciones que la recta no conoce: las que crean y destruyen oscilaciones. Este capítulo estudia la bifurcación de Hopf, en su versión suave (supercrítica) y en la que salta (subcrítica), y tres maneras globales de crear o romper un ciclo: la silla-nodo de ciclos, el período infinito y la órbita homoclínica. Demuestra la forma normal en polares, cómo crece el período en cada caso y que el brusselator tiene una Hopf en b = 1 + a², y enseña a decidir el tipo de Hopf con el coeficiente de Lyapunov.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html.

El material de Matemática está en proceso de curado: puede tener errores.

En la década de 1950, Boris Belousov mezcló bromato, ácido malónico y un catalizador de cerio y vio algo que sus colegas no quisieron creer: la solución pasaba de amarilla a incolora y vuelta a amarilla, una y otra vez. Anatol Zhabotinsky retomó el experimento en los años sesenta, y hoy la **reacción de Belousov-Zhabotinsky** (*Belousov-Zhabotinsky reaction*, o BZ) se muestra en las clases de química. No contradice la termodinámica: oscila mientras está lejos del equilibrio y termina por apagarse.

El experimento plantea la pregunta del capítulo. Si se cambia poco a poco una concentración, ¿cómo **empieza** a oscilar algo que estaba quieto? ¿Con una oscilación diminuta que crece, o de golpe con una grande? ¿Con un ritmo normal, o muy lento? Cada respuesta corresponde a una bifurcación distinta del plano.

Los retratos usan la leyenda del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): punto estable lleno, inestable hueco, silla hueca con cruz, ciclo estable verde y grueso, ciclo inestable naranja con guiones. El color nunca va solo.

## De la recta al plano: las bifurcaciones locales de puntos fijos

> **Imagínalo así.** Un ascensor detenido entre dos pisos puede empezar a fallar de dos maneras: se desliza sin parar hacia un lado, o empieza a rebotar cada vez más fuerte. En un sistema plano pasa lo mismo cuando un equilibrio pierde la estabilidad: se escapa en una dirección (un valor propio real cruza el cero) o empieza a dar vueltas (un par complejo cruza el eje imaginario).

Sea $\mathbf x'=\mathbf f(\mathbf x,\mu)$ con $\mathbf x\in\mathbb R^2$, $\mu\in\mathbb R$ un parámetro y $\mathbf f$ de clase $C^1$. Como en el [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html), una **bifurcación** es un valor de $\mu$ donde cambia el retrato de fase en lo cualitativo. Es **local** si basta mirar un entorno de un punto fijo, y **global** si depende de órbitas que recorren una región grande.

**Proposición 7.1** (sin valor propio en el eje imaginario no hay bifurcación local de equilibrios). Sea $\mathbf x_0$ un punto fijo para $\mu=\mu_0$ tal que ningún valor propio de $D\mathbf f(\mathbf x_0,\mu_0)$ tiene parte real nula. Entonces, para $\mu$ cerca de $\mu_0$, hay un único punto fijo $\mathbf x^*(\mu)$ cerca de $\mathbf x_0$, depende de $\mu$ de forma $C^1$ y tiene el mismo tipo de estabilidad.

**Demostración · [Proposición 7.1](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-persiste).** Cero no es valor propio, así que $D\mathbf f(\mathbf x_0,\mu_0)$ es invertible. Por el [teorema de la función implícita](https://aaramirez.github.io/mate-calculo-varias-variables/06-implicita-e-inversa.html), cerca de $(\mathbf x_0,\mu_0)$ las soluciones de $\mathbf f(\mathbf x,\mu)=0$ forman la gráfica de una única función $C^1$, $\mathbf x^*(\mu)$. La matriz $D\mathbf f(\mathbf x^*(\mu),\mu)$ depende continuamente de $\mu$, y con ella las raíces $\lambda=\tfrac12\big(\tau\pm\sqrt{\tau^2-4\Delta}\big)$, donde $\tau$ es la traza y $\Delta$ el determinante. Las partes reales, que no eran nulas en $\mu_0$, conservan el signo cerca de $\mu_0$. $\blacksquare$

∎

Con el teorema de Hartman-Grobman del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html), el retrato cerca del punto no cambia en lo cualitativo. Para que algo pase, un valor propio tiene que tocar el eje imaginario, y solo hay dos maneras: **un valor propio real pasa por $0$** ($\Delta=0$) o **un par $\pm i\omega$ con $\omega>0$ cruza el eje** ($\tau=0$, $\Delta>0$).

*Diagrama: **Dos maneras de perder la estabilidad.** Dos planos complejos: a la izquierda un valor propio real cruza el cero; a la derecha un par conjugado cruza el eje imaginario lejos del cero.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-1))

La primera manera ya se conoce.

**Observación 7.2** (La galería). **Las formas normales** (entraron en el [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html)): silla-nodo $r+x^2$, transcrítica $rx-x^2$ y horquilla $rx\mp x^3$. En el plano se les agrega una dirección que solo se contrae, $y'=-y$.

Por ejemplo, $x'=\mu-x^2$, $y'=-y$ tiene para $\mu>0$ un nodo estable en $(\sqrt\mu,0)$ y una silla en $(-\sqrt\mu,0)$, que chocan en $\mu=0$ y desaparecen: de ahí el nombre **silla-nodo** (*saddle-node*). El **teorema de la variedad central** (*center manifold theorem*) garantiza que, en general, la dinámica interesante queda en una curva invariante tangente al vector propio del valor propio nulo. La novedad del plano es la segunda manera.

## Hopf supercrítica: nace un ciclo pequeño y estable

La **bifurcación de Hopf** (*Hopf bifurcation*, o de Poincaré-Andronov-Hopf) es la que ocurre cuando un par complejo cruza el eje imaginario. En su versión más simple se escribe en polares.

**Observación 7.3** (La galería). **La forma normal de Hopf** (entra aquí; vuelve en el [cap. 13](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html)): supercrítica $\rho'=\mu\rho-\rho^3$, $\theta'=1$; subcrítica con histéresis $\rho'=\mu\rho+\rho^3-\rho^5$, $\theta'=1$. Aquí $\rho\ge0$ es el radio.

En cartesianas la supercrítica es $x'=\mu x-y-x(x^2+y^2)$, $y'=x+\mu y-y(x^2+y^2)$. El jacobiano en el origen tiene valores propios $\mu\pm i$.

> **Laboratorio interactivo: Hopf: cruza el parámetro y mira nacer el ciclo y crecer su amplitud**
>
> Mueve $\mu$ de negativo a positivo. A la izquierda (arriba en el celular), las órbitas y unos puntos que las recorren; a la derecha, el radio del ciclo contra $\mu$. La lectura da el período y el factor por el que se achica en cada vuelta la distancia al ciclo. Antes de pulsar «Mostrar el radio», predice: si con $\mu=0{,}25$ el ciclo tiene radio $r$, ¿cuánto vale el radio con $\mu=1$, que está cuatro veces más lejos del valor crítico? Pulsa el botón para comprobarlo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-lab-1

**Definición 7.4** (forma normal de Hopf). Sean $\alpha>0$, $\omega\ne0$ y $l,\kappa$ constantes. La **forma normal** (*normal form*) truncada de Hopf es, con $z=x+iy$,

$$
\begin{aligned}
z'={}&(\alpha\mu+i\omega)\,z\\
&+(l+i\kappa)\,z\,|z|^2 .
\end{aligned}\tag{7.1}
$$

El número $l$ es el **primer coeficiente de Lyapunov** (*first Lyapunov coefficient*) en esta normalización. Si $l<0$ la bifurcación es **supercrítica** (*supercritical*); si $l>0$, **subcrítica** (*subcritical*).

**Teorema 7.5** (la forma normal en polares). En [(7.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-forma) con $l\ne0$: (a) en polares, $\rho'=\alpha\mu\rho+l\rho^3$ y $\theta'=\omega+\kappa\rho^2$. (b) Hay una órbita periódica si y solo si $\alpha\mu/l<0$, y es el círculo de radio $\rho^*=\sqrt{-\alpha\mu/l}$. (c) Es estable si $l<0$ e inestable si $l>0$. (d) Su período es $2\pi/|\omega+\kappa\rho^{*2}|$, que tiende a $2\pi/|\omega|$ cuando $\mu\to0$.

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-hopf-polar).** (a) Con $z=\rho e^{i\theta}$ y $\rho>0$, $z'=(\rho'+i\rho\theta')e^{i\theta}$. El segundo miembro es $\big[(\alpha\mu+i\omega)\rho+(l+i\kappa)\rho^3\big]e^{i\theta}$. Al dividir por $e^{i\theta}$, la parte real da $\rho'$ y la imaginaria, $\rho\theta'$.

(b) La ecuación de $\rho$ no depende de $\theta$: es un flujo en la recta. En $\rho>0$ sus puntos fijos cumplen $\alpha\mu+l\rho^2=0$, que tiene solución positiva, única, si y solo si $\alpha\mu/l<0$. Si $\rho(0)$ no es punto fijo, $\rho(t)$ es estrictamente monótona ([cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html)) y no vuelve a su valor inicial: fuera del círculo no hay órbitas periódicas. Sobre él, $\theta'$ es constante, igual a $\omega+\kappa\rho^{*2}$, que no es cero para $\mu$ pequeño.

(c) Con $g(\rho)=\alpha\mu\rho+l\rho^3$, $g'(\rho^*)=\alpha\mu+3l\rho^{*2}=-2\alpha\mu$, cuyo signo es el de $l$ porque $\alpha\mu/l<0$ y $\alpha>0$. Si $l<0$, el radio converge a $\rho^*$; si $l>0$, se aleja. (d) Es el tiempo en que $\theta$ avanza $2\pi$. $\blacksquare$

∎

El caso supercrítico, con $\alpha=1$, $l=-1$: para $\mu\le0$ todo cae al origen; para $\mu>0$ el origen repele y nace un ciclo estable de radio $\sqrt\mu$. La amplitud arranca en **cero** y crece como $\sqrt{\mu}$, mientras el período se queda en $2\pi/\omega$. En $\mu=0$ la linealización ve un centro, pero $\rho'=-\rho^3$ da $\rho(t)=\rho_0/\sqrt{1+2\rho_0^2t}$: las órbitas caen, aunque muy despacio.

*Diagrama: **Hopf supercrítica.** Tres retratos con $\mu=-0{,}4$, $0$ y $0{,}5$: foco estable, caída lenta y ciclo estable de radio $\sqrt\mu$ alrededor de un foco inestable.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-2))

**Observación 7.6** (La galería). **El centro dudoso** (entró en el [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)): $x'=-y+ax(x^2+y^2)$, $y'=x+ay(x^2+y^2)$, que en polares es $\rho'=a\rho^3$, $\theta'=1$.

El centro dudoso es [(7.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-forma) con $\mu=0$, $\omega=1$, $l=a$ y $\kappa=0$. La linealización ve siempre un centro; el signo de $a$, invisible para ella, decide si al agregar $\mu\rho$ aparecerá un ciclo estable ($a<0$) o uno inestable ($a>0$). Por eso al coeficiente $l$ hay que calcularlo.

## Hopf subcrítica: el salto a una oscilación grande

Si $l>0$, el ciclo existe **antes** de la bifurcación ($\mu<0$), es inestable y rodea a un equilibrio estable. Al crecer $\mu$ se encoge sobre él, y en $\mu=0$ el equilibrio pierde la estabilidad sin ningún ciclo pequeño que recoja las órbitas: se van lejos. Adónde van lo deciden términos que la forma cúbica no tiene. En la pieza de la galería, $-\rho^5$ frena el crecimiento.

> **Laboratorio interactivo: Subcrítica contra supercrítica: compara el salto brusco con el crecimiento suave**
>
> Los dos sistemas reciben el mismo parámetro y el mismo empujón inicial $\rho_0$ (el cuadrado en el plano). Deja $\rho_0$ pequeño y sube $\mu$ pasando por cero: mira el radio final de cada uno. Después, con $\mu=-0{,}1$, sube $\rho_0$ hasta que la subcrítica deje de volver al reposo y anota tu estimación de ese umbral; pulsa «Mostrar el umbral» para compararla.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-lab-2

**Teorema 7.7** (los ciclos de la subcrítica con histéresis). Para $\rho'=g(\rho)=\mu\rho+\rho^3-\rho^5$, $\theta'=1$, los ciclos son los círculos con

$$
\rho_\pm^2=\frac{1\pm\sqrt{1+4\mu}}2 .\tag{7.2}
$$

Si $\mu<-\tfrac14$ no hay ninguno. Si $-\tfrac14<\mu<0$ hay dos: $\rho_-$ inestable y $\rho_+$ estable, y el origen es estable. Si $\mu>0$ hay uno, $\rho_+$, estable, y el origen es inestable.

**Demostración · [Teorema 7.7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-ciclos-sub).** Como en la [Teorema 7.5](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-hopf-polar), los ciclos son los ceros positivos de $g$. Con $u=\rho^2$ queda $u^2-u-\mu=0$, de donde [(7.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-radios). Para $\mu<-\tfrac14$ el discriminante es negativo; para $-\tfrac14<\mu<0$ las dos raíces son positivas y distintas; para $\mu>0$, $u_-<0$. La estabilidad sale del signo de $g$: se factoriza $g(\rho)=-\rho\,(\rho^2-u_-)(\rho^2-u_+)$. Con dos raíces, $g<0$ en $(0,\rho_-)$, $g>0$ en $(\rho_-,\rho_+)$ y $g<0$ después. Con $\mu>0$, $g>0$ en $(0,\rho_+)$ y $g<0$ después. $\blacksquare$

∎

En $\mu=-0{,}1$ los ciclos tienen radios $0{,}335711$ (inestable) y $0{,}941965$ (estable). El inestable es un **umbral**: un empujón menor que él muere, uno mayor crece hasta la oscilación grande. Es la ecuación $rx+x^3-x^5$ del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html), leída como un radio.

> **Imagínalo así.** Una silla que se inclina hacia atrás: con un empujón pequeño vuelve a su sitio; pasado cierto ángulo, cae del todo. La Hopf supercrítica es como un grifo que empieza a gotear cuando se abre un poco más: el efecto crece desde cero. La subcrítica es la silla.

*Diagrama: **Suave contra brusca.** Radio del ciclo contra $\mu$. En la supercrítica crece como $\sqrt\mu$; en la subcrítica salta a $\rho=1$ en $\mu=0$ y, al volver, se mantiene hasta $\mu=-1/4$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-3))

Por eso la subcrítica preocupa en ingeniería: la oscilación llega sin aviso y, para apagarla, no basta con devolver el parámetro al valor crítico. El aleteo (*flutter*) de un ala, donde el aire alimenta la vibración a partir de cierta velocidad, puede ser de cualquiera de los dos tipos.

## Bifurcaciones globales: silla-nodo de ciclos, período infinito y homoclínica

Una oscilación también puede nacer o morir sin que ningún punto fijo cambie de estabilidad. Para verlo hay que mirar el retrato completo.

### Silla-nodo de ciclos

En $\mu=-\tfrac14$ los radios $\rho_\pm$ de [(7.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-radios) coinciden en $\sqrt{1/2}\approx0{,}707107$. Es una **silla-nodo de ciclos** (*saddle-node of cycles* o *fold of limit cycles*): un ciclo estable y uno inestable chocan y desaparecen, igual que dos puntos fijos en la silla-nodo. Al subir $\mu$, aparecen de la nada, con radio grande y período finito, lejos del origen.

*Diagrama: **Nacen dos ciclos de golpe.** Retratos con $\mu=-0{,}35$ (sin ciclos), $-1/4$ (un ciclo semiestable) y $-0{,}1$ (uno inestable y uno estable).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-4))

Juntas, la subcrítica en $\mu=0$ y la silla-nodo de ciclos en $\mu=-\tfrac14$ producen **histéresis** (*hysteresis*): entre los dos valores conviven el reposo y la oscilación, y cuál se ve depende de la historia.

> **Laboratorio interactivo: Silla-nodo de ciclos: el lazo de histéresis en la amplitud de $\rho'=\mu\rho+\rho^3-\rho^5$**
>
> Mueve $\mu$ despacio, o pulsa «Subir y bajar μ solo», y mira la bola (el radio actual) sobre la gráfica de $g$ y su rastro en el diagrama. El estado lleva un ruido mínimo para que pueda salir del origen cuando este se vuelve inestable. Predice antes de mirar las ramas: al subir $\mu$ solo, ¿el estado salta justo cuando el origen se vuelve inestable o un poco después? Anota el $\mu$ en que $\rho$ pasa de $0{,}5$, y pulsa «Mostrar las ramas teóricas» para comparar con la subida y con la bajada.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-lab-3

### Período infinito

Considera sobre el círculo de radio $1$ la dinámica $\theta'=\mu-\operatorname{sen}\theta$, con $\rho'=\rho(1-\rho^2)$ para que el círculo atraiga. Si $|\mu|<1$, $\theta'$ se anula dos veces y sobre el círculo hay un nodo y una silla. En $\mu=1$ chocan, y para $\mu>1$ queda un ciclo. Es la **bifurcación de período infinito** (*infinite-period bifurcation*, o silla-nodo sobre un círculo invariante).

**Proposición 7.8** (el período cerca de una silla-nodo sobre el círculo). Para $\mu>1$, el período del ciclo es

$$
\begin{aligned}
T(\mu)&=\int_0^{2\pi}\frac{d\theta}{\mu-\operatorname{sen}\theta}\\
&=\frac{2\pi}{\sqrt{\mu^2-1}},
\end{aligned}\tag{7.3}
$$

y $T(\mu)\sim\pi\sqrt2/\sqrt{\mu-1}$ cuando $\mu\to1^+$.

**Demostración · [Proposición 7.8](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-periodo).** Como $\theta'>0$, el tiempo de una vuelta es $\int d\theta/\theta'$. Con $u=\tan(\theta/2)$ se tiene $\operatorname{sen}\theta=2u/(1+u^2)$ y $d\theta=2\,du/(1+u^2)$, y $u$ recorre toda la recta:

$$
T=\int_{-\infty}^{\infty}\frac{2\,du}{\mu(1+u^2)-2u}=\frac2\mu\int_{-\infty}^{\infty}\frac{du}{(u-1/\mu)^2+b^2},\qquad b=\frac{\sqrt{\mu^2-1}}{\mu}.
$$

La última integral vale $\pi/b$, así que $T=2\pi/(\mu b)=2\pi/\sqrt{\mu^2-1}$. Para la asintótica, $\mu^2-1=(\mu-1)(\mu+1)$ y $\mu+1\to2$. $\blacksquare$

∎

El ciclo nace con su tamaño completo, pero casi inmóvil: tarda $13{,}711$ unidades de tiempo con $\mu=1{,}1$, $44{,}318$ con $1{,}01$ y $140{,}461$ con $1{,}001$. Casi todo ese tiempo lo pasa en el «fantasma» de los puntos que desaparecieron, el cuello de botella del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html).

*Diagrama: **Período infinito.** Silla y nodo sobre el círculo para $\mu<1$, ciclo para $\mu>1$, y la curva $T=2\pi/\sqrt{\mu^2-1}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-5))

### Homoclínica

La tercera manera es que el ciclo crezca hasta tropezar con una silla. Una órbita **homoclínica** (*homoclinic orbit*) sale de una silla por su variedad inestable y vuelve a la misma silla por la estable ([cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html)).

**Observación 7.9** (La galería). **La homoclínica** (entra aquí): $x'=y$, $y'=\mu y+x-x^2+xy$.

Sus puntos fijos son $(0,0)$ y $(1,0)$. En el origen el jacobiano tiene determinante $-1$: es una silla, con $\lambda=\tfrac12\big(\mu\pm\sqrt{\mu^2+4}\big)$. En $(1,0)$ la traza es $\mu+1$ y el determinante $1$: foco que pasa de estable a inestable en $\mu=-1$. Ahí hay una Hopf supercrítica (la sección siguiente lo comprueba) y nace un ciclo estable. Al subir $\mu$ crece hasta que en $\mu_c\approx-0{,}864545$ (valor numérico) toca la silla y se convierte en homoclínica. Para $\mu>\mu_c$ ya no existe: el ciclo vive en $-1<\mu<\mu_c$.

*Diagrama: **La bifurcación homoclínica.** Antes de $\mu_c$, ciclo estable; en $\mu_c$, la variedad inestable vuelve por la estable; después, pasa por fuera.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-6))

**Teorema 7.10** (crecimiento logarítmico del período). Supón que cerca de la silla hay coordenadas en las que el flujo es $u'=\lambda_u u$, $v'=-\lambda_s v$, con $0<\lambda_u<\lambda_s$, y que la vuelta desde la sección $u=\delta$ hasta la sección $v=\delta$ es una aplicación $C^1$, $u=\beta(\mu)+a v+o(v)$, con $a>0$, $\beta(\mu_c)=0$, $\beta'(\mu_c)\ne0$ y un tiempo de recorrido acotado. Entonces, del lado $\beta>0$ y cerca de $\mu_c$, hay un ciclo estable cuyo período es

$$
\begin{aligned}
T&=\frac1{\lambda_u}\ln\frac1{|\mu-\mu_c|}\\
&\quad+O(1).
\end{aligned}\tag{7.4}
$$

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-log).** *El paso por la silla.* Una órbita que entra por $v=\delta$ con $u>0$ sigue $u(t)=ue^{\lambda_ut}$, así que llega a $u=\delta$ en el tiempo $t_s=\lambda_u^{-1}\ln(\delta/u)$. En ese momento $v=\delta e^{-\lambda_st_s}=\delta\,(u/\delta)^\nu$, con $\nu=\lambda_s/\lambda_u>1$.

*El retorno.* Componiendo con la vuelta, la aplicación de la sección $v=\delta$ en sí misma es $P(u)=\beta+a\delta(u/\delta)^\nu+o(u^\nu)$. Como $\nu>1$, $P(u)-\beta=o(u)$ y $P'(u)\to0$ cuando $u\to0$. Entonces, para $\beta>0$ pequeño, $P$ lleva el intervalo $[\beta/2,2\beta]$ dentro de sí mismo y es una contracción: tiene un único punto fijo $u^*$, que es atractor, y $u^*=\beta+o(\beta)$.

*El período.* Es el paso por la silla más la vuelta: $T=\lambda_u^{-1}\ln(\delta/u^*)+O(1)$. Como $u^*/\beta\to1$ y $\beta/(\mu-\mu_c)\to\beta'(\mu_c)\ne0$, $\ln(1/u^*)=\ln(1/|\mu-\mu_c|)+O(1)$. $\blacksquare$

∎

*Diagrama: **El esquema de la prueba.** Paso lineal junto a la silla entre las dos secciones y vuelta global que devuelve la órbita a la entrada.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-7))

La condición $\lambda_s>\lambda_u$ equivale a traza negativa en la silla; aquí la traza es $\mu_c<0$, con $\lambda_u=0{,}657158$ y $\lambda_s=1{,}521703$. La pendiente prevista del período contra $\ln\frac1{\mu_c-\mu}$ es $1/\lambda_u=1{,}5217$.

> **Laboratorio interactivo: La homoclínica: acerca el ciclo a la silla y mira crecer su período sin límite**
>
> Mueve $\mu$, o usa la lupa $\mu=\mu_c-10^{-k}$. Mira el ciclo (verde) pegarse a la silla, el tramo casi quieto en la gráfica de $x$ contra $t$ y el período contra $\ln\frac1{\mu_c-\mu}$. Pasa después a $\mu>\mu_c$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-lab-4

Las cuatro maneras de crear una oscilación se distinguen midiendo dos cosas: amplitud y período cerca del valor crítico.

*Diagrama: **Cómo reconocer una bifurcación que crea ciclos.** Tabla visual: Hopf supercrítica, silla-nodo de ciclos, período infinito y homoclínica, con la forma de su amplitud y de su período.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-8))

## El coeficiente de Lyapunov y cómo se decide el tipo de Hopf

Un sistema real no viene en polares. Sea un punto fijo con valores propios $\pm i\omega$, llevado al origen y escrito, con un cambio lineal de coordenadas, como

$$
\begin{aligned}
x'&=-\omega y+f(x,y),\\
y'&=\omega x+g(x,y),
\end{aligned}\tag{7.5}
$$

con $f$ y $g$ de orden dos o más. La fórmula de Guckenheimer y Holmes da

$$
\begin{aligned}
l={}&\tfrac1{16}\big(f_{xxx}+f_{xyy}\\
&\qquad+g_{xxy}+g_{yyy}\big)\\
&+\tfrac1{16\omega}\big[f_{xy}(f_{xx}+f_{yy})\\
&\qquad-g_{xy}(g_{xx}+g_{yy})\\
&\qquad-f_{xx}g_{xx}+f_{yy}g_{yy}\big],
\end{aligned}\tag{7.6}
$$

con las derivadas evaluadas en el origen.

**Teorema 7.11** (Hopf, caso general). Sea $\mathbf x'=\mathbf f(\mathbf x,\mu)$ plano y suave, con un punto fijo $\mathbf x^*(\mu)$ de valores propios $\alpha(\mu)\pm i\omega(\mu)$. Si $\alpha(\mu_c)=0$, $\omega(\mu_c)\ne0$, $\alpha'(\mu_c)\ne0$ (**transversalidad**, *transversality*) y $l\ne0$, hay una única familia de ciclos que nace de $\mathbf x^*$, del lado donde $\alpha'(\mu_c)(\mu-\mu_c)/l<0$, con radio $\approx\sqrt{-\alpha'(\mu_c)(\mu-\mu_c)/l}$ y período $\to2\pi/|\omega(\mu_c)|$. Son estables si $l<0$ e inestables si $l>0$.

El teorema se enuncia sin demostración (Andronov y colaboradores; Hopf, 1942): la prueba lleva el sistema a [(7.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-forma) con cambios de variables casi iguales a la identidad y controla los términos de orden superior. Sí se puede demostrar de dónde sale la parte cúbica de [(7.6)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-gh).

**Proposición 7.12** (la parte cúbica de l es un promedio). Si $f$ y $g$ son polinomios homogéneos cúbicos, el promedio sobre $\theta$ de la velocidad radial $(xf+yg)/\rho$ es $l\rho^3$, con $l$ dado por [(7.6)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-gh).

**Demostración · [Proposición 7.12](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-promedio).** Con $x=\rho c$, $y=\rho s$ (donde $c=\cos\theta$, $s=\operatorname{sen}\theta$), los términos $\pm\omega$ se cancelan en $\rho'=(xx'+yy')/\rho=(xf+yg)/\rho$. Por Taylor, $f=\tfrac16f_{xxx}x^3+\tfrac12f_{xxy}x^2y+\tfrac12f_{xyy}xy^2+\tfrac16f_{yyy}y^3$, y lo mismo $g$. Los promedios sobre una vuelta son $\langle c^4\rangle=\langle s^4\rangle=\tfrac38$, $\langle c^2s^2\rangle=\tfrac18$ y $\langle c^3s\rangle=\langle cs^3\rangle=0$. Entonces $\langle xf\rangle/\rho^4=\tfrac16\tfrac38f_{xxx}+\tfrac12\tfrac18f_{xyy}=\tfrac1{16}(f_{xxx}+f_{xyy})$, y por simetría $\langle yg\rangle/\rho^4=\tfrac1{16}(g_{xxy}+g_{yyy})$. $\blacksquare$

∎

Los términos cuadráticos promedian cero en primer orden (son potencias impares de seno y coseno), pero actúan en segundo orden: de ahí el corchete dividido por $\omega$.

**Ejemplo 7.13** (el centro dudoso). Con $f=ax(x^2+y^2)$ y $g=ay(x^2+y^2)$ se tiene $f_{xxx}=g_{yyy}=6a$, $f_{xyy}=g_{xxy}=2a$ y no hay términos cuadráticos: $l=16a/16=a$. Coincide con $\rho'=a\rho^3$.

**Ejemplo 7.14** (la Hopf de la homoclínica de la galería). En $\mu=-1$, con $u=x-1$ y $v=y$, queda $u'=v$, $v'=-u-u^2+uv$. Con $X=u$, $Y=-v$ se llega a [(7.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-estandar) con $\omega=1$, $f=0$ y $g=X^2+XY$. Solo quedan $g_{xx}=2$, $g_{xy}=1$: $l=\tfrac1{16}(-g_{xy}g_{xx})=-\tfrac18<0$. La Hopf es **supercrítica**.

**Observación 7.15** (La galería). **La glucólisis de Sel'kov** (entró en el [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)): $x'=-x+ay+x^2y$, $y'=b-ay-x^2y$, con $a=0{,}08$.

Sel'kov oscila para $0{,}346410<b<0{,}848528$. En cada extremo se pone $X=x-x^*$ y se elige $Y$ para que la parte lineal quede en la forma estándar $\begin{pmatrix}0&-\omega\\\omega&0\end{pmatrix}$ de [(7.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-estandar), con $\omega=\sqrt{a+b^2}=0{,}447214$ y $0{,}894427$. Calculando [(7.6)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-gh) con SymPy sale $l=-0{,}825$ y $l=-0{,}206$: las dos Hopf son supercríticas, así que la glucólisis enciende y apaga su ritmo suavemente. El valor de $l$ depende de la escala de las coordenadas; el **signo** no.

Conviene comprobar ese signo con una simulación en $\mu=\mu_c$. Como $\rho'\approx l\rho^3$, $1/\rho^2$ crece a ritmo $-2l$: si la órbita se enrolla hacia dentro, $l<0$. En el centro dudoso con $a=-0{,}5$, desde $\rho=0{,}1$ se llega en $t=50$ a $0{,}081650$, justo lo que predice la fórmula.

*Diagrama: **Decidir el tipo de Hopf.** Punto fijo y jacobiano, traza nula, transversalidad, forma estándar, coeficiente $l$ y comprobación numérica.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-9))

## Oscilaciones químicas: el brusselator y la reacción de Belousov-Zhabotinsky

El mecanismo de la reacción BZ tiene muchas especies. Field, Körös y Noyes lo describieron en 1972, y Field y Noyes lo redujeron en 1974 a tres variables, el **oregonator** (*Oregonator*, de la Universidad de Oregón y «oscilador»). Todavía más simple es un modelo inventado para mostrar que la química puede oscilar, el **brusselator** (de Bruselas y oscilador), del grupo de Ilya Prigogine (Prigogine y Lefever, 1968).

**Observación 7.16** (La galería). **El brusselator** (entra aquí): $x'=a-(b+1)x+x^2y$, $y'=bx-x^2y$, con $a,b>0$; el valor de referencia es $a=1$.

Sale de cuatro pasos, $A\to X$, $B+X\to Y+D$, $2X+Y\to3X$ y $X\to E$, con constantes iguales a $1$ y las concentraciones de $A$ y $B$ (los parámetros $a$ y $b$) mantenidas fijas. El tercer paso es **autocatalítico** (*autocatalytic*): $X$ acelera su propia producción.

**Teorema 7.17** (la Hopf del brusselator). El brusselator tiene un único punto fijo, $(a,\,b/a)$. Es estable si $b<1+a^2$ e inestable si $b>1+a^2$. En $b=1+a^2$ hay una bifurcación de Hopf **supercrítica**, con $\omega=a$ y $l=-(a^2+2)/(8a^2)$.

**Demostración · [Teorema 7.17](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-brus).** *Punto fijo.* Sumando las ecuaciones, $a-x=0$, así que $x=a$, y entonces $b-ay=0$. *Jacobiano.*

$$
J=\begin{pmatrix}b-1&a^2\\-b&-a^2\end{pmatrix},\qquad\tau=b-1-a^2,\quad\Delta=a^2>0.
$$

Luego el punto es estable si $\tau<0$ e inestable si $\tau>0$. En $b=1+a^2$ los valores propios son $\pm ia$, y $\alpha=\tau/2$ tiene $d\alpha/db=\tfrac12\ne0$.

*Forma estándar.* En $b=1+a^2$, con $u=x-a$ y $v=y-b/a$, se tiene $u'=a^2u+a^2v+N$ y $v'=-(1+a^2)u-a^2v-N$, con $N=\frac bau^2+2auv+u^2v$. Sean $X=u$, $Y=-a(u+v)$. Entonces $X'=-aY+N$ e $Y'=-a(u'+v')=au=aX$. Es [(7.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-estandar) con $\omega=a$, $g=0$ y, sustituyendo $v=-Y/a-X$,

$$
f=\Big(\tfrac1a-a\Big)X^2-2XY-X^3-\tfrac1aX^2Y.
$$

*Coeficiente.* $f_{xx}=2(1-a^2)/a$, $f_{xy}=-2$, $f_{yy}=0$, $f_{xxx}=-6$ y $f_{xyy}=0$. En [(7.6)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-gh),

$$
l=-\frac6{16}+\frac{f_{xy}f_{xx}}{16a}=-\frac38-\frac{1-a^2}{4a^2}=-\frac{a^2+2}{8a^2}<0.
$$

Por la [Teorema 7.11](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-hopf), la bifurcación es supercrítica. $\blacksquare$

∎

Para $a=1$: Hopf en $b=2$ y $l=-\tfrac38$. Una simulación en $b=2$ mide $-0{,}365$ desde un radio de $0{,}09$ y se acerca a $-0{,}375$ al reducirlo. Con $\alpha'=\tfrac12$, el radio previsto es $\sqrt{-\alpha'(b-2)/l}=2\sqrt{(b-2)/3}$, la semiamplitud de $x$ cerca de la bifurcación, y el período tiende a $2\pi$. Más lejos el ciclo se deforma: el período es $6{,}322$ con $b=2{,}1$, $6{,}577$ con $2{,}5$ y $7{,}157$ con $b=3$, donde $x$ va de $0{,}3706$ a $3{,}7518$.

El teorema de Hopf solo habla de $b$ cerca de $2$. Poincaré-Bendixson ([cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)) garantiza una órbita periódica para todo $b>1+a^2$.

**Proposición 7.18** (el brusselator oscila para todo b > 1 + a²). Sean $x_0=a/(b+1)$ e $Y_0=b(b+1)/a$. La región $D=\{x\ge x_0,\ 0\le y\le Y_0,\ x+y\le a+Y_0\}$ es compacta y positivamente invariante. Si $b>1+a^2$, contiene una órbita periódica.

**Demostración · [Proposición 7.18](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#sd07-atrapante).** Se mira el campo en cada lado. En $y=0$: $y'=bx>0$. En $x=x_0$: $x'=a-(b+1)x_0+x_0^2y=x_0^2y\ge0$, y donde vale cero ($y=0$) el campo apunta hacia arriba. En $y=Y_0$ con $x_0\le x\le a$: $y'=x(b-xY_0)\le x(b-x_0Y_0)=0$. En el lado oblicuo $x+y=a+Y_0$, con $x\ge a$: $(x+y)'=a-x\le0$. En ningún lado el campo apunta hacia fuera, así que las órbitas no salen de $D$.

El punto fijo está en el interior de $D$ y, si $b>1+a^2$, es un repulsor ($\tau>0$, $\Delta>0$). Se quita un disco pequeño alrededor de él cuyo borde el flujo cruza hacia fuera: queda una región compacta, atrapante y sin puntos fijos, y Poincaré-Bendixson da una órbita periódica. $\blacksquare$

∎

*Diagrama: **La región atrapante del brusselator** con $a=1$, $b=3$: el campo entra por todo el borde y las órbitas caen al ciclo que rodea al repulsor $(1,3)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-diagrama-10))

> **Laboratorio interactivo: El brusselator: mueve las concentraciones y mira aparecer y desaparecer la oscilación química**
>
> Mueve $a$ y $b$. El plano muestra las isóclinas, una órbita y el ciclo; la otra gráfica, $x$ contra $t$ y una franja cuya intensidad sigue a $x$, como el color de la mezcla. La lectura compara la amplitud medida con la de la forma normal. Pon $a=1{,}5$: con la traza de la lectura, predice en qué $b$ se apaga la oscilación al bajar $b$, bájalo hasta que se apague y pulsa «Mostrar el b crítico» para comparar.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#07-lab-5

### Práctica (en la terminal): La amplitud del brusselator contra $\sqrt{b-2}$

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a medir la amplitud de la oscilación para varios $b$ y ver si sigue la ley de la raíz. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `hopf.py` junto a `dinamica.py` y ejecútalo con `python hopf.py`. Tarda unos segundos.

```
"""Hopf en el brusselator: la amplitud de la oscilación contra la raíz de la distancia b - 2.

Uso: python hopf.py   (necesita dinamica.py en la misma carpeta)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt

from dinamica import integrar, retrato, punto_fijo

sys.stdout.reconfigure(encoding="utf-8")

b = np.array([2.005, 2.01, 2.02, 2.04, 2.1, 2.25, 2.5, 3.0])  # a = 1: la bifurcación está en b = 2
mu = b - 2

def campo(z):
    """Brusselator con a = 1; z[0] = x, z[1] = y. Sirve para un valor de b o para todos a la vez."""
    x, y = z
    return np.array([1 - (b + 1) * x + x * x * y, b * x - x * x * y])

# RK4 sobre todos los valores de b a la vez, partiendo ya cerca del ciclo
z = np.array([1 + 2 * np.sqrt(mu / 3), b])
h, T = 0.02, 3000
minimo = np.full(len(b), np.inf)
maximo = np.full(len(b), -np.inf)
for k in range(int(T / h)):
    k1 = campo(z)
    k2 = campo(z + h / 2 * k1)
    k3 = campo(z + h / 2 * k2)
    k4 = campo(z + h * k3)
    z = z + h / 6 * (k1 + 2 * k2 + 2 * k3 + k4)
    if k * h > T - 40:  # los últimos 40 segundos: varios períodos ya asentados
        minimo = np.minimum(minimo, z[0])
        maximo = np.maximum(maximo, z[0])

A = (maximo - minimo) / 2
teoria = 2 * np.sqrt(mu / 3)
print("    b      A medida   2√(μ/3)   A/√μ")
for fila in zip(b, A, teoria, A / np.sqrt(mu)):
    print("{:6.3f}   {:8.5f}   {:8.5f}   {:6.4f}".format(*fila))
cerca = mu <= 0.04
p, c = np.polyfit(np.log(mu[cerca]), np.log(A[cerca]), 1)
print(f"exponente ajustado con μ ≤ 0,04: {p:.3f} (teoría: 0,5)")
print(f"límite de A/√μ según la forma normal: {2 / np.sqrt(3):.4f}")

fig, (izq, der) = plt.subplots(1, 2, figsize=(11, 4.2))
izq.loglog(mu, A, "o", label="medida")
izq.loglog(mu, teoria, "--", label="2√(μ/3)")
izq.set_xlabel("μ = b − 2")
izq.set_ylabel("semiamplitud de x")
izq.legend()

# El retrato de fase para b = 2,5: una órbita desde dentro y otra desde fuera
uno = lambda z: [1 - 3.5 * z[0] + z[0] ** 2 * z[1], 2.5 * z[0] - z[0] ** 2 * z[1]]
p0, valores = punto_fijo(uno, [1.1, 2.4])
retrato(uno, (0, 3.5), (0.5, 5), [(1.05, 2.5), (3, 1)], T=40, ax=der, titulo="b = 2,5: las dos caen al ciclo")
der.plot(*p0, "o", mfc="none", color="tab:red")
t, s = integrar(uno, (3, 1), 100, n=20000)
print(f"b = 2.5: equilibrio ({p0[0]:.4f}, {p0[1]:.4f}), valores propios {valores[0]:.4f} y {valores[1]:.4f}")
print(f"b = 2.5: x entre {s[0][t > 60].min():.4f} y {s[0][t > 60].max():.4f}")
fig.tight_layout()
plt.savefig("hopf.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
    b      A medida   2√(μ/3)   A/√μ
 2.005    0.08183    0.08165   1.1573
 2.010    0.11599    0.11547   1.1599
 2.020    0.16477    0.16330   1.1651
 2.040    0.23512    0.23094   1.1756
 2.100    0.38183    0.36515   1.2075
 2.250    0.64455    0.57735   1.2891
 2.500    1.00918    0.81650   1.4272
 3.000    1.69059    1.15470   1.6906
exponente ajustado con μ ≤ 0,04: 0.505 (teoría: 0,5)
límite de A/√μ según la forma normal: 1.1547
b = 2.5: equilibrio (1.0000, 2.5000), valores propios 0.2500+0.9682j y 0.2500-0.9682j
b = 2.5: x entre 0.4877 y 2.5060
```

**Qué observar:** cerca de $b=2$ la razón $A/\sqrt{\mu}$ se acerca a $2/\sqrt3\approx1{,}1547$ y el exponente ajustado es casi $0{,}5$: es la firma de una Hopf supercrítica. En $b=3$ la amplitud ya es un $46\,\%$ mayor que la prevista: la forma normal es una aproximación local. El programa guarda `hopf.png`.

> **En la práctica.** Para seguir ramas de equilibrios y ciclos al mover un parámetro, y detectar sus bifurcaciones, se usan programas de **continuación numérica** (*numerical continuation*), como AUTO-07p (en Fortran), MatCont (en MATLAB) o PyDSTool (en Python), que señalan los puntos de Hopf y varios calculan el coeficiente de Lyapunov. En aeronáutica interesa saber a qué velocidad empieza el aleteo y si es suave o brusco; en neurociencia, distintos tipos de neurona empiezan a disparar por bifurcaciones distintas, con una frecuencia que arranca en un valor apreciable (Hopf) o casi en cero (período infinito).

## Ejercicios

**Ejercicio 7.1** ★☆☆. En $\rho'=\mu\rho-\rho^3$, $\theta'=1$, con $\mu=0{,}09$, halla el radio del ciclo, su período y el factor por el que se reduce en cada vuelta una pequeña distancia al ciclo.

**Pista.** Linealiza $g(\rho)$ en $\rho^*$: $g'(\rho^*)=-2\mu$.

**Solución.** $\rho^*=\sqrt{0{,}09}=0{,}3$ y $T=2\pi$. Una distancia $\eta$ cumple $\eta'\approx-2\mu\eta$, así que tras una vuelta se multiplica por $e^{-4\pi\mu}=e^{-1{,}131}\approx0{,}3227$.

**Ejercicio 7.2** ★☆☆. En la subcrítica con histéresis, con $\mu=-0{,}2$, ¿a qué estado llega una órbita que parte de $\rho=0{,}5$? ¿Y de $\rho=0{,}6$?

**Pista.** Calcula $\rho_-$ con la fórmula de los radios.

**Solución.** $\sqrt{1+4\mu}=\sqrt{0{,}2}=0{,}4472$, así que $\rho_-=\sqrt{0{,}2764}=0{,}525731$ y $\rho_+=\sqrt{0{,}7236}=0{,}850651$. Desde $0{,}5<\rho_-$ va al origen; desde $0{,}6>\rho_-$ sube al ciclo de radio $0{,}850651$.

**Ejercicio 7.3** ★★☆. Calcula el tipo de Hopf de $x'=y$, $y'=-x+\mu y-x^2y$ en el origen y la amplitud del ciclo para $\mu>0$ pequeño.

**Pista.** En $\mu=0$ usa $X=x$, $Y=-y$ para llegar a la forma estándar.

**Solución.** Con $\tau=\mu$ y $\Delta=1$ hay un par $\pm i$ en $\mu=0$ y $\alpha=\mu/2$. En $\mu=0$, $X'=-Y$ e $Y'=X+x^2y=X-X^2Y$: $f=0$ y $g=-X^2Y$, con $g_{xxy}=-2$ y sin términos cuadráticos. Así $l=-\tfrac18$: supercrítica. Radio $\sqrt{-\alpha'\mu/l}=\sqrt{4\mu}=2\sqrt\mu$. Con $x=\sqrt\mu\,u$ es van der Pol, cuyo ciclo tiene amplitud cercana a $2$.

**Ejercicio 7.4** ★★☆. Demuestra que las Hopf de Sel'kov ocurren donde $b^4-(1-2a)b^2+a(1+a)=0$. Para $a=0{,}06$ hállalas y calcula la frecuencia $\omega=\sqrt{a+b^2}$ y el período $2\pi/\omega$ del ciclo recién nacido en cada una.

**Pista.** El punto fijo es $\big(b,\,b/(a+b^2)\big)$; anula la traza y comprueba el determinante.

**Solución.** La traza en el punto fijo es $-1+2x^*y^*-a-x^{*2}=-1+\frac{2b^2}{a+b^2}-a-b^2$. Igualando a cero y multiplicando por $a+b^2$ sale $b^4-(1-2a)b^2+a(1+a)=0$. El determinante es $a+b^2>0$. Con $a=0{,}06$: $b^2=\tfrac12\big(0{,}88\pm\sqrt{0{,}52}\big)$, es decir $0{,}079445$ y $0{,}800555$, y $b=0{,}281860$ y $0{,}894737$. Las frecuencias son $\omega=\sqrt{0{,}06+b^2}=0{,}373423$ y $0{,}927661$, con períodos $16{,}826$ y $6{,}773$.

**Ejercicio 7.5** ★★☆. ¿Cuánto vale el período de $\theta'=\mu-\operatorname{sen}\theta$ con $\mu=1{,}001$, y qué error relativo tiene la aproximación $\pi\sqrt2/\sqrt{\mu-1}$? Si $\mu-1$ se divide por $100$, ¿qué le pasa al período?

**Pista.** Usa la [(7.3)](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html#eq:sd07-periodo).

**Solución.** $T=2\pi/\sqrt{1{,}001^2-1}=140{,}461$. La aproximación da $140{,}496$: error de $0{,}025\,\%$. Al dividir la distancia por $100$, el período se multiplica aproximadamente por $10$.

**Ejercicio 7.6** ★★☆. Demuestra que en $\rho'=g(\rho)$, $\theta'=1$, un ciclo de radio $\rho^*$ tiene multiplicador $e^{2\pi g'(\rho^*)}$, y que en la silla-nodo de ciclos vale $1$.

**Pista.** La variación $\eta$ respecto del radio $\rho^*$ cumple $\eta'=g'(\rho^*)\eta$.

**Solución.** El retorno a la semirrecta $\theta=0$ es el flujo de $\rho'=g(\rho)$ en tiempo $2\pi$. Su derivada respecto del dato inicial resuelve $\eta'=g'(\rho(t))\eta$, $\eta(0)=1$, y en el punto fijo $\rho(t)\equiv\rho^*$, de modo que $\eta(2\pi)=e^{2\pi g'(\rho^*)}$. En $\mu=-\tfrac14$ la raíz es doble, $g'(\rho^*)=0$, y el multiplicador es $1$: el ciclo atrae por un lado y repele por el otro.

**Ejercicio 7.7** ★★★. En el teorema del período logarítmico supón ahora $\lambda_s<\lambda_u$ (traza positiva en la silla). Muestra que el ciclo existe del lado $\beta<0$, es inestable y su período crece como $\lambda_s^{-1}\ln(1/|\mu-\mu_c|)$.

**Pista.** Ahora $\nu<1$. Busca el punto fijo de $P(u)=\beta+a\delta(u/\delta)^\nu$ y su derivada.

**Solución.** En el modelo sin restos, $P(u)=u$ pide $a\delta(u/\delta)^\nu=u+|\beta|$ cuando $\beta<0$. Como $u=o(u^\nu)$, hay una solución pequeña con $a\delta(u^*/\delta)^\nu\approx|\beta|$, es decir $u^*\approx\delta\big(|\beta|/(a\delta)\big)^{1/\nu}$. Allí $P'(u^*)=a\nu(u^*/\delta)^{\nu-1}\to\infty$: es inestable. El paso por la silla dura $\lambda_u^{-1}\ln(\delta/u^*)=\frac1{\lambda_u\nu}\ln\frac1{|\beta|}+O(1)$, y $\lambda_u\nu=\lambda_s$.

## Con la IA

### Prompt para la IA: Ponme a prueba con bifurcaciones que crean ciclos

```
Descríbeme un experimento o un sistema plano solo por cómo cambian la amplitud y el período de su oscilación al mover un parámetro. Yo diré si es Hopf supercrítica, subcrítica, silla-nodo de ciclos, período infinito u homoclínica, y por qué. Corrígeme y pide la medida que faltaría para distinguir los casos.
```

### Prompt para la IA: Revisa mi cálculo del coeficiente de Lyapunov

```
Te paso un sistema plano, su punto de Hopf y mi cambio de coordenadas. Verifica que el sistema quede en la forma x' = −ωy + f, y' = ωx + g, que ω tenga el signo correcto y que las derivadas estén bien. Señala el primer error sin rehacer todo el cálculo.
```

## La idea clave

Un equilibrio plano puede perder la estabilidad sin desplazarse: dos valores propios complejos cruzan el eje y nace un ciclo, pequeño y estable si $l<0$, o desaparece un ciclo inestable y la órbita salta lejos si $l>0$. Fuera de ese caso, los ciclos nacen y mueren de golpe: en pares, dejando un fantasma lento o chocando con una silla. La amplitud y el período dicen cuál ocurrió. **Las oscilaciones nacen de bifurcaciones: Hopf las crea pequeñas, las globales las crean o destruyen de golpe.**

## Pruébate

### Pruébate

- **¿Qué tienen que hacer los valores propios para que haya una Hopf?**
  Respuesta: Un par complejo $\alpha\pm i\omega$ con $\omega\ne0$ cruza el eje imaginario con velocidad no nula.
- **¿Cómo crecen la amplitud y el período en una Hopf supercrítica?**
  Respuesta: La amplitud como $\sqrt{\mu-\mu_c}$; el período se queda cerca de $2\pi/\omega$.
- **¿Por qué hay histéresis en $\rho'=\mu\rho+\rho^3-\rho^5$?**
  Respuesta: Entre $\mu=-\tfrac14$ y $0$ conviven el origen estable y un ciclo estable, separados por un ciclo inestable.
- **¿Cómo distingues período infinito de homoclínica?**
  Respuesta: El período crece como $1/\sqrt{\mu-\mu_c}$ en la primera y como $\ln(1/\lvert\mu-\mu_c\rvert)$ en la segunda.
- **¿Qué signo tiene $l$ en el brusselator y qué significa?**
  Respuesta: Negativo, $-(a^2+2)/(8a^2)$: el ciclo nace pequeño y estable.
- **¿Puede haber una Hopf sin que el determinante sea positivo?**
  Respuesta: No: con $\Delta\le0$ los valores propios son reales.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ferroína y por qué hace que la reacción BZ pase de rojo a azul?
   Pista: busca «ferroin redox indicator».
2. ¿Cómo se forman las ondas en espiral cuando la reacción BZ se deja en una placa sin agitar?
   Pista: busca «spiral waves reaction-diffusion BZ».
3. ¿Qué es la bifurcación de Bautin, que ocurre cuando $l=0$?
   Pista: busca «generalized Hopf bifurcation Bautin».
4. ¿Qué es la bifurcación de Bogdanov-Takens y cómo reúne una silla-nodo, una Hopf y una homoclínica en un solo punto?
   Pista: busca «Bogdanov-Takens bifurcation unfolding».
5. ¿Qué es la bifurcación de Neimark-Sacker, la «Hopf» de los mapas, y qué curva invariante crea?
   Pista: busca «Neimark-Sacker bifurcation invariant circle».

## Para saber más

### Para saber más

- [Andronov-Hopf bifurcation (Scholarpedia)](http://www.scholarpedia.org/article/Andronov-Hopf_bifurcation) · el teorema, la forma normal y el primer coeficiente de Lyapunov, por Yu. A. Kuznetsov, en inglés
- [Hopf bifurcation](https://en.wikipedia.org/wiki/Hopf_bifurcation) · la definición y ejemplos, en inglés
- [Infinite-period bifurcation](https://en.wikipedia.org/wiki/Infinite-period_bifurcation) · la silla-nodo sobre un círculo invariante, en inglés
- [Belousov-Zhabotinsky reaction (Scholarpedia)](http://www.scholarpedia.org/article/Belousov-Zhabotinsky_reaction) · la historia y la química de la reacción, en inglés
- [Oregonator (Scholarpedia)](http://www.scholarpedia.org/article/Oregonator) · el modelo reducido de Field y Noyes, en inglés
- [Brusselator](https://en.wikipedia.org/wiki/Brusselator) · el modelo y su bifurcación, en inglés
- [AUTO-07p](https://github.com/auto-07p/auto-07p) · el programa de continuación de equilibrios y ciclos
- [PyDSTool](https://pydstool.github.io/PyDSTool/FrontPage.html) · herramientas de sistemas dinámicos en Python, en inglés

---

# Funciones de Lyapunov, conjuntos límite y atractores

*Una canica suelta en un tazón con aceite termina en el fondo, y para saberlo no hace falta resolver ninguna ecuación: basta ver que su altura nunca sube. Este capítulo convierte esa idea en el método más general para probar estabilidad: las funciones de Lyapunov. Demuestra el teorema de Lyapunov, el principio de invariancia de LaSalle y que el conjunto al que tiende una órbita acotada es no vacío, compacto, conexo e invariante. Con ellos define atractor y cuenca de atracción, y enseña a estimar hasta dónde llega una prueba de estabilidad comparándola con la cuenca real.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html.

El material de Matemática está en proceso de curado: puede tener errores.

Suelta una canica de acero en un tazón lleno de aceite. Sin saber nada de la viscosidad ni de la forma exacta del tazón sabes dónde acabará: en el fondo. El argumento no resuelve nada. Dice solo que la **altura** de la canica baja mientras se mueve y que la única posición donde deja de bajar es el fondo. Si el tazón tiene dos hoyos, la canica acabará en uno de los dos, y cuál depende del punto de partida: la cresta que los separa es la divisoria de aguas.

En 1892 Aleksandr Lyapunov convirtió esa idea en teoría (su tesis, *El problema general de la estabilidad del movimiento*). La «altura» es una función $V$ del estado, y si baja a lo largo de las órbitas, el equilibrio es estable. Las **funciones de Lyapunov** funcionan donde la linealización del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html) se queda muda, y dan además una medida de hasta dónde llega la estabilidad. Los retratos usan la leyenda del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): punto estable lleno, inestable hueco, silla hueca con cruz, ciclo estable verde y grueso, variedad estable naranja con guiones. El color nunca va solo. Aquí, $V$ es la función de Lyapunov; en el [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), $V$ era el potencial con $f=-V'$, que es un caso particular.

## Funciones de Lyapunov: estabilidad sin resolver (repaso y continuación de «Ecuaciones diferenciales»)

> **Imagínalo así.** Un termómetro no te dice cuánto vale cada variable de una máquina, pero si la temperatura nunca sube y solo se detiene cuando la máquina está apagada, sabes que la máquina se apagará. Una función de Lyapunov es un termómetro del sistema: un solo número que resume el estado y que solo baja.

Sea $\mathbf x'=\mathbf f(\mathbf x)$ en un abierto $U\subseteq\mathbb R^n$, con $\mathbf f$ de clase $C^1$ y un punto fijo $\mathbf x^*=0$ (se puede trasladar). Se recuerdan dos definiciones de los capítulos 2 y 4. El origen es **estable** (*stable*, en el sentido de Lyapunov) si para todo $\varepsilon>0$ hay $\delta>0$ tal que $|\mathbf x(0)|<\delta$ implica $|\mathbf x(t)|<\varepsilon$ para todo $t\ge0$. Es **asintóticamente estable** (*asymptotically stable*) si además hay un entorno cuyas órbitas tienden a $0$.

**Definición 8.1** (derivada de V a lo largo del flujo). Sea $V:U\to\mathbb R$ de clase $C^1$. Su **derivada a lo largo del flujo** (*orbital derivative*) es

$$
\dot V(\mathbf x)=\nabla V(\mathbf x)\cdot\mathbf f(\mathbf x),\tag{8.1}
$$

y por la regla de la cadena ([cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html)) es la derivada de $V(\mathbf x(t))$ en $t=0$ para la solución que sale de $\mathbf x$. Se calcula **sin resolver la ecuación**. Una función $V$ es **definida positiva** (*positive definite*) si $V(0)=0$ y $V(\mathbf x)>0$ para $\mathbf x\ne0$.

**Teorema 8.2** (de Lyapunov). Sea $V$ de clase $C^1$ y definida positiva en un entorno $U$ del origen. (a) Si $\dot V\le0$ en $U$, el origen es estable. (b) Si $\dot V<0$ en $U\setminus\{0\}$, es asintóticamente estable. (c) Si en (b) $U=\mathbb R^n$ y además $V(\mathbf x)\to\infty$ cuando $|\mathbf x|\to\infty$ (**radialmente no acotada**, *radially unbounded*), toda órbita tiende al origen: es **globalmente** asintóticamente estable.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-lyapunov).** (a) Se fija $\varepsilon>0$ con la bola cerrada $\bar B_\varepsilon\subset U$. La esfera $|\mathbf x|=\varepsilon$ es **compacta** (*compact*: cerrada y acotada, de modo que una función continua alcanza en ella su mínimo) y $V>0$ en ella, así que $m=\min_{|\mathbf x|=\varepsilon}V>0$. Como $V$ es continua y $V(0)=0$, hay $\delta\in(0,\varepsilon)$ con $V<m$ en $B_\delta$. Una órbita que sale de $B_\delta$ cumple $V(\mathbf x(t))\le V(\mathbf x(0))<m$ mientras permanezca en $\bar B_\varepsilon$, porque $V$ no sube. Para llegar a la esfera tendría que tener $V\ge m$. Luego nunca la toca, se queda en $B_\varepsilon$ y existe para todo $t\ge0$.

(b) Con $\varepsilon,\delta$ como antes, sea una órbita que sale de $B_\delta$. $V(\mathbf x(t))$ es decreciente y positiva, así que tiende a un límite $L\ge0$. Si $L>0$, la órbita queda en $K=\{\mathbf x\in\bar B_\varepsilon: L\le V(\mathbf x)\le V(\mathbf x(0))\}$, compacto y sin el origen. Allí $\dot V$ es continua y negativa, luego $\dot V\le-\gamma<0$ para algún $\gamma$, y $V(\mathbf x(t))\le V(\mathbf x(0))-\gamma t\to-\infty$, absurdo. Entonces $L=0$. Dado $\eta>0$, $m_\eta=\min\{V(\mathbf x):\eta\le|\mathbf x|\le\varepsilon\}>0$, y cuando $V(\mathbf x(t))<m_\eta$ se tiene $|\mathbf x(t)|<\eta$. Así $\mathbf x(t)\to0$.

(c) Dado $\mathbf x_0$, el conjunto $\{V\le V(\mathbf x_0)\}$ es cerrado y acotado (por la hipótesis de crecimiento), luego compacto, y contiene a la órbita. Se repite (b) con ese compacto en lugar de $\bar B_\varepsilon$. $\blacksquare$

∎

*Diagrama: **El esquema de la prueba.** Una bola de radio $\varepsilon$, el mínimo $m$ de $V$ en su borde, la región $\{V<m\}$ dentro de ella y una bola más chica de radio $\delta$: lo que arranca en $B_\delta$ no sale de $\{V<m\}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-1))

Un ejemplo donde la linealización no decide. En $x'=y-x^3$, $y'=-x-y^3$ el jacobiano en el origen es $\begin{pmatrix}0&1\\-1&0\end{pmatrix}$, un centro lineal. Con $V=x^2+y^2$,

$$
\dot V=2x(y-x^3)+2y(-x-y^3)=-2x^4-2y^4<0\tag{8.2}
$$

fuera del origen y $V\to\infty$: el origen es globalmente asintóticamente estable. Lo que la linealización llamaba centro, los términos cúbicos lo vuelven sumidero.

*Diagrama: **La órbita solo cruza los anillos hacia dentro.** A la izquierda, las curvas $V=\text{cte}$ del ejemplo y una órbita que parte de $(1{,}2;\,0)$. A la derecha, $V$ contra el tiempo a lo largo de esa órbita: baja siempre.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-2))

Lo que $V$ dice depende solo del signo de $\dot V$, y conviene tenerlo a la vista.

*Diagrama: **Qué se concluye según el signo de $\dot V$.** Estrictamente negativa, estable asintóticamente. Menor o igual que cero, estable (y LaSalle puede dar más). De signo variable, nada con esa $V$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-3))

Dos advertencias. Que una candidata falle no prueba que el equilibrio sea inestable: solo que hay que probar otra (para probar inestabilidad existe el teorema de Chetaev, que se cita en «Para investigar»). Y el recíproco es cierto: si el origen es asintóticamente estable existe una función de Lyapunov (teoremas inversos de Massera y Kurzweil, sin demostración aquí); el difícil de la práctica es **encontrarla**.

## Construir una función de Lyapunov: energía, formas cuadráticas y ensayo

No hay receta general, pero hay tres fuentes de candidatas que cubren casi todo lo que se encuentra.

**La energía o el potencial.** En un sistema mecánico $V$ es la energía total (el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html) la usó como cantidad conservada). En un sistema gradiente $\mathbf x'=-\nabla U(\mathbf x)$, $V=U$ cumple $\dot V=-|\nabla U|^2\le0$, que anula la posibilidad de órbitas cerradas ([cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)). Con rozamiento, la energía deja de ser constante y pasa a ser candidata; lo que dice de ella se verá en la sección siguiente.

**Las formas cuadráticas** (*quadratic forms*: polinomios de segundo grado sin término lineal ni constante, como $x^2+cy^2$ o $1{,}5x^2-xy+y^2$). Si la linealización $\mathbf x'=A\mathbf x$ tiene todos los valores propios con parte real negativa, hay una $V$ cuadrática perfecta.

**Teorema 8.3** (la ecuación de Lyapunov). Si todos los valores propios de $A$ tienen parte real negativa, para toda matriz simétrica definida positiva $Q$ existe una única matriz simétrica definida positiva $P$ con

$$
A^{\mathsf T}P+PA=-Q .\tag{8.3}
$$

Con $V(\mathbf x)=\mathbf x^{\mathsf T}P\mathbf x$ se tiene $\dot V=-\mathbf x^{\mathsf T}Q\mathbf x<0$ para $\mathbf x\ne0$.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-lineal).** Como $\operatorname{Re}\lambda<0$, $\lVert e^{At}\rVert\le Ce^{-\alpha t}$ con $\alpha>0$, y la integral $P=\int_0^\infty e^{A^{\mathsf T}t}Q\,e^{At}\,dt$ converge. Es simétrica. Es definida positiva: $\mathbf x^{\mathsf T}P\mathbf x=\int_0^\infty|Q^{1/2}e^{At}\mathbf x|^2dt$ es positiva si $\mathbf x\ne0$, pues $e^{At}\mathbf x\ne0$ y $Q^{1/2}$ es invertible. Además

$$
A^{\mathsf T}P+PA=\int_0^\infty\frac{d}{dt}\big(e^{A^{\mathsf T}t}Qe^{At}\big)dt=\lim_{T\to\infty}e^{A^{\mathsf T}T}Qe^{AT}-Q=-Q.
$$

Si $\mathbf x'=A\mathbf x$, $\dot V=\mathbf x'^{\mathsf T}P\mathbf x+\mathbf x^{\mathsf T}P\mathbf x'=\mathbf x^{\mathsf T}(A^{\mathsf T}P+PA)\mathbf x=-\mathbf x^{\mathsf T}Q\mathbf x$. La unicidad: si $P_1,P_2$ resuelven la ecuación, $D=P_1-P_2$ cumple $A^{\mathsf T}D+DA=0$, es decir $\frac d{dt}(e^{A^{\mathsf T}t}De^{At})=0$, y al hacer $t\to\infty$ queda $D=0$. $\blacksquare$

∎

Un ejemplo con $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$ (valores propios $-1$ y $-2$) y $Q=I$ da $P=\begin{pmatrix}1{,}25&0{,}25\\0{,}25&0{,}25\end{pmatrix}$, que se comprueba multiplicando. En la práctica $P$ se calcula con un solucionador lineal (`scipy.linalg.solve_continuous_lyapunov`). Y vale **también para el sistema no lineal**: si $\mathbf x'=A\mathbf x+\mathbf g(\mathbf x)$ con $\mathbf g=O(|\mathbf x|^2)$, la misma $V$ cumple $\dot V=-|\mathbf x|^2+2\mathbf x^{\mathsf T}P\mathbf g(\mathbf x)$, y el segundo término es de orden $|\mathbf x|^3$: cerca del origen $\dot V<0$. Es una demostración más corta de que la linealización decide cuando los valores propios tienen parte real negativa, y además da el tamaño de la región (sección 6).

**El ensayo.** Cuando la linealización es dudosa, se propone una $V$ con coeficientes libres, por ejemplo $V=x^2+cy^2$, y se eligen para que los términos mixtos de $\dot V$ no estropeen el signo. Con $x'=-x+y^2$, $y'=-y$ y $V=x^2+y^2$:

$$
\dot V=-2x^2-2y^2(1-x),\tag{8.4}
$$

que es negativa mientras $x<1$. No sirve en todo el plano, pero sí en el disco $\{V<1\}\subset\{|x|<1\}$, la cota fácil. Y se puede afinar: para $x>1$, $\dot V=0$ solo si $y^2=x^2/(x-1)$, es decir $V=x^3/(x-1)$, cuyo mínimo es $27/4$ en $(3/2,\pm3/\sqrt2)$; luego $\dot V<0$ en todo el disco $\{V<27/4\}$ (radio $\approx2{,}598$). La prueba es **local** y dice hasta dónde. El procedimiento completo cabe en un diagrama.

*Diagrama: **Construir una función de Lyapunov.** Linealizar y, si hace falta, resolver la ecuación de Lyapunov; si el sistema es mecánico o gradiente, usar su energía; si no, ensayar con coeficientes libres; calcular $\dot V$ y leer su signo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-4))

> **Laboratorio interactivo: Superficie de Lyapunov: mira la función como un cuenco y las órbitas bajando por él**
>
> Elige un sistema y mueve el peso $c$ de $V=x^2+c\,y^2$. El cuenco es $V$; la línea sobre él es la órbita, y las cruces del suelo marcan donde $\dot V>0$. La lectura dice si la candidata sirve. Con el sistema «cúbico» ya conoces el resultado; en «ensayo» y en «lineal», busca los pesos $c$ que funcionan.
>
> El cuenco es V; la línea sobre él, la órbita. En el suelo, las cruces marcan dónde V̇ > 0: ahí el flujo sube por el cuenco.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-1

> **En la práctica.** Las funciones de Lyapunov son la herramienta con la que se diseñan leyes de control (**funciones de Lyapunov de control**, *control Lyapunov functions*), por ejemplo para que un robot o un dron lleguen a su destino sin resolver su dinámica. La ecuación de Lyapunov es una instrucción de las bibliotecas de control y de álgebra lineal, como `scipy.linalg.solve_continuous_lyapunov`. Y la búsqueda automática de funciones de Lyapunov polinomiales se plantea como un problema de **suma de cuadrados** (*sum of squares*), que resuelven programas como SOSTOOLS.

## El principio de invariancia de LaSalle

> **Imagínalo así.** Una canica con aceite solo pierde energía mientras se mueve. Si en algún punto la energía deja de bajar, la canica no se detiene por eso: sigue su camino, y vuelve a perder energía un instante después, a menos que el camino se quede para siempre en el sitio donde no se pierde. Hay que preguntar no «dónde deja de bajar $V$» sino «dónde puede **quedarse** el sistema sin que $V$ baje».

El teorema de Lyapunov pide $\dot V<0$ en todo punto, y casi nunca se cumple con las energías que aparecen de forma natural: el rozamiento, además, rara vez actúa en todas las direcciones a la vez. El principio de LaSalle (1960; antes, Barbashin y Krasovskii, 1952) rescata esos casos. El laboratorio va primero: **predice antes de mirar**. Hay tres sistemas, cada uno con una $V$; para cada uno, elige dónde se anula $\dot V$ y adónde van las órbitas, y comprueba. Las respuestas aparecen solo después de comprobar.

> **Laboratorio interactivo: LaSalle: encuentra el conjunto donde la derivada se anula y mira a qué converge el sistema**
>
> Mueve la sonda para ver los valores de $V$ y $\dot V$; cada vez que $\dot V\approx0$ queda una marca. Con las marcas, elige tus dos predicciones y pulsa «Comprobar». Después suelta órbitas desde la sonda. El primer sistema es el péndulo con rozamiento $b=0{,}2$: pon la sonda en $(2;0)$ para comparar con el valor de referencia.
>
> Arrastra la sonda (o usa los deslizadores): donde V̇ ≈ 0 deja una marca. Con las marcas, haz tus dos predicciones y compruébalas. Las órbitas se sueltan después.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-2

Un conjunto $M$ es **invariante** (*invariant*) si toda órbita que pasa por él se queda en él, hacia adelante y hacia atrás, y **positivamente invariante** (*positively invariant*) si se queda hacia adelante.

**Teorema 8.4** (principio de invariancia de LaSalle). Sea $\Omega\subset U$ compacto y positivamente invariante, y $V:U\to\mathbb R$ de clase $C^1$ con $\dot V\le0$ en $\Omega$. Sea $E=\{\mathbf x\in\Omega:\dot V(\mathbf x)=0\}$ y $M$ el mayor conjunto invariante contenido en $E$. Entonces toda órbita que sale de $\Omega$ tiende a $M$ cuando $t\to\infty$.

La demostración necesita los conjuntos ω-límite de la sección siguiente y se hace allí. De él sale el criterio que se usa:

**Corolario 8.5** (de Barbashin y Krasovskii). Si $V$ es definida positiva, $\dot V\le0$ en un entorno del origen y el único conjunto invariante contenido en $\{\dot V=0\}$ es $\{0\}$, el origen es asintóticamente estable. Si además $\dot V\le0$ **en todo $\mathbb R^n$** y $V$ es radialmente no acotada, es globalmente asintóticamente estable.

Ahora sí el péndulo.

**Observación 8.6** (La galería). **El péndulo** (entró en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con la energía del [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html)): $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-b\,\omega$, con $b=0{,}2$ y $V=\tfrac12\omega^2+1-\cos\theta$ (se le suma $1$ para que valga $0$ abajo).

Se tiene $\dot V=\omega(-\operatorname{sen}\theta-b\omega)+\operatorname{sen}\theta\,\omega=-b\,\omega^2\le0$. **No es negativa estricta**: se anula en todo el eje $\omega=0$. Pero una órbita que esté en ese eje tiene $\omega'=-\operatorname{sen}\theta$, que solo es cero si $\theta=0$ o $\pm\pi$: salvo en esos puntos sale del eje enseguida. Para $c<2$ el conjunto $\Omega=\{V\le c\}$ (la componente que contiene al origen, dentro de $|\theta|<\pi$) es compacto y positivamente invariante, y el mayor invariante dentro del eje es $M=\{(0,0)\}$. Por LaSalle, **todo lo que arranca con $V<2$ en esa componente cae al origen**. Los otros puntos del eje, $(\pm\pi,0)$, son las sillas y tienen $V=2$: están fuera.

*Diagrama: **LaSalle en el péndulo.** La región $V\le1{,}6$, el eje donde $\dot V=0$ con guiones, y la órbita desde $(2;0)$: cruza el eje sin quedarse y termina en el origen. Desde $(2;0)$ se tiene $V=1{,}416147<2$; en $t=10$ el estado es $(-0{,}523522;\,-0{,}359901)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-5))

Otros dos casos del laboratorio. En $x'=y+x(1-x^2-y^2)$, $y'=-x+y(1-x^2-y^2)$, con $V=(x^2+y^2-1)^2$, se tiene $\dot V=-4(x^2+y^2)(x^2+y^2-1)^2$, que se anula en el origen y en la circunferencia unidad; ambos son invariantes (sobre la circunferencia el estado gira), así que LaSalle solo da $M=\{0\}\cup\{x^2+y^2=1\}$. Falta descartar el origen: el jacobiano ahí tiene valores propios $1\pm i$, de parte real positiva, así que es repulsor y ninguna órbita no nula tiende a él. Y como el ω-límite es **conexo** (*connected*: de una sola pieza; se prueba en la sección siguiente) y $M$ tiene dos piezas separadas, el ω-límite de una órbita no nula es la circunferencia entera. En $x'=-xy^2$, $y'=-yx^2$, con $V=x^2+y^2$, $\dot V=-4x^2y^2$ se anula en los dos ejes, y **cada punto de los ejes es un equilibrio**: $M$ son los ejes enteros y cada órbita termina en un punto distinto (como $x^2-y^2$ es constante, desde $(1{,}3;0{,}8)$ se llega a $(1{,}0247;\,0)$). El principio da el **conjunto**, no el punto.

## Conjuntos ω-límite y α-límite

La demostración de LaSalle pide saber **adónde va** una órbita. Eso es su conjunto límite. El [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html) ya lo definió y probó sus propiedades en el plano; aquí se repite la definición, se agrega el α-límite y se comprueba que nada de aquella prueba dependía de $n=2$.

**Definición 8.7** (conjuntos ω-límite y α-límite). El **conjunto ω-límite** (*ω-limit set*) de $\mathbf x$ es

$$
\omega(\mathbf x)=\{\mathbf y:\ \exists\,t_n\to+\infty\ \text{con}\ \varphi_{t_n}(\mathbf x)\to\mathbf y\}.\tag{8.5}
$$

El **α-límite** (*α-limit set*), $\alpha(\mathbf x)$, es lo mismo con $t_n\to-\infty$: es el ω-límite del sistema con el tiempo invertido.

El ω-límite de un punto que cae a un sumidero es el sumidero; el de una órbita que se enrolla sobre un ciclo es el ciclo. En van der Pol, el origen es repulsor y es el α-límite de todo punto distinto de él que esté dentro del ciclo. Este es el resultado básico.

**Teorema 8.8** (el ω-límite de una órbita acotada). Si $\varphi_t(\mathbf x)$, con $\mathbf x\in\mathbb R^n$, está definida para $t\ge0$ y es acotada, entonces $\omega(\mathbf x)$ es no vacío, compacto, conexo e invariante, y $\operatorname{dist}(\varphi_t(\mathbf x),\omega(\mathbf x))\to0$.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-omega-lema).** Es la prueba del [lema del cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html): usa solo que la semiórbita está en un compacto (aquí, la clausura de una órbita acotada de $\mathbb R^n$) y la continuidad del flujo, nunca que $n=2$; sus pasos (subsucesión convergente, intersección de cerrados, $\varphi_{t_n+s}\mathbf x\to\varphi_s\mathbf p$, valor intermedio) se repiten tal cual. Lo nuevo es el **α-límite**: es el ω-límite del sistema con el tiempo invertido, $\mathbf x'=-\mathbf f(\mathbf x)$, así que tiene las mismas propiedades si la órbita hacia atrás es acotada. $\blacksquare$

∎

Con él se demuestra el principio de la sección anterior.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-lasalle).** Sea $\mathbf x\in\Omega$. La órbita queda en $\Omega$ (positivamente invariante y compacto), luego es acotada. $V(\varphi_t(\mathbf x))$ no crece y está acotada inferiormente en el compacto $\Omega$: tiende a un límite $L$. Si $\mathbf y\in\omega(\mathbf x)$, hay $t_n\to\infty$ con $\varphi_{t_n}(\mathbf x)\to\mathbf y$, así que $V(\mathbf y)=L$: **$V\equiv L$ en $\omega(\mathbf x)$**. Como $\omega(\mathbf x)$ es invariante, para $\mathbf y\in\omega(\mathbf x)$ la órbita $\varphi_s(\mathbf y)$ está en $\omega(\mathbf x)$ y $V(\varphi_s(\mathbf y))=L$ para todo $s$; derivando en $s=0$, $\dot V(\mathbf y)=0$. Entonces $\omega(\mathbf x)\subset E$, es invariante, y por tanto $\omega(\mathbf x)\subset M$. Como la órbita se acerca a $\omega(\mathbf x)$, se acerca a $M$. $\blacksquare$

∎

**Demostración · [Corolario 8.5](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-barbashin).** *Local.* Por la parte (a) del teorema de Lyapunov, con $\varepsilon$, $m=\min_{|\mathbf x|=\varepsilon}V$ y $\delta$ de aquella prueba, el origen es estable. Se toma $c<m$ y $\delta'>0$ con $V<c$ en $B_{\delta'}$. El conjunto $\Omega=\{\mathbf x\in\bar B_\varepsilon:V(\mathbf x)\le c\}$ es compacto y positivamente invariante (una órbita no puede llegar a la esfera, donde $V\ge m>c$) y contiene a $B_{\delta'}$. Por LaSalle, toda órbita de $B_{\delta'}$ tiende al mayor invariante dentro de $\{\dot V=0\}$, que es $\{0\}$. *Global.* Dado $\mathbf x_0$, $\Omega=\{V\le V(\mathbf x_0)\}$ es compacto, pues $V$ es radialmente no acotada, y es positivamente invariante **porque $\dot V\le0$ en todo $\mathbb R^n$**: sin esa hipótesis la órbita podría salir de $\Omega$ por una zona donde $V$ sube. LaSalle da otra vez $\mathbf x(t)\to0$. $\blacksquare$

∎

El laboratorio muestra un conjunto límite como la **cola** de una órbita.

**Observación 8.9** (La galería). **Van der Pol** (entró en el [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)): $x'=y$, $y'=\mu(1-x^2)y-x$, con $\mu=1$; el ciclo tiene amplitud $2{,}0086$ y período $6{,}663287$.

**Observación 8.10** (La galería). **Conejos y ovejas** (entraron en el [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)): $x'=x(3-x-2y)$, $y'=y(2-x-y)$.

Para que haya un ejemplo con un conjunto límite que no sea un punto ni un ciclo, se usa un doble pozo con un rozamiento que depende de la energía (no es una pieza de la galería, es de este capítulo): $x'=y$, $y'=x-x^3-yE$, con $E=\tfrac12y^2-\tfrac12x^2+\tfrac14x^4$. En $E=0$ están las dos órbitas homoclínicas $x=\pm\sqrt2\operatorname{sech}t$ de la silla del origen (cap. 5), que forman una figura de ocho. A lo largo del flujo, $E'=-y^2E$: **la energía se acerca a cero por ambos lados**. Una órbita que parte fuera del ocho ($E>0$) tiene $E\downarrow L\ge0$; si fuera $L>0$, el ω-límite estaría en $\{y\equiv0\}$ con $E=L$ y sería invariante, es decir, un equilibrio, pero los equilibrios tienen $E\in\{0,-\tfrac14\}$. Así que $L=0$ y su ω-límite está en el ocho. Como $E=0$ es invariante, una órbita con $E>0$ nunca entra en las lazadas (donde $E<0$) ni toca el ocho; además no tiende a la silla, porque la variedad estable de la silla está contenida en el propio ocho. Cruza $x=0$ con $y=\pm\sqrt{2E}\ne0$, hacia la derecha si $y>0$ y hacia la izquierda si $y<0$, y para volver a cruzar da la vuelta por fuera de una lazada: rodea las dos. Por eso su ω-límite no es una sola lazada y resulta **la figura de ocho completa**, con la silla incluida. Desde dentro de una lazada ($E<0$) la energía sube a cero, la órbita no sale de ella y el ω-límite es **solo esa lazada** (más la silla). En $t=400$ la cola de la órbita desde $(1{,}6;0)$ cubre $x\in[-1{,}4142;1{,}4142]$ y $E<10^{-8}$, cero salvo el error numérico del paso.

*Diagrama: **Tres conjuntos ω-límite.** Un sumidero, un ciclo y la figura de ocho con su silla.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-6))

> **Laboratorio interactivo: El ω-límite: sigue una órbita mucho tiempo y mira qué conjunto termina dibujando**
>
> Elige un sistema, toca el plano para poner el punto inicial y sube el tiempo $T$. El trazo grueso es el último cuarto del recorrido: su «cola», que se parece cada vez más al ω-límite. Prueba el sentido «atrás», que muestra el α-límite o te avisa si la órbita se escapa. Con «figura de ocho», compara una órbita de afuera con una de adentro de la lazada.
>
> Trazo fino: todo el recorrido. Trazo grueso: solo el último cuarto (la «cola»). Sube T y mira qué dibuja la cola. Toca el plano para elegir el punto inicial.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-3

Para una órbita **no acotada** el teorema no promete nada, y el ω-límite puede ser vacío: en $x'=x$ la solución $x=e^t$ se va a infinito sin acumularse. En el plano, el teorema de Poincaré-Bendixson del [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html) dice que un ω-límite compacto sin equilibrios es un ciclo, y que si los tiene es un equilibrio o una cadena de conexiones entre equilibrios, como el ocho. En $\mathbb R^3$ puede ser algo mucho más complejo, el atractor extraño de los [caps. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) y [12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html).

## Atractores y cuencas de atracción

Los ω-límites dicen adónde va **una** órbita. Un **atractor** es un conjunto al que van **todas** las de un entorno.

**Definición 8.11** (atractor). Un conjunto cerrado $A$ es un **atractor** (*attractor*) si cumple: (1) es **invariante**; (2) es **atrayente** (*attracting*): hay un abierto $U\supset A$ tal que $\operatorname{dist}(\varphi_t(\mathbf x),A)\to0$ para todo $\mathbf x\in U$; (3) es **minimal**: ningún subconjunto propio cerrado cumple (1) y (2). La **cuenca de atracción** (*basin of attraction*) de $A$ es

$$
B(A)=\{\mathbf x:\ \operatorname{dist}(\varphi_t(\mathbf x),A)\to0\ \text{cuando}\ t\to\infty\}.\tag{8.6}
$$

(La condición de minimalidad evita que un atractor «arrastre» conjuntos de más. Existen otras definiciones, como la de Milnor de 1985, que piden menos; quedan para «Para investigar».)

Un atractor puede ser de varios tipos, con la dimensión que sube: un punto, un ciclo, un toro (cap. 13) o un conjunto de dimensión fraccionaria (caps. 11 y 12). La palabra «atractor» abarca todos.

*Diagrama: **Cuatro tipos de atractor.** Punto fijo, ciclo límite, toro y atractor extraño (el de Lorenz, proyectado).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-7))

Una condición inicial puede estar en la cuenca de uno de **varios** atractores. Ahí aparece una **frontera** (*boundary*: los puntos pegados a la cuenca y a la vez a su exterior, de modo que cerca de ellos hay órbitas con destinos distintos), que no es un atractor ni un detalle: es lo que decide el destino.

**Teorema 8.12** (la cuenca de un equilibrio asintóticamente estable). La cuenca $B$ de un equilibrio asintóticamente estable es abierta, invariante, conexa, y su frontera es invariante.

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-cuenca).** Sea $B_r$ una bola abierta alrededor del equilibrio contenida en $B$ (existe por definición de asintóticamente estable). *Invariante:* el flujo manda órbitas en órbitas y $\operatorname{dist}\to0$ no cambia al correr el tiempo. *Abierta:* si $\mathbf x\in B$, hay $T$ con $\varphi_T(\mathbf x)\in B_r$; por continuidad de $\varphi_T$ hay un entorno $N$ de $\mathbf x$ con $\varphi_T(N)\subset B_r\subset B$, y por la invariancia $N\subset B$. *Conexa:* cada $\mathbf x\in B$ está unido a $B_r$ por el arco $\{\varphi_t(\mathbf x):0\le t\le T\}$, así que $B$ es la unión de $B_r$ (conexa) con arcos que la tocan. *Frontera:* cada $\varphi_t$ es un homeomorfismo (donde está definido) que manda $B$ en $B$, así que manda también su frontera $\partial B$ en sí misma. $\blacksquare$

∎

**La competencia entre especies.** Con los conejos y las ovejas, el cuadrante tiene dos atractores, $(3,0)$ y $(0,2)$. La silla $(1,1)$ tiene valores propios $-1\pm\sqrt2$ y su variedad estable (el vector $(1;1/\sqrt2)$) es la frontera: a un lado ganan los conejos y al otro las ovejas, y **no hay coexistencia estable**. Desde $(0{,}5;0{,}5)$, $(1{,}5;1)$ y $(0{,}5;0{,}3)$ ganan los conejos; desde $(1;1{,}5)$ y $(0{,}3;0{,}5)$, las ovejas. En la ventana $[0;3{,}5]\times[0;3]$, los conejos ganan desde el $47{,}65\,\%$ de las condiciones iniciales.

*Diagrama: **Las dos cuencas de conejos y ovejas.** Los puntos azules terminan en $(3,0)$ y los naranjas en $(0,2)$; la frontera, con guiones, es la variedad estable de la silla.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-8))

**Observación 8.13** (La galería). **El doble pozo** (entró en el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html), sin rozamiento): $x'=y$, $y'=x-x^3-by$, con $b=0{,}25$. Con rozamiento deja de tener centros y tiene **dos atractores**.

Con $b=0{,}25$ los puntos $(\pm1,0)$ son focos estables, con valores propios $-0{,}125\pm1{,}408678\,i$, y el origen es una silla con $0{,}882782$ y $-1{,}132782$. Por simetría, cada atractor tiene la mitad de las condiciones iniciales. Pero la frontera no es una recta: es la variedad estable de la silla, y como el rozamiento es débil, esa curva da muchas vueltas antes de salir. Las dos cuencas se enrollan **una dentro de la otra** en espiral. Un punto cerca de la frontera, un poco a un lado o al otro, termina en atractores distintos: el destino es **sensible** a la condición inicial, y esa sensibilidad sin caos es una advertencia.

*Diagrama: **Las cuencas del doble pozo con rozamiento.** Los atractores $A=(-1,0)$ y $B=(1,0)$, la silla del origen y su variedad estable, que forma la frontera.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-9))

> **Laboratorio interactivo: Cuencas de atracción: colorea cada condición inicial según el atractor al que llega**
>
> Elige el sistema y toca el plano para soltar una órbita desde ese punto. Cada color es el destino de los puntos de esa zona, con la letra del atractor. En el doble pozo y en el péndulo, mueve el rozamiento $b$ y suelta el deslizador: el dibujo se recalcula. ¿Qué pasa con la frontera al bajar $b$?
>
> Cada color es un destino; la letra del círculo lo identifica. Toca el plano para soltar una órbita. Al mover b, el dibujo se recalcula cuando sueltas el deslizador.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-4

Con la sensibilidad cerca de la frontera, un cálculo numérico de una cuenca tiene sentido solo con paso y tolerancia pequeños. Si hay forzamiento periódico (péndulo forzado, cap. 12), las fronteras pueden volverse **fractales**: entonces ningún aumento de precisión resuelve de qué lado queda un punto.

### Práctica (en la terminal): Colorear la cuenca de atracción de un sistema con dos atractores

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a integrar una malla de condiciones iniciales y colorear cada una según el atractor al que llega. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `cuencas.py` junto a `dinamica.py` y ejecútalo con `python cuencas.py`. Tarda unos segundos: integra 40 000 condiciones iniciales por sistema con Runge-Kutta de cuarto orden, todas a la vez.

```
"""Cuencas de atracción: se integra una malla de condiciones iniciales y se colorea según el atractor al que llega cada una.

Uso: python cuencas.py   (necesita dinamica.py en la misma carpeta)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt

from dinamica import punto_fijo

sys.stdout.reconfigure(encoding="utf-8")

def doble_pozo(z, b=0.25):
    """Doble pozo con rozamiento; z[0] = x, z[1] = y. Sirve para toda una malla a la vez."""
    return np.array([z[1], z[0] - z[0] ** 3 - b * z[1]])

def conejos_ovejas(z):
    return np.array([z[0] * (3 - z[0] - 2 * z[1]), z[1] * (2 - z[0] - z[1])])

def cuenca(f, xlim, ylim, n, atractores, h=0.1, T=60):
    """Malla n x n de condiciones iniciales, RK4 de todas a la vez; devuelve el índice del atractor más cercano al final."""
    gx, gy = np.meshgrid(np.linspace(*xlim, n), np.linspace(*ylim, n))
    z = np.array([gx.ravel(), gy.ravel()])
    for _ in range(int(T / h)):
        k1 = f(z)
        k2 = f(z + h / 2 * k1)
        k3 = f(z + h / 2 * k2)
        k4 = f(z + h * k3)
        z = z + h / 6 * (k1 + 2 * k2 + 2 * k3 + k4)
    d = np.array([np.hypot(z[0] - a[0], z[1] - a[1]) for a in atractores])
    return d.argmin(axis=0).reshape(n, n), d.min(axis=0).reshape(n, n)

fig, ejes = plt.subplots(1, 2, figsize=(11, 4.6))

# 1. Doble pozo con rozamiento b = 0,25: los dos atractores son (-1, 0) y (1, 0)
for x0 in ([-1.0, 0.0], [1.0, 0.0]):
    p, val = punto_fijo(doble_pozo, [x0[0] + 0.2, 0.1])
    print(f"atractor ({p[0]:.4f}, {p[1]:.4f}), valores propios {val[0]:.4f} y {val[1]:.4f}")
atr = [(-1, 0), (1, 0)]
k, lejos = cuenca(doble_pozo, (-2.5, 2.5), (-2.5, 2.5), 200, atr)
print("doble pozo: llega a A =", f"{100 * (k == 0).mean():.2f} %", "y a B =", f"{100 * (k == 1).mean():.2f} %", "(todos llegaron:", bool((lejos < 0.05).all()), ")")
ejes[0].imshow(k, origin="lower", extent=(-2.5, 2.5, -2.5, 2.5), cmap="coolwarm", alpha=0.6)
for a, nombre in zip(atr, "AB"):
    ejes[0].plot(*a, "ko")
    ejes[0].annotate(nombre, a, textcoords="offset points", xytext=(6, 6))
ejes[0].plot(0, 0, "kx")
ejes[0].set_title("doble pozo, b = 0,25")

# 2. Conejos y ovejas: ganan los conejos en (3, 0) o las ovejas en (0, 2)
atr2 = [(3, 0), (0, 2)]
k2, lejos2 = cuenca(conejos_ovejas, (0, 3.5), (0, 3), 200, atr2)
print("conejos y ovejas: ganan los conejos en", f"{100 * (k2 == 0).mean():.2f} %", "y las ovejas en", f"{100 * (k2 == 1).mean():.2f} %", "(ventana [0; 3,5] x [0; 3])")
for p in ((0.5, 0.5), (1.5, 1.0), (1.0, 1.5)):
    i = int(round(p[1] / 3 * 199)); j = int(round(p[0] / 3.5 * 199))
    print(f"  desde {p}: gana", ["conejos", "ovejas"][k2[i, j]])
ejes[1].imshow(k2, origin="lower", extent=(0, 3.5, 0, 3), cmap="coolwarm", alpha=0.6, aspect="auto")
for a in atr2:
    ejes[1].plot(*a, "ko")
ejes[1].plot(1, 1, "kx")
ejes[1].set_title("conejos y ovejas")
for e in ejes:
    e.set_xlabel("x")
    e.set_ylabel("y")
fig.tight_layout()
plt.savefig("cuencas.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
atractor (-1.0000, -0.0000), valores propios -0.1250+1.4087j y -0.1250-1.4087j
atractor (1.0000, -0.0000), valores propios -0.1250+1.4087j y -0.1250-1.4087j
doble pozo: llega a A = 50.00 % y a B = 50.00 % (todos llegaron: True )
conejos y ovejas: ganan los conejos en 47.65 % y las ovejas en 52.35 % (ventana [0; 3,5] x [0; 3])
  desde (0.5, 0.5): gana conejos
  desde (1.5, 1.0): gana conejos
  desde (1.0, 1.5): gana ovejas
```

**Qué observar:** los valores propios coinciden con los de la teoría ($-0{,}125\pm1{,}4087\,i$) y el reparto del doble pozo es exactamente $50\,\%$ por simetría. En la figura, las franjas del doble pozo se enroscan una dentro de la otra, y la de conejos y ovejas tiene una frontera casi recta que pasa por la silla $(1,1)$. Cambia `b=0.25` por `b=0.1` y compara cuántas veces se enrolla la frontera. Con un rozamiento tan débil la energía tarda más en gastarse: con `T=60` casi ninguna condición inicial llega aún al atractor (el programa lo avisa con `todos llegaron: False`), así que sube también `T=150` en `cuenca`. Tarda unos 15 segundos en esta máquina; con `n=400`, más de un minuto. El programa guarda `cuencas.png`.

## Estimar la cuenca: hasta dónde llega la estabilidad

Saber que un equilibrio es asintóticamente estable no dice **desde dónde** se llega a él. Una función de Lyapunov da una respuesta por dentro.

**Teorema 8.14** (una cuenca probada). Sea $V$ de clase $C^1$, definida positiva, y $c>0$ tal que el conjunto $\Omega_c=\{V\le c\}$ (su componente conexa que contiene al origen) es compacto, está en el dominio de $V$ y $\dot V<0$ en $\Omega_c\setminus\{0\}$. Entonces $\Omega_c$ está contenido en la cuenca del origen.

**Demostración · [Teorema 8.14](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-estimar).** $\Omega_c$ es positivamente invariante: en el borde, $V=c$ y $V$ no sube, así que una órbita que sale de él no puede pasar a $V>c$. Para $\mathbf x\in\Omega_c$, $V(\varphi_t(\mathbf x))$ decrece a un límite $L$. Si $L>0$, la órbita queda en el compacto $\{L\le V\le c\}\cap\Omega_c$, que no contiene al origen, donde $\dot V\le-\gamma<0$; el argumento de la parte (b) del teorema de Lyapunov lleva a una contradicción. Entonces $L=0$ y $\varphi_t(\mathbf x)\to0$. $\blacksquare$

∎

El mejor nivel es el mayor $c$ para el que se cumple: el **primero** que toca la curva $\{\dot V=0\}$. Se prueba con el sistema de este capítulo que más duele.

**Observación 8.15** (La galería). **Van der Pol invertido en el tiempo** (van der Pol con $\mu=1$, [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)): $x'=-y$, $y'=x-(1-x^2)y$. Al invertir el tiempo, el origen pasa de repulsor a **foco estable**, y el ciclo límite, de estable a **inestable**.

Con $A=\begin{pmatrix}0&-1\\1&-1\end{pmatrix}$ y $Q=I$, la ecuación de Lyapunov da $P=\begin{pmatrix}1{,}5&-0{,}5\\-0{,}5&1\end{pmatrix}$, es decir $V=1{,}5x^2-xy+y^2$, y a lo largo del flujo no lineal

$$
\dot V=-x^2-y^2-x^3y+2x^2y^2 .\tag{8.7}
$$

Cerca del origen domina $-x^2-y^2$, pero lejos pesan los términos de grado cuatro. El laboratorio dibuja la elipse $V=c$ y marca los puntos de su interior con $\dot V\ge0$. **Sube $c$ hasta que la elipse deje de servir**; la respuesta aparece en la lectura.

> **Laboratorio interactivo: Agranda la cuenca probada: sube el nivel c de V hasta que V̇ deja de ser negativa y compara con la cuenca real**
>
> Mueve $c$ y mira la elipse $V=c$ crecer. Los puntos naranjas son los de su interior donde $\dot V\ge0$. La lectura dice si el teorema permite concluir algo. Toca el plano para probar órbitas: algunas escapan, otras llegan al origen incluso desde fuera de la elipse. Al final, pulsa «Mostrar la cuenca real».
>
> Sube c. La elipse V = c sirve como prueba solo mientras V̇ < 0 en todo su interior (salvo el origen). ¿Hasta dónde llega? Toca el plano para probar órbitas.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-5

El mayor nivel está en $c^*=2{,}304478$. Para hallarlo, sobre el rayo $(x,y)=\rho(\cos a,\operatorname{sen}a)$,

$$
\dot V=-\rho^2+\rho^4\cos^2a\,\operatorname{sen}a\,(2\operatorname{sen}a-\cos a),
$$

que se anula en $\rho^2=1/\big(\cos^2a\operatorname{sen}a(2\operatorname{sen}a-\cos a)\big)$ si el denominador es positivo; en ese punto $V=\rho^2\,V(\cos a,\operatorname{sen}a)$, y $c^*$ es el **mínimo** de ese valor sobre los ángulos. Se alcanza en $a=2{,}421736$, en los puntos $\pm(-0{,}855920;\,0{,}750483)$. Con $c<c^*$ la prueba funciona; con $c$ apenas mayor (lo comprueba el laboratorio entre $2{,}30$ y $2{,}31$) hay puntos con $\dot V>0$ dentro. Y el botón del laboratorio revela quién pone el límite real: el ciclo inestable de van der Pol, que marca el borde de la cuenca del origen.

La cuenca real es **el interior del ciclo límite** (van der Pol, amplitud $2{,}0086$, $|y|\le2{,}6784$), de área $13{,}7222$. La elipse $V<c^*$ tiene área $\pi c^*/\sqrt{\det P}=6{,}4754$: el $47{,}2\,\%$. Es un resultado honesto. La prueba es correcta, pero conservadora, porque $V$ es la mejor cuadrática para el sistema **linealizado**, no la mejor para el no lineal. Una $V$ de grado mayor (se busca con suma de cuadrados, ver «En la práctica») llega más lejos, y nunca más allá del ciclo, que es el borde real.

*Diagrama: **Cuenca probada contra cuenca real.** La elipse $V=2{,}3045$ toca la curva $\dot V=0$ en dos puntos opuestos; el ciclo inestable de guiones es la frontera real.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-10))

Un caso extremo es el de $x'=-x+y^2$, $y'=-y$ de la sección 2: la prueba con $V=x^2+y^2$ cubre a lo sumo el disco $\{V<27/4\}$ (radio $\approx2{,}6$), pero ese sistema se resuelve a mano y su cuenca real es el plano entero (ejercicio 7). La estimación puede ser mala; lo que **no** puede ser es falsa.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Para $x'=-x(x^2+y^2)$, $y'=-y(x^2+y^2)$, ¿qué dice la linealización del origen? Prueba con $V=x^2+y^2$ que es asintóticamente estable.

**Pista.** El jacobiano en el origen es la matriz nula. Calcula $\dot V$.

**Solución.** La linealización es $\mathbf x'=0$: todos los valores propios son cero y no decide. Con $V=x^2+y^2$, $\dot V=2x\,x'+2y\,y'=-2(x^2+y^2)^2<0$ fuera del origen, y $V\to\infty$: es globalmente asintóticamente estable (teorema de Lyapunov, parte c).

**Ejercicio 8.2** ★☆☆. Comprueba que $P=\begin{pmatrix}1{,}25&0{,}25\\0{,}25&0{,}25\end{pmatrix}$ resuelve $A^{\mathsf T}P+PA=-I$ para $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$ y que es definida positiva.

**Pista.** Multiplica $A^{\mathsf T}P$ y suma su traspuesta. Para ser definida positiva, mira el $1{,}25$ y el determinante.

**Solución.** $A^{\mathsf T}P=\begin{pmatrix}-0{,}5&-0{,}5\\0{,}5&-0{,}5\end{pmatrix}$ y $PA=(A^{\mathsf T}P)^{\mathsf T}$, así que la suma es $\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$. Es definida positiva porque $1{,}25>0$ y $\det P=1{,}25\cdot0{,}25-0{,}0625=0{,}25>0$.

**Ejercicio 8.3** ★★☆. Para $x'=-x+4y$, $y'=-y$ y $V=x^2+c\,y^2$, demuestra que $V$ es función de Lyapunov estricta si y solo si $c>4$.

**Pista.** Calcula $\dot V$ como forma cuadrática $(x,y)M(x,y)^{\mathsf T}$ y usa el criterio de las formas cuadráticas definidas ([álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html)).

**Solución.** $\dot V=2x(-x+4y)+2cy(-y)=-2x^2+8xy-2cy^2$, con matriz $M=\begin{pmatrix}-2&4\\4&-2c\end{pmatrix}$. Es definida negativa si y solo si $-2<0$ y $\det M=4c-16>0$, es decir, $c>4$. Si $0<c<4$, $\det M<0$ y $\dot V$ toma valores positivos en alguna dirección. Si $c=4$, $\dot V=-2(x-2y)^2\le0$ se anula en toda la recta $x=2y$: $V$ sirve para estabilidad, pero no es estricta.

**Ejercicio 8.4** ★★☆. Para $x'=-2y-x^3$, $y'=x-y^3$ y $V=x^2+c\,y^2$, halla $c$ para que $\dot V$ sea definida negativa y concluye.

**Pista.** Calcula $\dot V$ y elige $c$ para que se cancele el término en $xy$.

**Solución.** $\dot V=2x(-2y-x^3)+2cy(x-y^3)=-2x^4-2c\,y^4+(2c-4)xy$. Con $c=2$ el término mixto desaparece: $\dot V=-2x^4-4y^4<0$ fuera del origen. $V\to\infty$, así que el origen es globalmente asintóticamente estable. Con otro $c$, el término $(2c-4)xy$ domina cerca del origen y cambia de signo.

**Ejercicio 8.5** ★★☆. Para $x'=y$, $y'=-x-y^3$, usa $V=x^2+y^2$ y el principio de LaSalle para probar que el origen es globalmente asintóticamente estable.

**Pista.** $\dot V$ no es negativa estricta. Halla $\{\dot V=0\}$ y el mayor invariante dentro.

**Solución.** $\dot V=2xy+2y(-x-y^3)=-2y^4\le0$, que se anula en el eje $y=0$. Una órbita que se queda en $y=0$ para siempre tiene $y'\equiv0$, pero $y'=-x$, luego $x\equiv0$. El único invariante en $\{\dot V=0\}$ es el origen. Como $V$ es radialmente no acotada, el corolario de Barbashin y Krasovskii da estabilidad asintótica global.

**Ejercicio 8.6** ★☆☆. Da un ejemplo de órbita con $\omega(\mathbf x)=\varnothing$ y explica qué hipótesis del teorema del ω-límite falla.

**Pista.** Una ecuación en la recta, $x'=x$.

**Solución.** En $x'=x$ la solución $x=e^t$ crece sin cota; ninguna subsucesión $e^{t_n}$ converge, así que $\omega=\varnothing$. Falla que la órbita sea **acotada**, hipótesis de la no vacuidad.

**Ejercicio 8.7** ★★★. Resuelve $x'=-x+y^2$, $y'=-y$ y deduce que la cuenca de su origen es todo $\mathbb R^2$. Compara con la región probada con $V=x^2+y^2$ (el disco $\{V<1\}$ de la cota fácil, y la mejor, $\{V<27/4\}$).

**Pista.** Resuelve primero $y$, y luego la ecuación lineal de $x$ con ese $y$.

**Solución.** $y=y_0e^{-t}$. Entonces $x'+x=y_0^2e^{-2t}$, con solución $x=(x_0+y_0^2)e^{-t}-y_0^2e^{-2t}$. Ambas tienden a $0$ para todo dato inicial: la cuenca es $\mathbb R^2$. La prueba con $V=x^2+y^2$ solo garantiza el disco $\{V<27/4\}$, de radio $\approx2{,}598$ (el mínimo de $x^3/(x-1)$, donde $\dot V$ se anula por primera vez, está en $(3/2,\pm3/\sqrt2)$). Una estimación correcta, pero lejos de lo real; el disco unidad $\{V<1\}$ es solo la cota fácil.

**Ejercicio 8.8** ★★☆. Comprueba que el punto $(-0{,}855920;\,0{,}750483)$ cumple $\dot V\approx0$ en el van der Pol invertido y calcula $V$ ahí.

**Pista.** Usa $\dot V=-x^2-y^2-x^3y+2x^2y^2$ y $V=1{,}5x^2-xy+y^2$.

**Solución.** Con $x^2=0{,}732599$, $y^2=0{,}563225$, $x^3y=-0{,}470587$, $2x^2y^2=0{,}825238$: $\dot V=-0{,}732599-0{,}563225+0{,}470587+0{,}825238\approx-5\cdot10^{-7}\approx0$ (redondeo del punto). Y con $-xy=0{,}642353$, $V=1{,}5\cdot0{,}732599+0{,}642353+0{,}563225=2{,}304477$, que es $c^*$ salvo el redondeo.

## Con la IA

### Prompt para la IA: Ponme a prueba con funciones de Lyapunov

```
Dame un sistema plano con un equilibrio dudoso y una candidata $V$. Yo calculo $\dot V$ y digo si prueba estabilidad, estabilidad asintótica o nada, y si hace falta LaSalle. Corrígeme y, si la candidata falla, sugiere cómo cambiarla sin darme la respuesta de golpe.
```

### Prompt para la IA: Revisa mi estimación de la cuenca

```
Te paso un sistema, una función $V$ y un nivel $c$ con el que dije que $\{V\le c\}$ está en la cuenca. Comprueba si $\dot V<0$ en todo el conjunto (no solo en el borde), si el conjunto es compacto y si olvidé el origen. Si hay un error, muéstrame un punto concreto donde falla.
```

## La idea clave

Una función $V$ que no sube a lo largo de las órbitas funciona como una altura: si baja siempre, el equilibrio es estable y atrae; si se queda quieta en una curva, LaSalle pregunta qué puede quedarse allí para siempre. Todo lo que una órbita acotada deja ver en el infinito es su ω-límite, y el conjunto que atrae a todo un entorno es un atractor, con su cuenca. **Una función de Lyapunov prueba la estabilidad sin conocer las soluciones.**

## Pruébate

### Pruébate

- **¿Qué debe cumplir $V$ para el teorema de Lyapunov?**
  Respuesta: Ser $C^1$, definida positiva en un entorno del equilibrio y tener $\dot V\le0$ (estable) o $\dot V<0$ fuera del equilibrio (asintóticamente estable).
- **¿Cómo se calcula $\dot V$ sin resolver la ecuación?**
  Respuesta: Como $\nabla V\cdot\mathbf f$, por la regla de la cadena.
- **¿Qué aporta LaSalle cuando $\dot V$ solo es $\le0$?**
  Respuesta: Que las órbitas tienden al mayor conjunto invariante dentro de $\{\dot V=0\}$.
- **¿Qué propiedades tiene el ω-límite de una órbita acotada?**
  Respuesta: No vacío, compacto, conexo e invariante, y la órbita se le acerca.
- **¿Qué es la cuenca de atracción y qué forma su frontera?**
  Respuesta: Los puntos que terminan en el atractor; si hay sillas, su frontera es la variedad estable de la silla.
- **Si una elipse $V\le c$ prueba estabilidad, ¿es la cuenca real?**
  Respuesta: No: es una parte; la cuenca real puede ser mucho mayor (aquí el $47\,\%$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Chetaev para probar que un equilibrio es inestable?
   Pista: busca «Chetaev instability theorem».
2. ¿Cómo se construye la función de Lyapunov que garantizan los teoremas inversos (Massera, Kurzweil) a partir de las soluciones, y qué tan regular resulta?
   Pista: busca «converse Lyapunov theorem construction».
3. ¿En qué se diferencian el atractor de Milnor y un conjunto atrayente minimal?
   Pista: busca «Milnor attractor definition».
4. ¿Cómo se buscan funciones de Lyapunov con programación de sumas de cuadrados?
   Pista: busca «sum of squares Lyapunov function region of attraction».
5. ¿Cómo se mide la dimensión de una frontera de cuenca (el exponente de incertidumbre) y qué son las cuencas de Wada, con tres o más atractores?
   Pista: busca «basin boundary uncertainty exponent» y «Wada basins».

## Para saber más

### Para saber más

- [Lyapunov function](https://en.wikipedia.org/wiki/Lyapunov_function) · la definición y los teoremas, en inglés
- [LaSalle's invariance principle](https://en.wikipedia.org/wiki/LaSalle%27s_invariance_principle) · el enunciado y sus consecuencias, en inglés
- [Limit set](https://en.wikipedia.org/wiki/Limit_set) · conjuntos ω-límite y α-límite, en inglés
- [Attractor](https://en.wikipedia.org/wiki/Attractor) · tipos de atractores, en inglés
- [Basin of attraction (Scholarpedia)](http://www.scholarpedia.org/article/Basin_of_attraction) · las cuencas y sus fronteras, en inglés
- [Control-Lyapunov function](https://en.wikipedia.org/wiki/Control-Lyapunov_function) · cómo se usan en control, en inglés
- [SOSTOOLS](https://github.com/oxfordcontrol/SOSTOOLS) · programa para buscar funciones de Lyapunov con sumas de cuadrados

---

# Mapas unidimensionales: la telaraña, el mapa logístico y la duplicación de período

*Un insecto que vive una temporada y deja huevos para la siguiente: cada año la población depende solo de la del año anterior. Una regla de una línea, con un solo parámetro, basta para que esa población se estabilice, oscile entre dos valores, entre cuatro, entre ocho, y por fin deje de repetirse. Este capítulo estudia los mapas de la recta: la estabilidad de un punto fijo por la derivada, el diagrama de telaraña, el mapa logístico de May, los ciclos y la cascada de duplicación de período, el diagrama de órbitas con sus ventanas de orden y las constantes universales de Feigenbaum. Demuestra el criterio del multiplicador y que el ciclo de período 2 es estable exactamente para 3 < r < 1 + √6, y mide en Python la primera constante de Feigenbaum.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html.

El material de Matemática está en proceso de curado: puede tener errores.

Hay insectos que viven una sola temporada: los adultos ponen huevos, mueren, y los huevos eclosionan al año siguiente. Un biólogo que cuenta la población una vez por año no ve ninguna curva continua, sino una **lista** de números $x_0,x_1,x_2,\dots$ en la que cada uno sale del anterior. Si hay pocos individuos, la población crece; si hay demasiados, la comida falta y cae. La regla más sencilla con esas dos tendencias es la **parábola** $x_{n+1}=r\,x_n(1-x_n)$, con $x_n$ la población como fracción del máximo posible y $r$ la tasa de reproducción.

En 1976, el biólogo Robert May publicó en *Nature* que esa regla, que cabe en una línea, produce comportamientos de una variedad que nadie esperaba, y recomendó llevar esas ideas a la enseñanza elemental del cálculo. Es la pieza de la galería que el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html) presentó y que el [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html) usará para definir el caos. Este capítulo la estudia con cuidado, de abajo hacia arriba: primero la estabilidad de un punto fijo, después la telaraña, el mapa logístico, los ciclos, y por último el orden que esconde su ruta al desorden.

Los puntos fijos estables se dibujan llenos y los inestables huecos, como en la leyenda del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): el color nunca va solo.

## Mapas: puntos fijos y estabilidad por la derivada

> **Imagínalo así.** Una calculadora con la tecla «ANS» (*answer*, «respuesta») repite una operación sobre su propio resultado. Si escribes 1 y pulsas «coseno» una y otra vez (en radianes), el visor se acerca a 0,739085 y se queda: ese número es lo que sale igual que entra. Un **mapa** es esa tecla; un **punto fijo**, el número que no cambia.

Un **mapa** (*map*) en un intervalo $I\subset\mathbb R$ es una función $f:I\to I$. Su **órbita** (*orbit*) desde $x_0$ es la sucesión $x_{n+1}=f(x_n)$, y $f^n$ es la **iterada** (*iterate*), la composición de $f$ consigo misma $n$ veces (no la potencia: $f^2(x)=f(f(x))$). Un **punto fijo** (*fixed point*) cumple $f(x^*)=x^*$. Se vio en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html) que, si una órbita converge y $f$ es continua, el límite es un punto fijo. Falta saber cuándo converge de verdad y qué tan rápido.

**Observación 9.1** (La galería). **El logístico discreto** $x_{n+1}=r\,x_n(1-x_n)$ (se presentó en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html); se estudia aquí y vuelve en los caps. [10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html) y [14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)). No confundas esta $r$ con la del logístico continuo $x'=rx(1-x/K)$: allí $r$ es una tasa instantánea y no hay saltos; aquí es el factor de una generación a la siguiente.

La estabilidad de un punto fijo la decide la **pendiente** de $f$ ahí. Cerca de $x^*$, $f(x)\approx x^*+f'(x^*)(x-x^*)$: la distancia a $x^*$ se multiplica, en cada paso, por $f'(x^*)$. Es la linealización del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html), ahora en un mapa.

**Teorema 9.2** (estabilidad de un punto fijo por la derivada). Sea $f$ de clase $C^1$ y $f(x^*)=x^*$. (a) Si $\lvert f'(x^*)\rvert<1$, existen $\delta>0$ y $k<1$ tales que toda órbita que parte a menos de $\delta$ de $x^*$ cumple $\lvert x_n-x^*\rvert\le k^n\lvert x_0-x^*\rvert\to0$: el punto es **estable** (*asymptotically stable*, un **atractor**, *attractor*). (b) Si $\lvert f'(x^*)\rvert>1$, existen $\delta>0$ y $k>1$ tales que toda órbita con $x_0\ne x^*$ sale del intervalo de radio $\delta$ alrededor de $x^*$: el punto es **inestable** (un **repulsor**, *repeller*).

**Demostración · [Teorema 9.2](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-estab).** (a) Por continuidad de $f'$ se puede tomar $k$ con $\lvert f'(x^*)\rvert<k<1$ y $\delta$ con $\lvert f'\rvert\le k$ en $J=(x^*-\delta,x^*+\delta)$. Si $x\in J$, el teorema del valor medio da $f(x)-x^*=f(x)-f(x^*)=f'(\xi)(x-x^*)$ con $\xi\in J$, de modo que $\lvert f(x)-x^*\rvert\le k\lvert x-x^*\rvert$. Así $f(x)\in J$ y, por inducción, $\lvert x_n-x^*\rvert\le k^n\lvert x_0-x^*\rvert$.

(b) Ahora $\lvert f'\rvert\ge k>1$ en $J$ y, igual que antes, $\lvert f(x)-x^*\rvert\ge k\lvert x-x^*\rvert$ para $x\in J$. Si la órbita se quedara en $J$ para siempre, $\lvert x_n-x^*\rvert\ge k^n\lvert x_0-x^*\rvert\to\infty$, lo que contradice que esté en $J$. $\blacksquare$

∎

El número $f'(x^*)$ se llama **multiplicador** (*multiplier*) del punto fijo. Si vale $\pm1$ el teorema no decide: $f(x)=x+x^3$ tiene $f'(0)=1$ y repele; $f(x)=x-x^3$ tiene $f'(0)=1$ y atrae; $f(x)=x+x^2$ atrae por un lado y repele por el otro. Con signo positivo las órbitas se acercan (o se alejan) de un lado solo; con signo negativo, **saltan** de un lado al otro de $x^*$. Un flujo en la recta no puede hacerlo, como se demostró en el [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html); un mapa decreciente, sí.

**Proposición 9.3** (un mapa creciente no oscila). Si $f$ es creciente en $I$ y $f(I)\subset I$, toda órbita en $I$ es monótona y no hay ciclos de período mayor que 1.

**Demostración · [Proposición 9.3](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-monotona).** Si $x_1\ge x_0$, aplicar $f$ conserva el orden: $x_2=f(x_1)\ge f(x_0)=x_1$, y por inducción $x_{n+1}\ge x_n$ para todo $n$. Si $x_1\le x_0$, la sucesión es no creciente. Un ciclo volvería a $x_0$ tras una sucesión monótona, que solo puede ser constante. $\blacksquare$

∎

Por eso el flujo $\varphi_t$ de una ecuación en la recta, que es un mapa creciente para cada $t$, nunca oscila. Las oscilaciones de los mapas necesitan una pendiente **negativa**.

## El diagrama de telaraña

La órbita $x_0,x_1,x_2,\dots$ se ve mejor si se dibuja junto con la gráfica de $f$. El **diagrama de telaraña** (*cobweb plot*) se construye con la gráfica $y=f(x)$ y la diagonal $y=x$:

1. Desde $(x_0,0)$ sube verticalmente hasta la curva, al punto $(x_0,f(x_0))=(x_0,x_1)$.
2. Desde ahí, ve en horizontal hasta la diagonal, al punto $(x_1,x_1)$. La diagonal «copia» la salida a la entrada.
3. Repite: sube hasta la curva, cruza hasta la diagonal.

Los puntos fijos son donde la curva corta la diagonal, y la forma de la escalera dice qué hacen las órbitas cerca de ellos.

*Diagrama: **Tres telarañas.** Con pendiente $0<f'<1$ la escalera sube hasta el punto fijo sin cruzarlo ($r=1{,}8$); con $-1<f'<0$ gira en espiral hacia él ($r=2{,}8$); con $f'<-1$ gira alejándose y se cierra en un rectángulo ($r=3{,}2$).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-1))

Hay cuatro casos, que son la lectura geométrica de la [Teorema 9.2](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-estab). Con $0<f'(x^*)<1$, la escalera converge sin cruzar el punto. Con $-1<f'(x^*)<0$, las visitas se alternan a ambos lados y la espiral se cierra. Con $f'(x^*)>1$ la escalera se aleja y con $f'(x^*)<-1$ la espiral se abre. En el tercer panel de la figura la espiral no se va al infinito: se cierra en un rectángulo, un **ciclo de período 2**, del que se hablará en breve.

> **Laboratorio interactivo: Telaraña: mueve el parámetro y el punto inicial y mira la convergencia, los ciclos y el caos**
>
> Elige $r$ y $x_0$ (también tocando la gráfica de arriba) y mira cómo se construye la telaraña y la órbita contra el número de paso. «Solo los últimos pasos» descarta los primeros 500 y deja ver el comportamiento a la larga; la lectura dice si se estabiliza en un punto o en un ciclo. Arranca en $r=3{,}2$ y $x_0=0{,}2$ (da el ciclo $0{,}513045$ y $0{,}799455$) y prueba $r=2{,}8$ (punto fijo $0{,}642857$), $r=3{,}5$ y $r=3{,}9$.
>
> Toca la gráfica de arriba para elegir x₀. Punto fijo lleno: atrae; hueco: repele.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-lab-1

## El mapa logístico de May

El mapa logístico viene de pedirle a la población dos cosas. Mientras es pequeña, cada individuo se reproduce por un factor $r$; cuando se acerca al máximo, el factor se reduce en la fracción $1-x$. Con eso, $f(x)=rx(1-x)$, una parábola con máximo en $x=\tfrac12$ y valor $f(\tfrac12)=\tfrac r4$. Otra manera de entenderlo: es el análogo discreto de la ecuación logística (Verhulst, 1838) que se vio en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), pero con una diferencia que lo cambia todo, como se verá.

**Proposición 9.4** (por qué $0\le r\le4$). Si $0\le r\le4$, $f$ envía $[0,1]$ en $[0,1]$. Si $r>4$, hay puntos de $[0,1]$ cuya órbita sale del intervalo y tiende a $-\infty$.

**Demostración · [Proposición 9.4](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-invariancia).** En $[0,1]$, $f\ge0$ y su máximo es $f(\tfrac12)=\tfrac r4\le1$. Si $r>4$, $f(\tfrac12)>1$; para $y>1$, $f(y)=ry(1-y)<0$. Y para $y<0$, $\lvert f(y)\rvert=r\lvert y\rvert(1+\lvert y\rvert)>\lvert y\rvert$ porque $r>1$: la órbita se aleja de cero cada vez más rápido. $\blacksquare$

∎

*Diagrama: **La parábola y el cuadrado unidad.** Para $r\le4$ el máximo $r/4$ queda dentro del cuadrado; para $r=4{,}4$ lo sobrepasa y las órbitas cercanas a $x=\tfrac12$ escapan.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-2))

Desde ahora, $0<r\le4$ y $x\in[0,1]$. Los puntos fijos salen de $rx(1-x)=x$: son $x=0$ y $x^*=1-\tfrac1r$ (en $[0,1]$ si $r\ge1$). La derivada es $f'(x)=r(1-2x)$, de modo que $f'(0)=r$ y $f'(x^*)=2-r$.

**Teorema 9.5** (los puntos fijos del logístico). (a) Si $0<r\le1$, todo $x_0\in[0,1]$ tiene órbita que tiende a $0$. (b) Si $1<r<3$, el punto $0$ es inestable y $x^*=1-\tfrac1r$ es estable: $\lvert f'(x^*)\rvert=\lvert2-r\rvert<1$. (c) En $r=1$ los dos puntos fijos se cruzan e intercambian estabilidad (**bifurcación transcrítica**, *transcritical bifurcation*, [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html)). (d) En $r=3$, $f'(x^*)=-1$ y para $r>3$ es inestable, con $f'(x^*)<-1$.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-logistico).** (a) Como $1-x\le1$, $x_{n+1}\le r\,x_n$, y $x_n\le r^nx_0$, que tiende a $0$ si $r<1$. Si $r=1$, $x_{n+1}=x_n(1-x_n)\le x_n$: la sucesión es decreciente y acotada, converge, y su límite es un punto fijo (cap. 1) en $[0,x_0]$, es decir, $0$. (b), (c) y (d) son el [Teorema 9.2](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-estab) con $f'(0)=r$ y $f'(x^*)=2-r$: para $r<1$ el origen atrae, para $r>1$ repele, y $x^*$ atrae cuando $-1<2-r<1$, es decir, $1<r<3$. $\blacksquare$

∎

Con $r=2{,}8$ el punto fijo es $x^*=0{,}642857$ y el multiplicador $-0{,}8$: partiendo de $0{,}2$, la órbita es $0{,}448$, $0{,}6924$, $0{,}5963$, $0{,}674$, $0{,}6152$, $0{,}6628$, …, alternando alrededor del punto y acercándose despacio. Con $r=2{,}5$, el multiplicador $-0{,}5$ lo hace más rápido.

¿Y para $r>3$? El punto fijo repele, pero la órbita no puede escapar de $[0,1]$. ¿Dónde va? La figura muestra lo que ocurre en los cuatro valores que se estudiarán, y los siguientes apartados explican cada uno.

*Diagrama: **Los puntos fijos contra $r$.** El origen es estable hasta $r=1$; $x^*=1-1/r$ es estable de $r=1$ a $r=3$. En $r=3$ el punto fijo se vuelve inestable y de él nacen dos ramas, los dos puntos de un ciclo estable de período 2.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-3))

*Diagrama: **Cuatro regímenes del logístico, desde $x_0=0{,}2$.** En $r=2{,}8$ un valor; en $3{,}2$ alterna entre dos; en $3{,}5$ se repite cada cuatro pasos; en $3{,}9$ no se repite.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-4))

Con $r=3{,}2$ la órbita termina alternando entre $0{,}513045$ y $0{,}799455$; con $r=3{,}5$, entre cuatro valores ($0{,}382820$, $0{,}500884$, $0{,}826941$ y $0{,}874997$); con $r=3{,}9$ no se repite nunca. Al subir $r$, el orden se va perdiendo hasta que la órbita deja de repetirse. A ese régimen se le llama **caos** (*chaos*); el [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html) dice con precisión qué significa y cómo se mide, y aquí basta con reconocerlo.

Antes de explicar los ciclos, un experimento. Los ciclos de período 2 y 4 aparecieron solos en la figura; ¿hay otros, por ejemplo de período 3? Un ciclo de período 3 repite tres valores distintos, $x_1\to x_2\to x_3$ y vuelta a $x_1$, así que sus puntos cumplen $f^3(x)=x$ sin ser puntos fijos: son cruces de la gráfica de $f^3$ con la diagonal, aparte de los de $f$.

> **Laboratorio interactivo: Ciclos de período 3: busca la ventana y mira nacer el ciclo de golpe**
>
> Mueve $r$ entre $3{,}6$ y $4$ y mira la gráfica de $f^3$ contra la diagonal. Los cruces nuevos (aparte de $0$ y de $1-1/r$) son puntos de período 3. ¿Para qué valor de $r$ aparece el primero? Usa los botones de paso fino, la lupa en el centro y, cuando creas haber llegado, pulsa «Aquí nace el ciclo»: te dice si estás en el primer valor.
>
> Cada cruce de la curva con la diagonal es un punto con f³(x) = x. Los dos puntos fijos de f siempre están.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-lab-2

## Ciclos y la cascada de duplicación de período

Cuando el punto fijo repele, la órbita puede quedar atrapada en un **ciclo** (*cycle*) o **órbita periódica** (*periodic orbit*).

**Definición 9.6** (ciclo de período $p$). Un punto $x_1$ es **periódico de período $p$** si $f^p(x_1)=x_1$ y $f^k(x_1)\ne x_1$ para $0<k<p$. Su **ciclo** es el conjunto $\{x_1,\dots,x_p\}$ con $x_{i+1}=f(x_i)$ y $x_{p+1}=x_1$.

Un ciclo de período $p$ de $f$ es un conjunto de $p$ puntos fijos de $f^p$. Por eso la estabilidad de un ciclo se reduce al teorema de la sección anterior, aplicado a $g=f^p$.

**Teorema 9.7** (el multiplicador de un ciclo). Sea $\{x_1,\dots,x_p\}$ un ciclo de $f$ de clase $C^1$. Su **multiplicador** es $\lambda=(f^p)'(x_1)=f'(x_1)\,f'(x_2)\cdots f'(x_p)$, el mismo número si se parte de cualquier punto del ciclo. Si $\lvert\lambda\rvert<1$, todo punto cercano al ciclo tiende a él; si $\lvert\lambda\rvert>1$, las órbitas cercanas se alejan.

**Demostración · [Teorema 9.7](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-multiplicador).** Por la regla de la cadena,

$$
\begin{aligned}
(f^p)'(x_1)&=f'\bigl(f^{p-1}(x_1)\bigr)\cdots f'\bigl(f(x_1)\bigr)\,f'(x_1)\\
&=f'(x_p)\cdots f'(x_2)\,f'(x_1).
\end{aligned}
$$

Como el producto recorre todo el ciclo, cambiar el punto de partida solo reordena los factores. Cada $x_i$ es punto fijo de $g=f^p$ con $g'(x_i)=\lambda$, y el [Teorema 9.2](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-estab) da estabilidad si $\lvert\lambda\rvert<1$ e inestabilidad si $\lvert\lambda\rvert>1$ para $g$. Para los demás puntos del ciclo, $f^j$ es continua y $f^j(x_i)=x_{i+j}$ (índices módulo $p$): si $g^n(x_0)\to x_1$, entonces $f^j\bigl(g^n(x_0)\bigr)\to x_{1+j}$, de modo que la órbita entera se acerca al ciclo. $\blacksquare$

∎

El procedimiento completo es un diagrama de flujo.

*Diagrama: **Cómo estudiar un ciclo de un mapa.** Se resuelve $f^p(x)=x$, se descartan los puntos de período menor, se calcula el multiplicador y se decide con su valor absoluto. En $\lvert\lambda\rvert=1$ la derivada no alcanza.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-6))

Si un punto del ciclo es $x=\tfrac12$, entonces $f'=0$ y el multiplicador es $0$: el ciclo es **superestable** (*superstable*), el que se achica más rápido. Es el truco para calcular: los valores de $r$ con un ciclo superestable, $R_0=2,\ R_1=1+\sqrt5,\dots$, se hallan resolviendo $f^{2^n}(\tfrac12)=\tfrac12$. Para $R_0$: $f(\tfrac12)=\tfrac r4=\tfrac12$ da $r=2$. Para $R_1$: $f^2(\tfrac12)=\tfrac12$ se reduce a $r^3-4r^2+8=0=(r-2)(r^2-2r-4)$, y la raíz buscada es $1+\sqrt5=3{,}236068$.

Ahora, el ciclo de período 2 del logístico, completo.

**Teorema 9.8** (el ciclo de período 2 del logístico). Para $r>3$, el logístico tiene un único ciclo de período 2, $\{x_-,x_+\}$ con

$$
x_\pm=\frac{r+1\pm\sqrt{(r-3)(r+1)}}{2r},\tag{9.1}
$$

y su multiplicador es $\lambda=4+2r-r^2$. Es hiperbólicamente estable ($\lvert\lambda\rvert<1$) si y solo si $3<r<1+\sqrt6$; en los extremos $\lambda=\pm1$ y el criterio de la derivada no decide. Para $r\le3$ no hay ciclo de período 2.

**Demostración · [Teorema 9.8](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-ciclo2).** Un cálculo directo (se puede comprobar con `sympy`) da la factorización

$$
\begin{aligned}
f^2(x)-x={}&-x\,\bigl(rx-(r-1)\bigr)\\
&\cdot\bigl(r^2x^2-r(r+1)x+(r+1)\bigr).
\end{aligned}
$$

Los dos primeros factores son los puntos fijos $0$ y $x^*=1-\tfrac1r$. Los puntos de período 2 son, pues, las raíces del cuadrático, cuyo discriminante es $r^2(r+1)(r-3)$: hay raíces reales si y solo si $r\ge3$. Para $r=3$ la raíz doble es $x^*=\tfrac23$ (se evalúa el cuadrático en $x^*$ y da $3-r$), de modo que no hay ciclo; para $r>3$ el cuadrático no se anula en $x^*$ y sus dos raíces, dadas por [(9.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#eq:sd09-ciclo2), son puntos fijos de $f^2$ que no lo son de $f$.

Por las relaciones de Vieta, $x_-+x_+=\tfrac{r+1}r$ y $x_-x_+=\tfrac{r+1}{r^2}$. Entonces

$$
\begin{aligned}
\lambda&=r^2(1-2x_-)(1-2x_+)\\
&=r^2\bigl(1-2(x_-+x_+)+4x_-x_+\bigr)\\
&=r^2-2r(r+1)+4(r+1)=-r^2+2r+4.
\end{aligned}
$$

Ahora, $\lvert\lambda\rvert<1$ equivale a $\lambda<1$ y $\lambda>-1$. La primera: $4+2r-r^2<1\iff r^2-2r-3>0\iff r>3$. La segunda: $4+2r-r^2>-1\iff r^2-2r-5<0\iff r<1+\sqrt6$. $\blacksquare$

∎

Con $r=3{,}2$, $\lambda=0{,}16$ y los puntos son $0{,}513045$ y $0{,}799455$. En $r=3$ pasan dos cosas a la vez: el multiplicador del punto fijo es $-1$ y el del ciclo, $+1$. Es una **bifurcación de duplicación de período** o **flip** (*period-doubling bifurcation*): un punto fijo estable se vuelve inestable y de él nacen los dos puntos de un ciclo estable de período doble. Es la horquilla (*pitchfork*) del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html), pero en $f^2$, y por eso en el diagrama aparecen dos ramas.

*Diagrama: **El ciclo de período 2 es un punto fijo de $f^2$.** Con $r=2{,}8$, $f^2$ corta la diagonal en $0$ y $x^*$. Con $r=3{,}2$ aparecen dos cruces nuevos de pendiente $0{,}16$, los dos puntos del ciclo; el punto fijo ya no atrae.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-5))

> **Laboratorio interactivo: La pendiente de $f^n$: el punto fijo de $f^2$ y de $f^3$ y su multiplicador**
>
> Elige $f$, $f^2$ o $f^3$ y un valor de $r$, y toca un cruce con la diagonal. La recta es la tangente: su pendiente es el multiplicador, y es verde si atrae y naranja con guiones si repele. La lectura da el producto de las derivadas en los puntos del ciclo. Con $f^2$ y $r=3{,}2$, mira los dos cruces nuevos; después sube $r$ pasando por $1+\sqrt6$ y mira cuándo la pendiente cruza $-1$.
>
> Toca cerca de un cruce para elegirlo. La recta verde o roja es la tangente: su pendiente es el multiplicador.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-lab-3

¿Qué pasa en $r=1+\sqrt6=3{,}449490$? El multiplicador del ciclo de 2 llega a $-1$ y repite el truco: el ciclo se hace inestable y de él nace un ciclo estable de período 4. Después, uno de 8, de 16… Cada ciclo de período $2^n$ nace de uno de período $2^{n-1}$ cuando su multiplicador pasa por $-1$. Los valores de $r$ donde ocurre se llaman $r_1=3,\ r_2=1+\sqrt6,\ r_3,\dots$, y se acumulan a un valor límite $r_\infty\approx3{,}5699$. Es la **cascada de duplicación de período** (*period-doubling cascade*).

Hay un dato más del logístico: en cada valor de $r$ hay a lo sumo un ciclo estable, y atrae al punto crítico $x=\tfrac12$ (un resultado de David Singer, 1978, que usa la **derivada de Schwarz**, *Schwarzian derivative*; se enuncia aquí sin demostrar). Por eso la órbita de $\tfrac12$ basta para saber qué ve el experimento.

## El diagrama de órbitas y las ventanas periódicas

¿Cómo se ve todo el abanico de comportamientos de una vez? Con el **diagrama de órbitas** (*orbit diagram*), que a veces se llama diagrama de bifurcación del mapa:

1. Para cada $r$ de una malla fina entre $2{,}8$ y $4$, parte de $x_0=\tfrac12$ y descarta los primeros 1000 pasos (el **transitorio**, *transient*).
2. Dibuja en vertical los siguientes 200 valores $x_n$ en la columna de ese $r$.

Cada columna es lo que el experimento vería a la larga.

*Diagrama: **El diagrama de órbitas, de $r=2{,}8$ a $4$.** Un valor hasta $r=3$; dos hasta $1+\sqrt6$; cuatro, ocho… hasta $r_\infty\approx3{,}5699$. Después, una nube de valores, con franjas blancas de orden: las ventanas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-7))

Se leen tres cosas. Primero, el árbol de la cascada, en que cada rama se parte en dos. Segundo, pasado $r_\infty$, una nube: los valores no se repiten y llenan **bandas**, que se juntan al subir $r$ hasta cubrir todo $[0,1]$ en $r=4$. Tercero, dentro de la nube hay **ventanas** (*windows*) donde el orden vuelve de golpe: unas pocas líneas finas, que a su vez repiten la cascada en pequeño. Hay una ventana de período 3, otra de período 5, y muchas más. La nube y las ventanas conviven a todas las escalas: se demostró que el conjunto de $r$ con comportamiento caótico tiene medida positiva (Jakobson, 1981) y que los parámetros con ciclo estable son un conjunto abierto y denso (Graczyk y Świątek; Lyubich, 1997).

> **Laboratorio interactivo: Diagrama de órbitas: barre $r$ en el mapa logístico y mira la cascada y las ventanas**
>
> El diagrama se pinta por tramos. Mueve el cursor sobre $r$ (o toca el diagrama) y la lectura da el período a la larga y los valores del ciclo. «Acercar en el cursor» reduce el ancho a un tercio y ajusta la altura; «La cascada» muestra de $3{,}4$ a $3{,}6$. Encuentra las ventanas dentro de la nube y mira cuál es el período en cada una.
>
> Toca el diagrama para poner el cursor. «Acercar» reduce el ancho de r a un tercio y ajusta la altura a lo que se ve.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-lab-4

La ventana de período 5 va de $r=3{,}7382$ a $3{,}7411$, y allí el ciclo estable tiene cinco puntos. Ahora, la ventana de período 3, que el laboratorio del apartado sobre el mapa logístico buscaba. Es la más ancha y la que más sorprende, porque nace **de golpe**: sin ciclo en $r=3{,}8$, seis puntos nuevos en $r=3{,}83$.

**Proposición 9.9** (el ciclo de período 3 nace en $r=1+\sqrt8$). Para $0<r<1+\sqrt8=3{,}828427$, $f^3(x)=x$ solo tiene las soluciones $0$ y $1-\tfrac1r$: no hay ciclo de período 3. Para $r>1+\sqrt8$ hay seis soluciones más, que forman dos ciclos de período 3; justo después de $1+\sqrt8$ uno es estable y el otro inestable (más adelante el estable se duplica, y para $r$ grandes ambos son inestables). En $r=1+\sqrt8$ chocan de a pares: es una **silla-nodo** (*saddle-node*) de $f^3$.

**Demostración · [Proposición 9.9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-periodo3).** Con `sympy`, $f^3(x)-x=-x\,(rx-r+1)\,S_r(x)$, con $S_r$ un polinomio de grado 6 en $x$, de coeficiente principal $r^6\ne0$ y $S_r(0)=r^2+r+1\ne0$. El número de raíces reales distintas de $S_r$ solo cambia cuando dos raíces se juntan, es decir, cuando se anula su discriminante, que es

$$
r^{30}\,(r^2-5r+7)^2\,(r^2-2r-7)^3\,(r^2+r+1)^2.
$$

Para $r>0$, $r^2-5r+7$ (discriminante $-3$) y $r^2+r+1$ no se anulan, y $r^2-2r-7=0$ solo en $r=1+\sqrt8$. Luego el número de raíces reales es constante en $(0,1+\sqrt8)$ y en $(1+\sqrt8,\infty)$. En $r=3$ hay $0$ y en $r=4$ hay $6$, todas en $[0,1]$. Ninguna es punto fijo (una raíz de $S_r$ en $x^*$ exigiría $(f^3)'(x^*)=(2-r)^3=1$, es decir, $r=1$). Si $f^3(x)=x$, también $f^3(f(x))=f(x)$: las seis raíces se reparten en órbitas de tres puntos, o sea, en dos ciclos.

En $r=1$ no hay nada que decidir: $x^*=0$ y $S_1(0)=3\ne0$, así que $0$ no es raíz de $S_1$. En $r_c=1+\sqrt8$ las raíces complejas llegan al eje real de a pares: el exponente $3$ del discriminante lo sugiere, y se comprueba con `sympy` que $S_{r_c}=c\,Q(x)^2$, con $c=1593+1100\sqrt2$ y $Q$ una cúbica mónica de raíces simples (aprox. $0{,}1599$, $0{,}5144$ y $0{,}9563$): tres raíces dobles exactas. De modo que $h(x)=f^3(x)-x$ tiene una raíz doble $x_1$: $h'(x_1)=0$, es decir, $(f^3)'(x_1)=1$. Para $r$ un poco mayor, las dos raíces vecinas son simples y $h$ cambia de signo en ambas en sentido contrario, de modo que $(f^3)'-1$ tiene signos opuestos en ellas: una pendiente mayor que 1 (ciclo inestable) y otra menor que 1 y cercana a 1 (ciclo estable). Las dos raíces vecinas pertenecen a ciclos distintos, porque sus multiplicadores son distintos (uno mayor que 1 y otro menor), y un mismo ciclo tiene un solo multiplicador. $\blacksquare$

∎

*Diagrama: **El nacimiento del ciclo de 3.** Ampliación de $f^3$ cerca de $x=0{,}956$. Sin cruces en $r=3{,}80$; un contacto doble en $r=1+\sqrt8$; en $r=3{,}84$, un punto estable y otro inestable. Lo mismo ocurre cerca de $0{,}160$ y $0{,}514$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-8))

Es la misma silla-nodo del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html), con una consecuencia visible. Un poco **antes** de $r=1+\sqrt8$ no existe el ciclo, pero la gráfica de $f^3$ pasa a un pelo de la diagonal, y la órbita queda largo rato casi repitiendo un ciclo que aún no existe, hasta que escapa en un estallido y vuelve a empezar. Es la **intermitencia** (*intermittency*) de Pomeau y Manneville: el mismo paso lento por un cuello que en el [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html), con una duración que crece como $1/\sqrt{\text{distancia}}$. Con $r=1+\sqrt8-10^{-4}$, las rachas casi periódicas llegan a unos cien pasos.

Dentro de la ventana el ciclo de 3 es estable hasta $r=3{,}841499$, donde su multiplicador llega a $-1$: se duplica a 6, a 12…, una cascada entera con las mismas constantes que la grande. Esa copia en pequeño de la figura completa es la **autosimilitud** (*self-similarity*) del diagrama y anuncia la universalidad.

## Universalidad: las constantes de Feigenbaum

¿A qué ritmo se acumulan las duplicaciones? Los $r_n$ se acercan a $r_\infty$ cada vez más juntos. Se pregunta cómo se achican las distancias $d_n=r_{n+1}-r_n$.

> **Laboratorio interactivo: Zoom a Feigenbaum: acércate a las bifurcaciones sucesivas y mira la razón entre sus distancias**
>
> Cada nivel amplía el diagrama entre dos bifurcaciones consecutivas $r_k$ y $r_{k+1}$. La tabla lleva las distancias $d_n=r_{n+1}-r_n$ y la razón $d_{n-1}/d_n$ con la anterior. Acerca hasta el nivel 6 y mira hacia qué número se estabiliza la última columna. Haz tu apuesta con el deslizador y pulsa «Comprobar la apuesta».
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-lab-5

Las razones se acercan, muy pronto, a un número fijo. Feigenbaum lo descubrió en 1975 con una calculadora programable y lo publicó en 1978.

**Teorema 9.10** (las constantes de Feigenbaum (enunciado)). Para el logístico, $d_{n-1}/d_n\to\delta=4{,}669201609\ldots$ cuando $n\to\infty$, y $r_\infty=3{,}569945672\ldots$ La **segunda constante** $\alpha=-2{,}502907875\ldots$ gobierna el ancho de la cascada en $x$: la distancia $\Delta_n$ de $x=\tfrac12$ al punto más cercano del ciclo superestable de período $2^n$ cumple $\Delta_n/\Delta_{n+1}\to\alpha$ (con signo, porque los puntos se alternan a los lados de $\tfrac12$).

Los valores del laboratorio son $r_2=1+\sqrt6=3{,}449490$; $r_3=3{,}544090$; $r_4=3{,}564407$; $r_5=3{,}568759$; $r_6=3{,}569692$, con razones $4{,}7514$, $4{,}6563$, $4{,}6682$, $4{,}6687$ y $4{,}6691$.

*Diagrama: **Las razones se estabilizan.** Ampliación del diagrama entre $r=3{,}4$ y $3{,}58$, con las líneas de las bifurcaciones y las distancias $d_n$, y la tabla de $r_n$, $d_n$ y la razón con la anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-9))

Una consecuencia práctica es que se puede **predecir** una bifurcación a partir de las anteriores. Con $d_3=r_4-r_3=0{,}020317$, $d_4\approx d_3/\delta=0{,}004351$ y $r_5\approx3{,}564407+0{,}004351=3{,}568758$ (el valor es $3{,}568759$). Y sumando la cola geométrica $d_4+d_5+\cdots$, que vale $d_3/(\delta-1)$, se obtiene $r_\infty\approx r_4+d_3/(\delta-1)=3{,}569944$, que coincide con $3{,}569946$ hasta el quinto decimal.

Lo notable es que $\delta$ **no depende del mapa**. El mapa $x\mapsto\tfrac r4\operatorname{sen}(\pi x)$ no tiene nada en común con una parábola salvo la forma de joroba, y sin embargo sus duplicaciones, medidas en los parámetros superestables, tienen razones $4{,}05$, $4{,}56$, $4{,}645$ y $4{,}664$, camino de la misma constante. Esa **universalidad** (*universality*) vale para cualquier mapa del intervalo con un único máximo cuadrático. Si el máximo es de cuarto orden, $x\mapsto1-\mu x^4$, la cascada existe pero la constante es otra, $7{,}285$ (calculada igual). Feigenbaum la explicó con una **renormalización** (*renormalization*): iterar $f$ dos veces y reescalar por $\alpha$ lleva al mapa a una forma universal, lo mismo que una transformación fija en un espacio de funciones. Oscar Lanford la demostró con ayuda del computador en 1982, y Sullivan, McMullen y Lyubich dieron después pruebas sin computador. Coullet y Tresser, de forma independiente, la descubrieron también en 1978. El enunciado general se cita aquí sin demostración.

Para estimar $\delta$ con la computadora se usan los parámetros **superestables**, que se hallan por el método de la secante sobre $f^{2^n}(\tfrac12)-\tfrac12=0$, sin tener que medir multiplicadores.

### Práctica (en la terminal): El diagrama de órbitas del logístico y la primera constante de Feigenbaum

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `logistico.py` y ejecútalo con `python logistico.py`. Tarda unos cinco segundos.

```
"""El mapa logístico: diagrama de órbitas y estimación de la primera constante de Feigenbaum.

Uso: python logistico.py   (tarda unos segundos; no necesita dinamica.py)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt

sys.stdout.reconfigure(encoding="utf-8")

def iterar(r, x, n):
    """Aplica n veces f(x) = r x (1 - x); r y x pueden ser arreglos."""
    for _ in range(n):
        x = r * x * (1 - x)
    return x

# 1. Diagrama de órbitas: para cada r, se descartan 1000 pasos y se guardan 200.
r = np.linspace(2.8, 4.0, 1500)
x = iterar(r, np.full_like(r, 0.5), 1000)
puntos = []
for _ in range(200):
    x = r * x * (1 - x)
    puntos.append(x)
puntos = np.array(puntos)

fig, (izq, der) = plt.subplots(1, 2, figsize=(11, 4.2))
izq.plot(np.tile(r, (200, 1)), puntos, ",", color="tab:blue", alpha=0.4)
izq.set_xlabel("r")
izq.set_ylabel("x a la larga")
izq.set_title("Diagrama de órbitas del mapa logístico")

# 2. ¿Cuántos valores distintos visita la órbita? (período a la larga)
def periodo(rr, maximo=64):
    y = iterar(rr, 0.5, 5000)
    z = y
    for p in range(1, maximo + 1):
        z = rr * z * (1 - z)
        if abs(z - y) < 1e-7:
            return p
    return 0  # sin período hasta 64

print("r     período a la larga")
for rr in (2.8, 3.2, 3.5, 3.55, 3.83, 3.9):
    p = periodo(rr)
    print(f"{rr:<5} {p if p else 'ninguno hasta 64'}")

# 3. Parámetros superestables R_n: f^(2^n)(1/2) = 1/2, por el método de la secante.
#    Allí el ciclo pasa por x = 1/2, donde f'(1/2) = 0, y se achica lo más rápido posible.
def superestable(n, a, b):
    g = lambda rr: iterar(rr, 0.5, 2**n) - 0.5
    for _ in range(80):
        ga, gb = g(a), g(b)
        if ga == gb:
            break
        a, b = b, b - gb * (b - a) / (gb - ga)
    return b

R = [2.0, 1 + 5**0.5]  # R_0 y R_1 se conocen: f(1/2) = 1/2 y f^2(1/2) = 1/2
for n in range(2, 9):
    paso = (R[-1] - R[-2]) / 4.7  # la semilla supone que la razón ya es casi 4,7
    R.append(superestable(n, R[-1] + paso, R[-1] + paso * 1.0001))

print("\nn   R_n          R_n - R_(n-1)   razón con la anterior")
print(f"1   {R[1]:.9f}  {R[1] - R[0]:.9f}")
for n in range(2, len(R)):
    d = R[n] - R[n - 1]
    print(f"{n:<3} {R[n]:.9f}  {d:.9f}     {(R[n - 1] - R[n - 2]) / d:.6f}")

delta = (R[-2] - R[-3]) / (R[-1] - R[-2])
limite = R[-1] + (R[-1] - R[-2]) / (delta - 1)
print(f"\nδ estimada: {delta:.5f}  (valor publicado: 4,66920)")
print(f"r donde se acumulan las duplicaciones: {limite:.6f}")

# 4. Segunda constante: distancia de x = 1/2 al punto del ciclo superestable que está más cerca de él.
#    Es f^(2^(n-1))(1/2) - 1/2 con r = R_n, y cada distancia es -α veces más chica que la anterior.
d = [iterar(R[n], 0.5, 2 ** (n - 1)) - 0.5 for n in range(1, len(R))]
print(f"α estimada: {d[-3] / d[-2]:.4f} y {d[-2] / d[-1]:.4f}  (valor publicado: −2,5029)")

der.plot(range(1, len(R) - 1), [(R[n] - R[n - 1]) / (R[n + 1] - R[n]) for n in range(1, len(R) - 1)], "o-")
der.axhline(4.669201, color="gray", ls="--")
der.set_xlabel("n")
der.set_ylabel("razón entre distancias sucesivas")
der.set_title("Tiende a δ = 4,6692…")
fig.tight_layout()
plt.savefig("logistico.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
r     período a la larga
2.8   1
3.2   2
3.5   4
3.55  8
3.83  3
3.9   ninguno hasta 64

n   R_n          R_n - R_(n-1)   razón con la anterior
1   3.236067977  1.236067977
2   3.498561699  0.262493722     4.708943
3   3.554640863  0.056079163     4.680771
4   3.566667380  0.012026517     4.662960
5   3.569243532  0.002576152     4.668404
6   3.569795294  0.000551762     4.668954
7   3.569913465  0.000118172     4.669157
8   3.569938774  0.000025309     4.669191

δ estimada: 4.66919  (valor publicado: 4,66920)
r donde se acumulan las duplicaciones: 3.569946
α estimada: -2.5030 y -2.5029  (valor publicado: −2,5029)
```

**Qué observar:** el período a la larga pasa de 1 a 2, 4 y 8 al subir $r$, deja de existir en $r=3{,}9$ y en $r=3{,}83$ vuelve a ser 3: es la ventana. Las razones entre distancias sucesivas bajan, rebotan y se acercan a $4{,}669$: desde la sexta fila ya coinciden con $\delta$ en cuatro cifras, y $\alpha$ sale $-2{,}503$. El punto de acumulación, $3{,}569946$, es el mismo que se obtiene con la fórmula de la cola geométrica. El programa guarda `logistico.png`, con el diagrama a la izquierda y las razones a la derecha. Cambia `np.linspace(2.8, 4.0, 1500)` por `np.linspace(3.82, 3.87, 1500)` para acercarte a la ventana de período 3.

## Del goteo de una canilla al mercurio: la cascada en experimentos

Una cosa es la matemática de una parábola y otra que lo que se mide en el laboratorio la siga. Y la sigue. En 1981, Giglio, Musazzi y Perini observaron en una celda de agua calentada por debajo (convección de Rayleigh-Bénard) una secuencia reproducible de duplicaciones de período. En 1982, Libchaber, Laroche y Fauve publicaron una medición cuantitativa de la cascada en una celda de **mercurio**. En esas celdas de convección y en circuitos electrónicos se han visto hasta cuatro o cinco duplicaciones. Más no: para ver una duplicación más hay que controlar el parámetro unas $4{,}7$ veces mejor, y para ver la quinta frente a la primera, unas $4{,}669^4\approx475$ veces mejor.

Lo más cercano es el **goteo de una canilla**. Robert Shaw (1984) estudió el goteo registrando solo el tiempo entre gotas y graficando cada intervalo contra el siguiente. Con poco flujo, las gotas son parejas. Al subir el flujo, alternan largo y corto (período 2). Con más flujo no hay patrón, pero el **mapa de retorno** (*return map*), los pares $(t_n,t_{n+1})$, dibuja una curva con un máximo, como la parábola del logístico: aunque el sistema físico tiene muchas variables, la dinámica se reduce a una regla de una variable.

*Diagrama: **La canilla que gotea.** Intervalos entre gotas (arriba, en azul) y mapa de retorno $(t_n,t_{n+1})$: un punto sobre la diagonal, dos puntos, y una curva con un máximo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#09-diagrama-10))

En ecología, Costantino, Desharnais, Cushing y Dennis publicaron en 1997 un experimento con el escarabajo de la harina (*Tribolium*): al variar la mortalidad de los adultos, la población pasaba del equilibrio a ciclos y a oscilaciones sin patrón, como predecía su modelo, que tiene tres etapas (larva, pupa y adulto) y no una. No hay una sola $r$ en la naturaleza, pero la mecánica es la misma: generaciones que no se traslapan y un freno que depende de la densidad.

> **En la práctica.** El mapa logístico y sus parientes (el de Ricker, $x_{n+1}=x_ne^{r(1-x_n)}$, que se ve en el [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html), y el de Beverton y Holt) son modelos estándar en pesquerías y en ecología de poblaciones, donde las generaciones no se traslapan. Para dibujar diagramas de órbitas y continuar ciclos de un mapa se usan ChaosTools.jl, de DynamicalSystems.jl en Julia (función `orbitdiagram`), y AUTO-07p. El logístico con $r=4$ se ha propuesto como generador de números pseudoaleatorios, pero no es criptografía segura. En electrónica y mecánica, la aparición de un **subarmónico** (*subharmonic*: una componente a la mitad de la frecuencia) en el espectro es la señal experimental de una duplicación de período.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Para el logístico con $r=2{,}5$ halla el punto fijo positivo, su multiplicador y cuántos pasos hacen falta para que el error se reduzca a menos de una milésima del inicial.

**Pista.** El error se multiplica por $\lvert f'(x^*)\rvert$ en cada paso, aproximadamente.

**Solución.** $x^*=1-\tfrac1{2{,}5}=0{,}6$ y $f'(x^*)=2-r=-0{,}5$. El error se divide por $2$ en cada paso: $0{,}5^n<10^{-3}$ pide $n>\log_2 1000=9{,}97$, o sea $n=10$ pasos.

**Ejercicio 9.2** ★☆☆. Comprueba que el ciclo de período 4 de $r=3{,}5$, de puntos $0{,}382820$, $0{,}500884$, $0{,}826941$ y $0{,}874997$, es estable calculando su multiplicador.

**Pista.** Multiplica $r(1-2x_i)$ para los cuatro puntos.

**Solución.** Los factores son $3{,}5(1-2x_i)=0{,}8203$, $-0{,}0062$, $-2{,}2886$ y $-2{,}6250$ y su producto es $-0{,}0305$. Como $\lvert\lambda\rvert<1$, es estable. El valor tan cercano a cero se debe a que un punto del ciclo ($0{,}500884$) está casi en $\tfrac12$, donde $f'=0$.

**Ejercicio 9.3** ★★☆. Halla el punto fijo de $f(x)=\cos x$, su multiplicador y decide si converge.

**Pista.** El punto fijo cumple $\cos x=x$ y $f'(x)=-\operatorname{sen}x$.

**Solución.** Se resuelve numéricamente: $x^*=0{,}739085$ y $f'(x^*)=-\operatorname{sen}(0{,}739085)=-0{,}673612$. Como $\lvert-0{,}6736\rvert<1$, es un atractor y la órbita alterna a los dos lados convergiendo, como la tecla de la calculadora del comienzo.

**Ejercicio 9.4** ★★☆. Demuestra que si $f$ es continua, creciente, y $f(I)\subset I$ para un intervalo cerrado y acotado $I$, toda órbita en $I$ converge a un punto fijo. ¿Qué falla si $f$ es decreciente?

**Pista.** Usa la [Proposición 9.3](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html#sd09-monotona) y que una sucesión monótona y acotada converge.

**Solución.** La órbita es monótona y está acotada en $I$, luego converge a un límite $L\in I$ (cerrado). Como $f$ es continua, $L=\lim x_{n+1}=\lim f(x_n)=f(L)$: es un punto fijo. Si $f$ es decreciente, $x_1\ge x_0$ da $x_2\le x_1$ y la sucesión alterna: no es monótona y puede no converger (con $f(x)=1-x$ en $[0,1]$ la órbita salta entre $x_0$ y $1-x_0$).

**Ejercicio 9.5** ★★☆. Clasifica el punto fijo $0$ de $f(x)=x+x^2$ y de $f(x)=x-x^3$. En ambos $f'(0)=1$. ¿Qué dice la telaraña?

**Pista.** Mira el signo de $f(x)-x$ a cada lado del cero.

**Solución.** En $x+x^2$, $f(x)-x=x^2\ge0$: las órbitas suben siempre, así que desde $x_0<0$ (cerca) se acercan a $0$ pero desde $x_0>0$ se alejan: es **semiestable**. En $x-x^3$, $f(x)-x=-x^3$ tiene el signo contrario a $x$, así que cada órbita se acerca a $0$ por su lado: es estable, pero muy lento (menos que geométrico). La derivada $1$ no distingue los casos.

**Ejercicio 9.6** ★★☆. Demuestra que $R_1=1+\sqrt5$ es el valor de $r$ en que el ciclo de período 2 contiene a $x=\tfrac12$, y halla los dos puntos del ciclo.

**Pista.** Si $\tfrac12$ está en el ciclo, el otro punto es $f(\tfrac12)=r/4$ y $f(r/4)=\tfrac12$.

**Solución.** $f(r/4)=r\cdot\tfrac r4(1-\tfrac r4)=\tfrac12$ equivale a $r^3-4r^2+8=0$, que factoriza como $(r-2)(r^2-2r-4)$. Con $r=2$ el ciclo se reduce al punto fijo $\tfrac12$, y la otra raíz positiva es $r=1+\sqrt5=3{,}236068$. Los puntos son $\tfrac12$ y $r/4=0{,}809017$. El multiplicador es $0$.

**Ejercicio 9.7** ★★★. Con `sympy`, factoriza $f^3(x)-x$, halla el discriminante del factor de grado 6 en $x$ y comprueba que se anula en $r=1+\sqrt8$. ¿Qué pasa con los otros factores del discriminante?

**Pista**

`sp.factor`, `sp.discriminant(S, x)` y `sp.factor` otra vez.

**Solución.** La salida es $r^{30}(r^2-5r+7)^2(r^2-2r-7)^3(r^2+r+1)^2$. $r^2-5r+7$ tiene discriminante $25-28=-3<0$ y $r^2+r+1$ tiene $-3$: no se anulan para $r$ real. $r^2-2r-7=0$ da $r=1\pm\sqrt8$; solo la positiva importa. El factor $r^{30}$ es el de $r=0$. Así el único cambio posible está en $1+\sqrt8$.

**Ejercicio 9.8** ★★☆. Usa $\delta=4{,}669201$ y las bifurcaciones $r_3=3{,}544090$ y $r_4=3{,}564407$ para predecir $r_5$ y $r_6$, y compara con $3{,}568759$ y $3{,}569692$.

**Pista.** $d_n\approx d_{n-1}/\delta$, con $d_3=r_4-r_3$.

**Solución.** $d_3=0{,}020317$; $d_4\approx0{,}020317/4{,}669201=0{,}004351$ y $r_5\approx3{,}568758$ (error de $10^{-6}$). Con $d_5\approx d_4/\delta=0{,}000932$, $r_6\approx3{,}569690$ (error $2\cdot10^{-6}$).

**Ejercicio 9.9** ★★★. Demuestra que el multiplicador del ciclo de período 2 vale $+1$ en $r=3$ y $-1$ en $r=1+\sqrt6$, y explica por qué esos dos valores marcan el nacimiento y la muerte de la estabilidad.

**Pista.** Usa $\lambda(r)=4+2r-r^2$.

**Solución.** $\lambda(3)=4+6-9=1$ y $\lambda(1+\sqrt6)=4+2+2\sqrt6-(7+2\sqrt6)=-1$. La derivada $\lambda'(r)=2-2r<0$ para $r>1$: $\lambda$ baja de $1$ a $-1$ y es estable entre esos dos valores. En $\lambda=+1$ el ciclo nace del punto fijo (horquilla de $f^2$); en $\lambda=-1$ se duplica a período 4.

## Con la IA

### Prompt para la IA: Ponme a prueba con ciclos y multiplicadores

```
Dame un mapa de la recta con una fórmula concreta (por ejemplo x^2 - 1,2, o coseno de x multiplicado por un parámetro) y un valor del parámetro. Yo diré cuál es el punto fijo, su multiplicador y si hay un ciclo de período 2. Corrígeme los pasos y dime qué prueba numérica haría falta para confirmarlo.
```

### Prompt para la IA: Revisa mi estimación de la constante de Feigenbaum

```
Te paso mis valores de r_n para otro mapa unimodal (por ejemplo (r/4) sen(pi x)) y las razones que calculé. Dime si el método de los superestables está bien aplicado, qué error de redondeo esperar en doble precisión y por qué las razones iniciales difieren de 4,669.
```

## La idea clave

Un mapa de la recta tiene un punto fijo estable si la derivada vale menos de uno en valor absoluto, y un ciclo de período $p$ estable si lo vale el producto de las derivadas a lo largo del ciclo. En el logístico, subir $r$ hace que el punto fijo pase a un ciclo de 2, de 4, de 8…, y las duplicaciones se acumulan en $r_\infty\approx3{,}5699$ con razón constante $\delta\approx4{,}669$, la misma para toda una clase de mapas. **Una regla tan simple como el mapa logístico pasa del equilibrio al caos duplicando su período.**

## Pruébate

### Pruébate

- **¿Cuándo un punto fijo de un mapa es estable?**
  Respuesta: Cuando $\lvert f'(x^*)\rvert<1$; con $\lvert f'\rvert>1$ es inestable y con $\lvert f'\rvert=1$ la derivada no decide.
- **¿Por qué un mapa creciente no puede tener ciclos de período 2?**
  Respuesta: Sus órbitas son monótonas, y una sucesión monótona que vuelve al inicio es constante.
- **¿Para qué valores de $r$ es estable el ciclo de período 2 del logístico?**
  Respuesta: Para $3<r<1+\sqrt6$, porque su multiplicador $4+2r-r^2$ está entre $-1$ y $1$.
- **¿Cómo se calcula el multiplicador de un ciclo?**
  Respuesta: Con el producto de $f'$ en todos sus puntos, el mismo desde cualquiera de ellos.
- **¿Qué es la constante $\delta$ de Feigenbaum?**
  Respuesta: El límite de la razón entre distancias sucesivas de las duplicaciones, $4{,}669201\ldots$, la misma para los mapas con máximo cuadrático.
- **¿Qué es una ventana del diagrama de órbitas?**
  Respuesta: Un intervalo de $r$ dentro de la nube donde hay un ciclo estable; la de período 3 nace en $1+\sqrt8$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la secuencia de amasado de Milnor y Thurston y cómo ordena los ciclos y las ventanas de un mapa unimodal?
   Pista: busca «kneading theory Milnor Thurston unimodal map».
2. ¿Qué es la ecuación de Cvitanović y Feigenbaum para la renormalización?
   Pista: busca «Feigenbaum Cvitanovic functional equation».
3. ¿Cómo afecta el ruido a la cascada de duplicación y por qué se pierden primero las duplicaciones más altas?
   Pista: busca «noisy period doubling Crutchfield Nauenberg Rudnick scaling».
4. ¿Cómo aparece la cascada del logístico dentro del conjunto de Mandelbrot, sobre su eje real?
   Pista: busca «Mandelbrot set real axis period doubling logistic map conjugacy».
5. ¿Qué son los modelos de Ricker y de Beverton y Holt, y qué diferencia hay en su dinámica?
   Pista: busca «Ricker model Beverton Holt model population dynamics».

## Para saber más

### Para saber más

- [Logistic map](https://en.wikipedia.org/wiki/Logistic_map) · la historia, el diagrama de órbitas y las ventanas, en inglés
- [Feigenbaum constants](https://en.wikipedia.org/wiki/Feigenbaum_constants) · los valores de \delta y \alpha y la demostración de la universalidad, en inglés
- [Period-doubling bifurcation](https://en.wikipedia.org/wiki/Period-doubling_bifurcation) · el fenómeno y los experimentos, en inglés
- [Cobweb plot](https://en.wikipedia.org/wiki/Cobweb_plot) · la construcción del diagrama de telaraña, en inglés
- [Bifurcation diagram](https://en.wikipedia.org/wiki/Bifurcation_diagram) · el diagrama de bifurcación y el de órbitas, en inglés
- [Feigenbaum universality (Scholarpedia)](http://www.scholarpedia.org/article/Feigenbaum_universality) · la renormalización y la universalidad, en inglés
- [ChaosTools.jl](https://juliadynamics.github.io/ChaosTools.jl/stable/) · diagramas de órbitas y otras herramientas de caos en Julia, en inglés

---

# Caos: sensibilidad a las condiciones iniciales y exponentes de Lyapunov

*Una regla sin azar, escrita en una línea, puede volverse imposible de predecir. Este capítulo dice con precisión qué es eso: cómo se mide la separación de dos órbitas vecinas con el exponente de Lyapunov, qué pide Devaney para llamar caótico a un sistema, por qué el mapa logístico con r = 4 es la tienda disfrazada, cómo una sucesión de ceros y unos describe sus órbitas y por qué un ciclo de período 3 obliga a que existan ciclos de todos los períodos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html.

El material de Matemática está en proceso de curado: puede tener errores.

En 1961, el meteorólogo Edward Lorenz repitió una simulación del tiempo partiendo de un valor copiado de una impresión: escribió $0{,}506$ donde la máquina guardaba $0{,}506127$. Al principio la nueva corrida calcaba a la anterior; más adelante era otro [pronóstico, sin ningún parecido](https://en.wikipedia.org/wiki/Butterfly_effect). La máquina no fallaba y la regla no tenía azar. El capítulo trata de ese fenómeno: el **caos determinista** (*deterministic chaos*).

Usaremos el mapa logístico $x_{n+1}=f_r(x_n)=r\,x_n(1-x_n)$ del [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html), que con $r$ entre $0$ y $4$ envía $[0,1]$ en $[0,1]$, y la idea de mapa, órbita y punto periódico del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html).

**Observación 10.1** (La galería). **El logístico** $f_r(x)=r\,x(1-x)$ (presentado en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), estudiado en el [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html)) es el ejemplo de todo el capítulo, sobre todo con $r=4$. Más adelante entra **la tienda** $T(y)$ (vuelve en [Lorenz](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) y en [fractales](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html)), conjugada con el logístico de $r=4$ por $h(y)=\operatorname{sen}^2(\pi y/2)$.

## Determinista e impredecible: la sensibilidad a las condiciones iniciales

> **Imagínalo así.** Una máquina de *pinball* obedece las leyes de la mecánica, sin una pizca de azar. Sin embargo, dos lanzamientos que difieren en una fracción de milímetro terminan, tras unos cuantos rebotes, en agujeros distintos: cada rebote contra un botón redondo agranda la diferencia anterior. No es que la bola decida: es que no sabemos, ni podemos saber, dónde está con la precisión necesaria.

**Determinista** (*deterministic*) significa que el estado actual fija todo el futuro. Laplace lo llevó al extremo en su *Ensayo filosófico sobre las probabilidades* (1814): una inteligencia que conociera todas las fuerzas y posiciones en un instante vería [el futuro como el pasado](https://en.wikipedia.org/wiki/Laplace%27s_demon). La trampa está en «todas las posiciones», porque toda medición tiene un error. La pregunta útil no es si el futuro está fijado, sino cuánto cambia si el dato cambia un poco.

**Definición 10.2** (sensibilidad a las condiciones iniciales). Sea $(X,d)$ un espacio métrico y $f:X\to X$. El mapa tiene **sensibilidad a las condiciones iniciales** (*sensitive dependence on initial conditions*) si existe una constante $\delta>0$ tal que para todo $x\in X$ y todo entorno $N$ de $x$ hay un $y\in N$ y un $n\ge0$ con $d(f^n x,f^n y)>\delta$.

Se lee así: por cerca que estés de $x$, hay vecinos que en algún momento se alejan más que $\delta$, y $\delta$ no depende de lo cerca que estabas. No pide que **todos** los vecinos se alejen, ni que se queden lejos.

*Diagrama: **La definición en un dibujo.** A la izquierda, un punto $x$ rodeado de un entorno tan chico como se quiera, con un vecino $y$ dentro. A la derecha, después de $n$ pasos, las imágenes $f^n x$ y $f^n y$ quedan separadas más que la constante $\delta$, que es la misma para todo $x$ y para todo entorno.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-1))

**Ejemplo 10.3** (sensible y aburrido). Con $f(x)=2x$ en $\mathbb R$, $|f^n x-f^n y|=2^n|x-y|$: basta un $y\ne x$ para superar cualquier $\delta$. Hay sensibilidad, y sin embargo nada se revuelve: toda órbita distinta de $0$ se va al infinito. La sensibilidad sola no es caos; hace falta que las órbitas no puedan escapar y se mezclen.

En el logístico con $r=4$ las órbitas no escapan de $[0,1]$. Toma $x_0=0{,}3$ y una copia movida $10^{-10}$, una diez mil millonésima.

*Diagrama: **Dos órbitas que arrancan casi iguales.** Arriba, $x_n$ desde $0{,}3$ (línea continua) y desde $0{,}3+10^{-10}$ (puntos), con $r=4$: durante unas treinta iteraciones son indistinguibles y desde $n=31$ se separan más de $0{,}1$. Abajo, la diferencia $|x_n-y_n|$, que parece nula un buen rato y de golpe salta.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-2))

> **Laboratorio interactivo: Dos órbitas casi iguales: sepáralas por 10⁻¹⁰ y mira cuándo dejan de parecerse**
>
> La segunda órbita arranca en $x_0+10^{-10}$. Mueve el número de pasos o pulsa «Animar»: la gráfica de arriba superpone las dos órbitas y la de abajo, su diferencia. Con $r=4$ y $x_0=0{,}3$ la diferencia supera $0{,}1$ por primera vez en $n=31$. Cambia $x_0$, y después $r$ a $3{,}5$ o $3{,}2$: ¿también allí terminan separándose?
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-1

Con $r=3{,}5$ o $3{,}2$ las dos órbitas siguen juntas para siempre, porque van al mismo ciclo estable. Con $r=4$ no. La misma ecuación, con otro parámetro, pasa de olvidar los errores a amplificarlos, y para decidir cuál es el caso hace falta un número.

## El exponente de Lyapunov y el horizonte de predicción

Antes de definir nada, mide. El **horizonte de predicción** (*prediction horizon*) es el número de pasos durante los cuales un modelo con dato inicial aproximado sigue a la realidad con error menor que una tolerancia. ¿Cuánto más lejos se ve con un instrumento diez veces mejor? Anota tu respuesta antes de tocar el laboratorio.

> **Laboratorio interactivo: Horizonte de predicción: mejora la precisión de la medición y mira cuánto más lejos se predice**
>
> La «realidad» arranca en un número con muchas cifras; el modelo usa la misma regla pero el dato inicial con error $10^{-k}$. El horizonte es el primer paso con error mayor que $0{,}1$, promediado sobre 200 puntos iniciales. Elige $k$, escribe tu apuesta y pulsa «Medir». Mide varios $k$ seguidos y busca la regla. Se calcula con enteros de 160 bits, así que la realidad no sufre redondeo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-2

Ahora la explicación. Dos órbitas vecinas, $x_0$ y $x_0+\delta_0$, difieren tras un paso en $f(x_0+\delta_0)-f(x_0)\approx f'(x_0)\,\delta_0$. Tras $n$ pasos, por la regla de la cadena,

$$
(f^n)'(x_0)=\prod_{k=0}^{n-1}f'(x_k),\qquad |\delta_n|\approx|\delta_0|\prod_{k=0}^{n-1}|f'(x_k)| .\tag{10.1}
$$

El error se multiplica por un factor distinto en cada paso. El factor **medio** es la media geométrica, y su logaritmo es la media aritmética de los logaritmos.

**Definición 10.4** (exponente de Lyapunov). Sea $f$ un mapa derivable de la recta. El **exponente de Lyapunov** (*Lyapunov exponent*) de la órbita de $x_0$ es, cuando el límite existe,

$$
\lambda(x_0)=\lim_{n\to\infty}\frac1n\sum_{k=0}^{n-1}\ln|f'(x_k)| .\tag{10.2}
$$

Si $f'(x_k)=0$ para algún $k$, se toma $\lambda=-\infty$.

La lectura es $|\delta_n|\approx|\delta_0|\,e^{\lambda n}$ mientras el error sea pequeño. Con $\lambda<0$ los errores se borran; con $\lambda>0$ crecen de forma **exponencial** (*exponential*). Lleva el nombre de Aleksandr Lyapunov, que estudió la estabilidad de soluciones en 1892 ([cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html)).

**Proposición 10.5** (el exponente de un ciclo). Si $f$ es de clase $C^1$ y $x_0,\dots,x_{p-1}$ es un ciclo de período $p$, todas sus órbitas tienen $\lambda=\frac1p\ln|(f^p)'(x_0)|$, es decir, el logaritmo del módulo del multiplicador repartido en los $p$ pasos.

**Demostración · [Proposición 10.5](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-ciclo).** Si el ciclo pasa por un punto con $f'=0$, el multiplicador es $0$ y los dos lados valen $-\infty$. Si no, sea $S=\sum_{k<p}\ln|f'(x_k)|=\ln|(f^p)'(x_0)|$ y $n=qp+s$ con $0\le s<p$. Por la periodicidad, $\sum_{k<n}\ln|f'(x_k)|=qS+R_s$, donde $R_s$ toma solo $p$ valores. Dividiendo por $n$, $qS/n\to S/p$ y $R_s/n\to0$. $\blacksquare$

∎

Así, un ciclo estable ($|(f^p)'|<1$) tiene exponente negativo. En $r=4$ pasa lo contrario: casi toda órbita tiene $\lambda=\ln2=0{,}6931$, como se demuestra al final de la sección de la tienda.

### De vuelta al horizonte

**Proposición 10.6** (horizonte de predicción en la regla que dobla). Sea $T$ un mapa con $|T(y)-T(z)|=2|y-z|$ mientras $y$ y $z$ estén del mismo lado de un **punto de quiebre** (*breakpoint*, donde el mapa cambia de rama: en la tienda, $\tfrac12$). Si las órbitas de $y$ e $y+\delta$ quedan del mismo lado en los primeros $n$ pasos, entonces $|T^n y-T^n(y+\delta)|=2^n\delta$. En particular, el error no pasa de la tolerancia $\Delta$ mientras $n\le\log_2(\Delta/\delta)$.

**Demostración · [Proposición 10.6](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-horizonte).** Inducción: en cada paso la distancia se multiplica por $2$. Y $2^n\delta\le\Delta$ equivale a $n\le\log_2(\Delta/\delta)$. $\blacksquare$

∎

En general, despejando $n$ de $|\delta_0|e^{\lambda n}=\Delta$ sale la estimación

$$
n^*\approx\frac{\ln(\Delta/\delta_0)}{\lambda}.\tag{10.3}
$$

Es lo que mediste: la precisión entra dentro de un **logaritmo**. Medir diez veces mejor no multiplica el horizonte por diez: le **suma** $\ln10/\lambda$ pasos, unos $3{,}32$ con $r=4$, $4{,}64$ con $r=3{,}9$ y $6{,}49$ con $r=3{,}7$. Con $\delta_0=10^{-10}$ y $\Delta=0{,}1$, la estimación con $\lambda=\ln2$ da $29{,}9$ pasos; la órbita desde $0{,}3$ se separa en $31$. Para una sola órbita varía algunos pasos: los factores $|f'(x_k)|$ no son todos iguales.

> **Laboratorio interactivo: Exponente de Lyapunov: barre el parámetro y mira dónde se vuelve positivo**
>
> La curva de arriba es $\lambda(r)$ y la de abajo, el diagrama de órbitas. Mueve $r$ y compara la lectura, calculada con $1\,000\,000$ de iteraciones, con los valores de referencia: $-0{,}2231$ en $r=2{,}8$, $-0{,}9163$ en $3{,}2$, $-0{,}8725$ en $3{,}5$, $0{,}355$ en $3{,}7$, $-0{,}3697$ en $3{,}83$, $0{,}496$ en $3{,}9$ y $0{,}6931$ en $4$. Los picos hacia abajo son órbitas que pasan cerca de $x=\tfrac12$, donde $f'=0$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-3

*Diagrama: **El exponente y las órbitas.** Arriba, $\lambda(r)$ del logístico entre $2{,}8$ y $4$, con la línea $\lambda=0$; abajo, el diagrama de órbitas en los mismos valores de $r$. Donde las órbitas forman una nube, $\lambda$ es positivo; donde hay un ciclo (incluida la ventana de período 3, cerca de $3{,}83$), negativo; en cada duplicación, $\lambda$ toca cero.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-3))

*Diagrama: **Cómo medir un exponente.** Iterar primero un **transitorio** (*transient*: los primeros pasos, antes de que la órbita se asiente) que se descarta; sumar $\ln|f'(x_k)|$ durante muchos pasos; dividir por la cantidad de pasos; comprobar la estabilidad de la cifra con más pasos y otro punto inicial; decidir: negativo (ciclo o punto estable), cero (frontera, bifurcación) o positivo (candidato a caos).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-4))

En un flujo, $\lambda$ es una tasa por unidad de tiempo. En [Lorenz](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) vale $0{,}906$ con los parámetros clásicos, y la misma estimación da el horizonte $\ln(\Delta/\delta_0)/\lambda$.

### Práctica (en la terminal): Calcular el exponente de Lyapunov del logístico y ponerlo sobre el diagrama de órbitas

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `lyapunov_logistico.py`. Calcula todas las $r$ a la vez con NumPy.

```
"""Exponente de Lyapunov del mapa logístico x -> r x (1 - x) y diagrama de órbitas.

Uso: python lyapunov_logistico.py
"""
import sys

import numpy as np
import matplotlib.pyplot as plt

sys.stdout.reconfigure(encoding="utf-8")

def exponentes(r, x0=0.3, transitorio=1000, pasos=20000):
    """Exponente de cada r: promedio de ln|r(1 - 2x)| a lo largo de la órbita."""
    x = np.full(r.shape, x0)
    for _ in range(transitorio):
        x = r * x * (1 - x)
    suma = np.zeros_like(r)
    for _ in range(pasos):
        x = r * x * (1 - x)
        suma += np.log(np.abs(r * (1 - 2 * x)) + 1e-300)
    return suma / pasos

referencia = np.array([2.8, 3.2, 3.5, 3.7, 3.83, 3.9, 4.0])
for r, lam in zip(referencia, exponentes(referencia, pasos=200000)):
    print(f"r = {r:<5} λ = {lam:+.4f}")
print(f"ln 2       = {np.log(2):+.4f}")

r = np.linspace(2.8, 4.0, 2000)
lam = exponentes(r, pasos=3000)
print(f"fracción de r con λ > 0 entre 3,57 y 4: {np.mean(lam[r > 3.57] > 0):.3f}")

fig, (a, b) = plt.subplots(2, 1, figsize=(9, 7), sharex=True)
a.plot(r, lam, lw=0.7)
a.axhline(0, color="k", lw=0.6)
a.set_ylim(-2, 1)
a.set_ylabel("λ")

x = np.full(r.shape, 0.3)
for n in range(1200):
    x = r * x * (1 - x)
    if n >= 1000:
        b.plot(r, x, ",k", alpha=0.3)
b.set_xlabel("r")
b.set_ylabel("x")
fig.tight_layout()
plt.savefig("lyapunov_logistico.png", dpi=130)
plt.show()
```

2. Ejecútalo.

```
python lyapunov_logistico.py
```

En esta máquina imprimió esto y guardó `lyapunov_logistico.png`:

```
r = 2.8   λ = -0.2231
r = 3.2   λ = -0.9163
r = 3.5   λ = -0.8725
r = 3.7   λ = +0.3548
r = 3.83  λ = -0.3697
r = 3.9   λ = +0.4953
r = 4.0   λ = +0.6931
ln 2       = +0.6931
fracción de r con λ > 0 entre 3,57 y 4: 0.897
```

3. Acerca la vista a la ventana de período 3: cambia `np.linspace(2.8, 4.0, 2000)` por `np.linspace(3.82, 3.87, 2000)`.

**Qué observar:** las zonas con $\lambda<0$ coinciden con los ciclos del diagrama y las de $\lambda>0$, con las nubes; $\lambda$ toca cero en cada duplicación de período. En la ventana de período 3, el exponente baja de golpe a valores negativos aunque alrededor sea positivo. La última cifra de $\lambda$ cambia un poco con el número de pasos: es un promedio, no una fórmula: con $r=3{,}9$ sale $0{,}4953$ y con un millón de pasos, $0{,}496$.

> **En la práctica.** **Pronosticar con muchas órbitas.** Los centros meteorológicos no corren una sola simulación: lanzan un **pronóstico por conjuntos** (*ensemble forecasting*), muchas corridas con datos iniciales ligeramente distintos, y miran cuánto se abren. El Centro Europeo de Predicción a Plazo Medio (ECMWF, *European Centre for Medium-Range Weather Forecasts*) emite [conjuntos desde 1992](https://www.ecmwf.int/en/newsletter/153/meteorology/25-years-ensemble-forecasting-ecmwf), empezando con 33 miembros. Si las corridas siguen juntas, hay confianza; si se abren, el pronóstico se expresa como probabilidad. Bibliotecas como [DynamicalSystems.jl](https://juliadynamics.github.io/DynamicalSystems.jl/dev/) calculan exponentes de Lyapunov de mapas y flujos.

## La definición de caos de Devaney: transitividad, órbitas periódicas densas y sensibilidad

El exponente mide la separación de vecinos. Para hablar de «caos» hacen falta además mezcla y orden escondido. La definición más usada en los cursos es la que popularizó Robert Devaney en su libro *An Introduction to Chaotic Dynamical Systems* (1986; 2.ª edición, 1989).

**Definición 10.7** (transitividad y periódicos densos). Sea $f:X\to X$ continua en un espacio métrico $X$. Es **topológicamente transitivo** (*topologically transitive*) si, para todo par de abiertos no vacíos $U,V$, existe $n\ge0$ con $f^n(U)\cap V\ne\varnothing$. Tiene **puntos periódicos densos** (*dense periodic points*) si todo abierto no vacío contiene un punto periódico.

**Definición 10.8** (caos según Devaney). $f$ es **caótico** (*chaotic*) en $X$ si (1) es transitivo, (2) sus puntos periódicos son densos y (3) tiene sensibilidad a las condiciones iniciales.

Las tres condiciones dicen cosas distintas. La transitividad es **mezcla**: ningún trozo del espacio queda aislado. Los periódicos densos son **orden**: junto a cualquier punto hay una órbita que se repite. La sensibilidad es la **impredecibilidad**.

**Proposición 10.9** (una órbita densa basta para transitividad). Una **órbita densa** (*dense orbit*) es la que pasa tan cerca como se quiera de cada punto del espacio. Si $X$ no tiene puntos aislados y la órbita de algún $z$ es densa, entonces $f$ es transitivo.

**Demostración · [Proposición 10.9](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-orbitadensa).** Sean $U,V$ abiertos no vacíos. Hay $m$ con $f^m z\in U$. Como no hay puntos aislados, $V$ menos el conjunto finito $\{z,f z,\dots,f^m z\}$ sigue siendo un abierto no vacío, y la órbita lo visita: existe $k>m$ con $f^k z\in V$. Entonces $f^{k-m}(f^m z)=f^k z\in V$, es decir $f^{k-m}(U)\cap V\ne\varnothing$. $\blacksquare$

∎

**Ejemplo 10.10** (transitividad sin caos). La **rotación irracional** del círculo, $\theta\mapsto\theta+\alpha$ con $\alpha/2\pi$ irracional, tiene todas las órbitas densas, así que es transitiva. Pero no hay ningún punto periódico y conserva las distancias: dos puntos a distancia $\eta$ siguen a distancia $\eta$. No es caótica.

La sorpresa de la definición es que la tercera condición sobra.

**Teorema 10.11** (Banks, Brooks, Cairns, Davis y Stacey). Sea $X$ un espacio métrico infinito y $f:X\to X$ continua. Si $f$ es transitivo y sus puntos periódicos son densos, entonces tiene sensibilidad a las condiciones iniciales.

El resultado apareció en *American Mathematical Monthly* en 1992 («On Devaney's definition of chaos», 99, 332-334).

**Demostración · [Teorema 10.11](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-banks).** *Idea:* acercar a $x$ un punto periódico $p$ y un punto $z$ que, más tarde, va a visitar una órbita periódica $q$ que está lejos de $x$. Cuando $z$ llega allí y $p$ ha vuelto a su sitio, están separados.

*Paso 1: hay una distancia universal.* Como $X$ es infinito y los periódicos son densos, hay infinitos puntos periódicos, así que hay al menos dos órbitas periódicas distintas $O_1,O_2$. Como son finitas y disjuntas, $\delta_0=\min\{d(a,b):a\in O_1,b\in O_2\}>0$. Por la desigualdad triangular, ningún $x$ puede estar a menos de $\delta_0/2$ de las dos: para todo $x$ hay una órbita periódica cuya distancia a $x$ es al menos $\delta_0/2$. Sea $\delta=\delta_0/8$.

*Paso 2: los puntos.* Sea $x\in X$, $N$ un entorno de $x$ y $U=N\cap B(x,\delta)$. Toma $p\in U$ periódico, de período $n$, y $q$ periódico con $d(f^i q,x)\ge4\delta$ para todo $i$. El conjunto

$$
V=\bigcap_{i=0}^{n}f^{-i}\big(B(f^i q,\delta)\big)
$$

es abierto (por continuidad) y contiene a $q$: son los puntos que siguen a $q$ con error menor que $\delta$ durante $n$ pasos. Por transitividad hay $z\in U$ y $k\ge0$ con $f^k z\in V$.

*Paso 3: igualar los relojes.* Sea $j=\lfloor k/n\rfloor+1$, de modo que $1\le nj-k\le n$. Entonces $f^{nj}z=f^{nj-k}(f^k z)\in f^{nj-k}(V)\subseteq B(f^{nj-k}q,\delta)$. Además $f^{nj}p=p$.

*Paso 4: separación.* Con $w=f^{nj-k}q$, que está a distancia $\ge4\delta$ de $x$,

$$
d(f^{nj}p,f^{nj}z)=d(p,f^{nj}z)\ge d(x,w)-d(w,f^{nj}z)-d(p,x)>4\delta-\delta-\delta=2\delta.
$$

Por la desigualdad triangular, al menos uno de $d(f^{nj}x,f^{nj}p)$ o $d(f^{nj}x,f^{nj}z)$ es mayor que $\delta$. Tanto $p$ como $z$ están en $N$. Como $\delta$ no depende de $x$ ni de $N$, hay sensibilidad. $\blacksquare$

∎

*Diagrama: **La demostración de Banks y otros.** Cuatro pasos en vertical: dos órbitas periódicas lejanas dan una distancia $8\delta$; en el entorno de $x$ se eligen $p$ periódico y $z$ que visita el entorno de $q$; se espera el instante $nj$ en que $p$ ha vuelto y $z$ está cerca de la órbita de $q$; entonces $f^{nj}p$ y $f^{nj}z$ distan más de $2\delta$, así que uno de los dos está a más de $\delta$ de $f^{nj}x$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-5))

Para **probar** caos basta con las otras dos.

## El mapa de la tienda y la conjugación topológica

El mapa de la tienda es un primo del logístico que se calcula a mano.

**Definición 10.12** (mapa de la tienda). El **mapa de la tienda** (*tent map*) es $T:[0,1]\to[0,1]$ con $T(y)=2y$ si $y\le\tfrac12$ y $T(y)=2-2y$ si $y>\tfrac12$.

Estira el intervalo al doble y lo dobla sobre sí mismo. Con pendiente $\pm2$ en todo punto salvo $\tfrac12$, cada paso duplica los errores.

**Definición 10.13** (conjugación topológica). Dos mapas $f:X\to X$ y $g:Y\to Y$ son **topológicamente conjugados** (*topologically conjugate*) si hay un **homeomorfismo** (*homeomorphism*: biyección continua con inversa continua; [Topología](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html)) $h:X\to Y$ con $h\circ f=g\circ h$.

Si se cumple $h\circ f=g\circ h$, entonces $h\circ f^n=g^n\circ h$: $h$ traduce órbitas de $f$ en órbitas de $g$, punto a punto, y los dos mapas son el mismo sistema con otras coordenadas.

**Proposición 10.14** (lo que conserva una conjugación). Si $h$ conjuga $f$ con $g$, entonces (a) $h$ lleva puntos periódicos de período $p$ a puntos de período $p$; (b) $f$ es transitivo si y solo si lo es $g$; (c) los periódicos de $f$ son densos si y solo si lo son los de $g$; (d) si además $X$ e $Y$ son compactos, $f$ es sensible si y solo si lo es $g$. En consecuencia, en compactos, el caos de Devaney es invariante por conjugación.

**Demostración · [Proposición 10.14](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-preserva).** (a) $g^p(hx)=h(f^p x)$, que es $hx$ si y solo si $f^p x=x$ por ser $h$ inyectiva. (b) Si $U,V$ son abiertos no vacíos de $Y$, $h^{-1}U$ y $h^{-1}V$ lo son de $X$; si $f^n(h^{-1}U)$ corta a $h^{-1}V$, aplicando $h$ queda que $g^n(U)$ corta a $V$. (c) $h$ es un homeomorfismo y lleva conjuntos densos a densos, y periódicos a periódicos. El recíproco de (b) y (c) es lo mismo con $h^{-1}$. (d) Sea $g$ sensible con constante $\delta$. Como $h$ es uniformemente continua en el compacto $X$, hay $\eta>0$ tal que $d(a,b)<\eta$ implica $d(ha,hb)<\delta$. Dado $x$ y un entorno $N$, $h(N)$ es entorno de $hx$: hay $y\in N$ y $n$ con $d(g^n hx,g^n hy)>\delta$, es decir $d(h f^n x,h f^n y)>\delta$, así que $d(f^n x,f^n y)\ge\eta$. Luego $f$ es sensible con constante $\eta/2$. $\blacksquare$

∎

**Teorema 10.15** (la tienda es el logístico de r = 4). La función $h(y)=\operatorname{sen}^2(\pi y/2)$ es un homeomorfismo de $[0,1]$ y $f_4\circ h=h\circ T$, con $f_4(x)=4x(1-x)$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-conj).** $h$ es continua, estrictamente creciente en $[0,1]$, con $h(0)=0$ y $h(1)=1$; es una biyección continua de un compacto, así que es un homeomorfismo. Con $s=\operatorname{sen}(\pi y/2)$ y $c=\cos(\pi y/2)$,

$$
f_4(h(y))=4s^2(1-s^2)=(2sc)^2=\operatorname{sen}^2(\pi y).\tag{10.4}
$$

Por otro lado, si $y\le\tfrac12$, $h(T y)=\operatorname{sen}^2(\pi y)$; y si $y>\tfrac12$, $h(Ty)=\operatorname{sen}^2(\pi-\pi y)=\operatorname{sen}^2(\pi y)$. Coinciden en los dos casos. $\blacksquare$

∎

*Diagrama: **La conjugación.** Arriba, un cuadrado conmutativo: ir por $T$ y después por $h$ da lo mismo que ir por $h$ y después por $f_4$. Abajo, las tres gráficas en $[0,1]$: la tienda $T$, la parábola $f_4$ y la curva creciente $h(y)=\operatorname{sen}^2(\pi y/2)$, que traduce un eje en el otro.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-6))

> **Laboratorio interactivo: La tienda y el logístico: mira cómo la conjugación transforma una órbita en la otra**
>
> A la izquierda la telaraña de la tienda, a la derecha la del logístico; abajo, $x_n$ calculado directamente y $h(y_n)$. Mueve $y_0$ y $n$. Con «punto flotante» (*floating point*, la forma en que la computadora guarda un decimal con una cantidad fija de bits) y $y_0=0{,}3$, sube $n$ más allá de 50 y mira qué le pasa a la tienda. Cambia a «fracciones exactas» y a «pendiente 1,9999».
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-4

### Una trampa para la computadora

Con $y_0=0{,}3$ y aritmética de punto flotante, la tienda llega a **cero en el paso 55** y se queda allí. No es un error de redondeo: es lo contrario. Los números de la computadora son fracciones con denominador potencia de $2$ (binarios), y en ellas la tienda hace las cuentas sin redondear.

**Proposición 10.16** (las fracciones binarias mueren en cero). Si $y=k/2^m\in(0,1)$ con $k$ impar y $m\ge1$, entonces $T^{m}(y)=1$ y $T^{m+1}(y)=0$.

**Demostración · [Proposición 10.16](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-diadico).** Inducción en $m$. Si $m=1$, $y=\tfrac12$, $T(y)=1$ y $T^2(y)=0$. Si $m\ge2$, $T(y)$ es $k/2^{m-1}$ o $(2^m-k)/2^{m-1}$, según el lado; en los dos casos el numerador es impar, y $T(y)\in(0,1)$. Se aplica la hipótesis a $T(y)$. $\blacksquare$

∎

Un número de doble precisión cercano a $0{,}3$ tiene $m=54$, así que llega a $0$ en el paso $55$. Cada iteración «corre» un bit y tira uno; cuando no quedan bits, no queda órbita. Lo mismo pasa con la mayoría de los números entre $0$ y $1$. Las salidas son tres: usar pendiente $1{,}9999$, que mezcla los bits; usar fracciones exactas (con [`fractions.Fraction`](https://docs.python.org/3/library/fractions.html), aunque toda fracción acaba en un ciclo: $3/10\to3/5\to4/5\to2/5\to4/5$); o iterar el logístico, que redondea a cada paso, y traducir con $h$. Los tres caminos dan órbitas distintas.

*Diagrama: **El colapso de la tienda.** La órbita de $0{,}3$: con punto flotante (línea continua) se comporta un tiempo y luego cae a cero en el paso $55$; con aritmética exacta se queda oscilando entre $4/5$ y $2/5$; con pendiente $1{,}9999$ sigue moviéndose sin parar.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-7))

Entonces, ¿qué valen las órbitas calculadas? Una órbita caótica calculada no es la verdadera a partir de unas decenas de pasos; pero en la tienda hay un consuelo demostrable.

**Proposición 10.17** (sombreado en la tienda). Sea $(y_k)_{k=0}^{N}$ una **seudo-órbita** (*pseudo-orbit*): $|T(y_k)-y_{k+1}|\le\varepsilon$. Existe una órbita **verdadera** $z_k=T^k z_0$ con $|z_k-y_k|\le\varepsilon$ para todo $k\le N$.

**Demostración · [Proposición 10.17](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-sombra).** $T$ tiene dos inversas, $g_0(u)=u/2$ y $g_1(u)=1-u/2$, que acortan las distancias a la mitad. Sea $g_{(k)}$ la de la mitad donde está $y_k$, de modo que $g_{(k)}(T y_k)=y_k$. Define $z_N=y_N$ y $z_k=g_{(k)}(z_{k+1})$ hacia atrás: entonces $T z_k=z_{k+1}$. Con $e_k=|z_k-y_k|$,

$$
e_k=|g_{(k)}(z_{k+1})-g_{(k)}(Ty_k)|=\tfrac12|z_{k+1}-Ty_k|\le\tfrac12\big(e_{k+1}+\varepsilon\big).
$$

Como $e_N=0$, por inducción hacia atrás $e_k\le\varepsilon$. $\blacksquare$

∎

Es el **sombreado** (*shadowing*): la órbita calculada es «la sombra» de una órbita verdadera con **otro** punto inicial. No predice el futuro de *tu* dato, pero describe bien su comportamiento estadístico. El [lema de sombreado](https://en.wikipedia.org/wiki/Shadowing_lemma) lo extiende a sistemas hiperbólicos.

### La tienda es caótica, y el logístico también

**Teorema 10.18** (caos en la tienda y en el logístico). $T$ es caótico según Devaney en $[0,1]$, y por tanto $f_4$ también.

**Demostración · [Teorema 10.18](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-tiendacaos).** Para cada $n$, $T^n$ lleva cada intervalo **diádico** (*dyadic*, de extremos $j/2^n$) $J=[j/2^n,(j+1)/2^n]$ linealmente sobre todo $[0,1]$ (inducción: $T$ lleva un diádico de nivel $n$ sobre uno de nivel $n-1$). Todo abierto no vacío $U$ contiene un $J$ para $n$ grande. *Transitividad:* $T^n(U)\supseteq T^n(J)=[0,1]$, que corta a cualquier $V$. *Periódicos densos:* la función $T^n(y)-y$ cambia de signo en $J$ (o se anula en un extremo), porque $T^n(J)=[0,1]\supseteq J$; por el [valor intermedio](https://aaramirez.github.io/mate-analisis-real/05-continuidad.html) hay un punto fijo de $T^n$ en $J$. *Sensibilidad:* se sigue del [Teorema 10.11](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-banks), o directamente: $T^n(J)=[0,1]$, así que hay dos puntos de $J$ cuyas imágenes distan $1$. Por el [Teorema 10.15](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-conj) y la [Proposición 10.14](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-preserva), $f_4$ hereda las tres propiedades. $\blacksquare$

∎

**Teorema 10.19** (el exponente del logístico con r = 4). Para casi todo $x_0\in[0,1]$ (salvo un conjunto de medida cero) el exponente de Lyapunov de $f_4$ es $\ln2$.

**Demostración · [Teorema 10.19](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-ln2).** Sea $x_0=h(y_0)$. De $f_4^n\circ h=h\circ T^n$ y la regla de la cadena, si $y_0$ no es un número diádico (un conjunto numerable, de medida cero),

$$
|(f_4^n)'(x_0)|=\frac{h'(y_n)}{h'(y_0)}\,2^n,\qquad h'(y)=\tfrac\pi2\operatorname{sen}(\pi y),
$$

de modo que $\frac1n\ln|(f_4^n)'(x_0)|=\ln2+\frac1n\ln\operatorname{sen}(\pi y_n)-\frac1n\ln\operatorname{sen}(\pi y_0)$. Falta ver que $\frac1n\ln\operatorname{sen}(\pi y_n)\to0$. La tienda conserva la [medida de Lebesgue](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html) (la preimagen de un intervalo son dos intervalos de la mitad de longitud), así que $\{y_0:\operatorname{sen}(\pi y_n)<e^{-\varepsilon n}\}$ mide lo mismo que $\{y:\operatorname{sen}(\pi y)<e^{-\varepsilon n}\}$. Como $\operatorname{sen}(\pi y)\ge2\min(y,1-y)$, ese conjunto mide a lo sumo $e^{-\varepsilon n}$. La suma sobre $n$ converge, y por el lema de Borel-Cantelli casi todo $y_0$ cumple $\operatorname{sen}(\pi y_n)\ge e^{-\varepsilon n}$ desde cierto $n$. Como vale para todo $\varepsilon>0$ (basta $\varepsilon=1/m$), el término tiende a $0$. $\blacksquare$

∎

«Casi todo» importa: el punto fijo $0$ tiene $\lambda=\ln|f_4'(0)|=\ln4$, y una órbita que pase exactamente por $x=\tfrac12$ tiene $\lambda=-\infty$. Los ciclos distintos de $0$ dan exactamente $\ln2$: el de período 2, $(5\pm\sqrt5)/8$, tiene multiplicador $-4$, y $\tfrac12\ln4=\ln2$.

## Dinámica simbólica: el desplazamiento

Para entender una órbita caótica de la tienda basta anotar, en cada paso, en qué mitad está: $0$ si $y\le\tfrac12$ y $1$ si no. Ese registro es el **itinerario** (*itinerary*). La **dinámica simbólica** (*symbolic dynamics*) estudia esas sucesiones.

**Definición 10.20** (el desplazamiento). $\Sigma_2$ es el conjunto de sucesiones $s=(s_0,s_1,s_2,\dots)$ de ceros y unos, con la distancia $d(s,t)=\sum_{i\ge0}|s_i-t_i|/2^i$. El **desplazamiento** (*shift*) $\sigma:\Sigma_2\to\Sigma_2$ borra el primer símbolo: $\sigma(s_0,s_1,s_2,\dots)=(s_1,s_2,\dots)$.

**Lema 10.21** (cerca significa que empiezan igual). Si $s_i=t_i$ para $i\le n$, entonces $d(s,t)\le 2^{-n}$. Si $d(s,t)<2^{-n}$, entonces $s_i=t_i$ para $i\le n$.

**Demostración · [Lema 10.21](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-cerca).** Lo primero es $\sum_{i>n}2^{-i}=2^{-n}$. Para lo segundo, si $s_i\ne t_i$ con $i\le n$, ya ese término vale $2^{-i}\ge2^{-n}$. $\blacksquare$

∎

**Teorema 10.22** (el desplazamiento es caótico según Devaney). $\sigma$ es continuo y caótico en $\Sigma_2$.

**Demostración · [Teorema 10.22](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-shiftcaos).** *Continuo:* si $d(s,t)<2^{-(n+1)}$ coinciden hasta $n+1$, y $\sigma s,\sigma t$ hasta $n$. *Periódicos densos:* dado $s$ y $n$, la sucesión que repite el bloque $s_0\dots s_n$ es periódica y coincide con $s$ hasta $n$, así que dista de $s$ a lo sumo $2^{-n}$. *Transitividad:* sea $w$ la sucesión que escribe todas las palabras finitas una tras otra, $0\,1\,00\,01\,10\,11\,000\,001\dots$ Dado $s$ y $n$, la palabra $s_0\dots s_n$ aparece en $w$ en alguna posición $m$, y $\sigma^m w$ coincide con $s$ hasta $n$: la órbita de $w$ es densa, y $\Sigma_2$ no tiene puntos aislados (se aplica la [Proposición 10.9](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-orbitadensa)). *Sensibilidad:* con $\delta=\tfrac12$. Dado $s$ y $n$, toma $t$ que coincide con $s$ hasta $n$ y difiere en el índice $n+1$; entonces $\sigma^{n+1}s$ y $\sigma^{n+1}t$ difieren en el primer símbolo y distan al menos $1>\delta$. $\blacksquare$

∎

La sensibilidad aquí es transparente: conocer $n$ símbolos no dice nada del $n+1$.

*Diagrama: **El árbol de itinerarios.** Cuatro niveles de la tienda. Los dos colores alternan solo para distinguir intervalos vecinos: no significan nada más. El nivel 1 divide $[0,1]$ en dos mitades, $0$ y $1$; en cada nivel siguiente cada intervalo se parte en dos y la palabra gana una letra, en el orden reflejado: $00$, $01$, $11$, $10$. El intervalo de una palabra de $n$ letras mide $2^{-n}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-8))

**Teorema 10.23** (la tienda es un desplazamiento pegado). Existe una función continua y sobreyectiva $\pi:\Sigma_2\to[0,1]$ con $\pi\circ\sigma=T\circ\pi$, donde $\pi(s)$ es el único punto $y$ con $T^k y\in I_{s_k}$ para todo $k$, con $I_0=[0,\tfrac12]$ e $I_1=[\tfrac12,1]$.

**Demostración · [Teorema 10.23](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-semi).** Sea $J(s_0\dots s_n)=\{y:T^k y\in I_{s_k},\,k\le n\}$. Se cumple $J(s_0\dots s_n)=I_{s_0}\cap T^{-1}\big(J(s_1\dots s_n)\big)$. Como $T$ lleva $I_{s_0}$ linealmente sobre $[0,1]$ con pendiente $\pm2$, por inducción es un intervalo cerrado de longitud $2^{-(n+1)}$. Están encajados, así que su intersección es un único punto: ese es $\pi(s)$. *Continua:* si $s,t$ coinciden hasta $n$, $\pi(s),\pi(t)$ están en el mismo intervalo de longitud $2^{-(n+1)}$. *Sobreyectiva:* dado $y$, elige $s_k$ con $T^k y\in I_{s_k}$; entonces $\pi(s)=y$. *Conmuta:* $T^k(T\pi s)=T^{k+1}\pi s\in I_{s_{k+1}}=I_{(\sigma s)_k}$, así que $T\pi s=\pi\sigma s$. $\blacksquare$

∎

No es una conjugación: $\pi$ no es inyectiva. El punto $\tfrac12$ tiene dos itinerarios, $0\,1\,0\,0\,0\dots$ y $1\,1\,0\,0\,0\dots$, porque $\tfrac12$ es frontera. Una función así se llama **semiconjugación** (*semiconjugacy*). Aun así transfiere la mezcla y el orden: la imagen de una órbita densa es densa, la de un punto periódico es periódica, y la imagen de un conjunto denso es densa (por ser $\pi$ continua y sobreyectiva).

Invertir $\pi$ es útil: dada una palabra, ¿qué punto la produce? Escribiendo $y$ en binario, $y=0{,}b_1b_2b_3\dots$, el primer símbolo es $b_1$ y la regla de la tienda da $s_k=b_{k+1}\oplus b_k$ (la suma módulo 2). Despejando,

$$
b_{k+1}=s_0\oplus s_1\oplus\dots\oplus s_k .\tag{10.5}
$$

Es el **código de Gray** (*Gray code*) leído al revés.

> **Laboratorio interactivo: Escribe un itinerario: una lista de ceros y unos y el punto inicial que la produce**
>
> Escribe o pulsa los símbolos. La figura muestra, nivel por nivel, el intervalo de puntos que cumplen la palabra; la lectura da el punto en la tienda, el punto $h(y)$ en el logístico y comprueba el itinerario con fracciones exactas. Marca «repetir la palabra» y obtendrás un punto periódico. Prueba $100$, $011$ y «al azar».
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-5

El caos mezcla todas las historias posibles: cada sucesión de ceros y unos, como lanzar una moneda, la realiza algún punto. La [entropía](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html) de Teoría de la información mide cuánta información produce por paso: aquí, un bit.

## Período tres implica caos: el teorema de Li y Yorke y el de Sharkovskii

En 1975, Tien-Yien Li y James Yorke publicaron en *American Mathematical Monthly* «Period three implies chaos» y con ello dieron nombre al tema. La versión moderna se apoya en tres lemas.

**Lema 10.24** (cubrirse da un punto fijo). Sea $I$ un intervalo cerrado y $f$ continua en $I$ con $f(I)\supseteq I$. Entonces $f$ tiene un punto fijo en $I$.

**Demostración · [Lema 10.24](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l1).** Sea $I=[a,b]$. Hay $c,d\in I$ con $f(c)=a\le c$ y $f(d)=b\ge d$. Entonces $f(x)-x$ es $\le0$ en $c$ y $\ge0$ en $d$, y por el valor intermedio se anula entre ellos. $\blacksquare$

∎

**Lema 10.25** (recortar para cubrir justo). Si $K,L$ son intervalos cerrados y $f(K)\supseteq L$, existe un intervalo cerrado $K'\subseteq K$ con $f(K')=L$.

**Demostración · [Lema 10.25](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l2).** Sea $L=[c,d]$ (si $c=d$, basta un punto). Toma $a',b'\in K$ con $f(a')=c$, $f(b')=d$, y supón $a'<b'$ (el otro caso es simétrico). Sea $u=\sup\{x\in[a',b']:f(x)=c\}$ y $v=\inf\{x\in[u,b']:f(x)=d\}$. Entonces $f(u)=c$, $f(v)=d$, así que por el valor intermedio $f([u,v])\supseteq L$. Si algún $x\in(u,v)$ tuviera $f(x)>d$, habría un punto con valor $d$ antes de $v$; si tuviera $f(x)<c$, habría uno con valor $c$ después de $u$. Ambos contradicen la elección. Luego $f([u,v])=L$. $\blacksquare$

∎

**Lema 10.26** (un lazo de intervalos da un punto periódico). Sean $I_0,\dots,I_{n-1}$ intervalos cerrados con $I_n=I_0$ y $f(I_i)\supseteq I_{i+1}$ para $i<n$. Existe $x\in I_0$ con $f^n x=x$ y $f^i x\in I_i$ para $i<n$.

**Demostración · [Lema 10.26](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l3).** Define hacia atrás $K_n=I_0$ y, para $i=n-1,\dots,0$, un $K_i\subseteq I_i$ con $f(K_i)=K_{i+1}$: existe por el [Lema 10.25](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l2) porque $f(I_i)\supseteq I_{i+1}\supseteq K_{i+1}$. Entonces $f^n(K_0)=I_0\supseteq K_0$, y el [Lema 10.24](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l1) aplicado a $f^n$ da $x\in K_0$ con $f^n x=x$. Además $f^i x\in K_i\subseteq I_i$. $\blacksquare$

∎

**Teorema 10.27** (período 3 implica todos los períodos). Si $f$ es continua en un intervalo $J$ y tiene una órbita de período $3$, entonces tiene puntos de período $n$ para todo $n\ge1$.

**Demostración · [Teorema 10.27](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-periodo3).** Sean $a<b<c$ los puntos de la órbita. $f$ los permuta cíclicamente: $a\to b\to c\to a$ o $a\to c\to b\to a$. El segundo caso es el primero visto en el espejo $x\mapsto-x$, así que basta $f(a)=b$, $f(b)=c$, $f(c)=a$. Sean $A=[a,b]$ y $B=[b,c]$. Como $f(a)=b$ y $f(b)=c$, $f(A)\supseteq B$. Como $f(b)=c$ y $f(c)=a$, $f(B)\supseteq[a,c]=A\cup B$. Es decir, $A$ cubre a $B$, y $B$ cubre a $A$ y a sí mismo.

**$n=1$:** $B$ cubre a $B$: hay punto fijo. **$n=2$:** el lazo $A\to B\to A$ da $x\in A$ con $f^2x=x$ y $fx\in B$. Si $fx=x$, sería $x\in A\cap B=\{b\}$, que no es fijo; luego el período es $2$. **$n=3$:** es la órbita dada. **$n\ge4$:** el lazo $I_0=\dots=I_{n-2}=B$, $I_{n-1}=A$, $I_n=B$ (usa $B\to B$, $n-2$ veces; $B\to A$ y $A\to B$) da $x$ con $f^n x=x$, $f^i x\in B$ para $i\le n-2$ y $f^{n-1}x\in A$. Falta ver que el período no es menor. Si $x$ tuviera período $m<n$, como $m$ divide a $n$, $m\le n/2\le n-2$, así que $f^{n-1}x=f^j x$ para algún $j\le m-1\le n-2$, y por tanto está en $B$. Entonces $f^{n-1}x\in A\cap B=\{b\}$ y $x=f^n x=f(b)=c$. Pero entonces $fx=a\notin B$, aunque $1\le n-2$. Contradicción. $\blacksquare$

∎

*Diagrama: **El grafo de cubrimiento.** Sobre la recta, los tres puntos $a<b<c$ y los intervalos $A$ y $B$. Debajo, el grafo con dos nodos: una flecha $A\to B$, otra $B\to A$ y un lazo en $B$. Cada camino cerrado del grafo es un punto periódico: el lazo de largo $n$ da período $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-9))

El artículo de Li y Yorke prueba más: con hipótesis un poco más débiles que una órbita de período 3 ($f^3a\le a<fa<f^2a$ o al revés) existe además un conjunto **no numerable** $S$ ([numerabilidad](https://aaramirez.github.io/mate-analisis-real/02-numerabilidad.html)) sin puntos periódicos, tal que para $p\ne q$ en $S$ las órbitas se acercan infinitas veces y se separan infinitas veces:

$$
\liminf_{n\to\infty}|f^n p-f^n q|=0,\qquad\limsup_{n\to\infty}|f^n p-f^n q|>0.
$$

Once años antes, en 1964, Oleksandr Sharkovskii había probado algo más fino, que se supo en Occidente después.

**Teorema 10.28** (Sharkovskii). Ordena los naturales así: $3\succ5\succ7\succ\dots\succ2\cdot3\succ2\cdot5\succ\dots\succ4\cdot3\succ4\cdot5\succ\dots\succ2^3\succ2^2\succ2\succ1$. Si $f$ es continua en un intervalo y tiene un punto de período $m$, también tiene puntos de todo período $n$ posterior a $m$ en este orden. Además, para cada «cola» del orden hay un mapa continuo del intervalo con exactamente esos períodos.

La demostración es [más larga](https://arxiv.org/pdf/1702.07964) y combina grafos como el anterior. El período $3$ encabeza el orden: por eso lo implica todo. Y el teorema es del **intervalo**: una rotación del círculo por $120°$ tiene todos sus puntos de período $3$ y ninguno de otro período.

*Diagrama: **El orden de Sharkovskii.** Filas de arriba abajo: los impares $3,5,7,9,\dots$; los dobles $6,10,14,\dots$; los cuádruples $12,20,28,\dots$; y al final las potencias de dos en orden decreciente, hasta $1$. Una flecha descendente: si hay período $m$, hay todo lo que viene después.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-10))

### Qué no dice «período tres implica caos»

Cuidado con la frase. El logístico tiene una órbita de período $3$ estable desde $r=1+\sqrt8=3{,}828427$ hasta $r\approx3{,}841499$, donde se duplica. En $r=3{,}83$ hay, por el [Teorema 10.27](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-periodo3), ciclos de **todos** los períodos; pero casi todo punto termina en el ciclo estable de 3 ($0{,}156149\to0{,}504666\to0{,}957417$), con exponente $-0{,}3697$. Los demás ciclos son inestables y el conjunto revuelto existe, pero es de medida cero: no lo ve el experimento. El teorema habla de **existencia** de una dinámica complicada, no de que el **atractor** sea caótico. Es un caso distinto de la definición de Devaney, donde el caos es de un conjunto entero.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula el exponente de Lyapunov del punto fijo $x^*=1-1/r$ del logístico con $r=2{,}8$ y el del ciclo de período 2 con $r=3{,}2$ (multiplicador $4+2r-r^2$).

**Pista.** Usa la [Proposición 10.5](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-ciclo): el multiplicador, repartido en los $p$ pasos.

**Solución.** $f'(x^*)=2-r=-0{,}8$, así que $\lambda=\ln0{,}8=-0{,}2231$. Con $r=3{,}2$, el multiplicador es $4+6{,}4-10{,}24=0{,}16$, así que $\lambda=\tfrac12\ln0{,}16=-0{,}9163$.

**Ejercicio 10.2** ★☆☆. Con $\lambda=\ln2$, un dato con error $10^{-16}$ (el redondeo de doble precisión) y tolerancia $0{,}1$, ¿cuántos pasos puedes predecir?

**Pista.** Usa [(10.3)](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#eq:sd10-horizonte).

**Solución.** $n^*\approx\ln(10^{15})/\ln2\approx49{,}8$: unos 50 pasos. Con un instrumento un millón de veces mejor, unos 20 pasos más.

**Ejercicio 10.3** ★★☆. Demuestra que $f(x)=2x$ en $\mathbb R$ es sensible pero no transitivo.

**Pista.** Busca dos abiertos que nunca se conecten.

**Solución.** Sensible: $|f^n x-f^n y|=2^n|x-y|\to\infty$ si $y\ne x$. No transitivo: si $U=(1,2)$ y $V=(-2,-1)$, $f^n(U)=(2^n,2^{n+1})$ es positivo y nunca corta a $V$.

**Ejercicio 10.4** ★★☆. Encuentra el punto de la tienda cuyo itinerario repite $011$ y comprueba su órbita.

**Pista.** Repite la palabra y calcula los bits con la suma módulo 2; luego itera la tienda y cuenta cuántos pasos tarda en volver.

**Solución.** La palabra $011$ tiene un número par de unos, así que los bits $b$ repiten con período 3: $b=0,1,0$, es decir $y=0{,}\overline{010}_2=2/7$. Órbita: $2/7\to4/7\to6/7\to2/7$, con itinerario $0,1,1$. Para $100$, con un número impar de unos, los bits se repiten cada $6$ símbolos ($b=1,1,1,0,0,0$): $y=0{,}\overline{111000}_2=56/63=8/9$. Pero el punto vuelve en $3$ pasos, no en $6$: $8/9\to2/9\to4/9\to8/9$, con itinerario $1,0,0$.

**Ejercicio 10.5** ★★☆. Demuestra que $T^n$ tiene exactamente $2^n$ puntos fijos en $[0,1]$.

**Pista.** $T^n$ es lineal en cada diádico de nivel $n$, con imagen $[0,1]$ y pendiente $\pm2^n$.

**Solución.** En cada uno de los $2^n$ intervalos diádicos, $T^n(y)-y$ es lineal con pendiente $\pm2^n-1\ne0$, y cambia de signo o se anula en un extremo: un punto fijo por intervalo. Dos intervalos vecinos comparten un extremo, que sería fijo solo si $T^n$ valiera allí $y$; en un extremo $j/2^n$ interior $T^n$ vale $0$ o $1$, así que no lo es. Los extremos $0$ (fijo) y $1$ (no fijo) no se cuentan dos veces. Total, $2^n$.

**Ejercicio 10.6** ★★☆. El logístico con $r=4$ tiene $\lambda=\ln4$ en el punto fijo $0$, pero la tienda conjugada tiene $\lambda=\ln2$ en el suyo. ¿Por qué no contradice la conjugación?

**Pista.** Mira $h'(0)$.

**Solución.** La conjugación conserva los multiplicadores de un ciclo si $h$ es derivable con derivada no nula en él: derivando $f\circ h=h\circ T$ queda $f'(h y)h'(y)=h'(Ty)T'(y)$, y en un ciclo los $h'$ se cancelan. Pero $h'(0)=0$. Cerca de $0$, $h(y)\approx(\pi y/2)^2$: duplicar $y$ cuadruplica $x$.

**Ejercicio 10.7** ★★★. Demuestra que si $f:\mathbb R\to\mathbb R$ es continua y tiene un ciclo de período 2, entonces tiene un punto fijo.

**Pista.** Con el ciclo $\{a,b\}$, mira $f(x)-x$ en $a$ y en $b$.

**Solución.** Sea $a<b$ con $f(a)=b$ y $f(b)=a$. Entonces $f(a)-a=b-a>0$ y $f(b)-b=a-b<0$: por el valor intermedio hay $x\in(a,b)$ con $f(x)=x$. Es el caso $2\succ1$ de Sharkovskii.

**Ejercicio 10.8** ★★★. Sea $\mathcal O$ una órbita de período 3 del logístico de $r=4$. Usando el lazo $A\to B\to B\to\dots$ del [Teorema 10.27](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-periodo3), explica por qué hay al menos un punto de período 5.

**Pista.** Con $n=5$ el lazo es $B,B,B,B,A$ y el período es 5 porque $m$ tendría que dividir a 5.

**Solución.** El lazo da $x$ con $f^5x=x$. Su período divide a $5$, así que es $1$ o $5$. Si fuera fijo, $x=f^4x\in A\cap B=\{b\}$, pero $b$ no es fijo. Luego el período es $5$.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿es caos?

```
Descríbeme un sistema (una rotación, x → 2x, x → 2x módulo 1, el logístico con distintos r, una mesa de billar) sin decir si es caótico. Yo responderé qué condiciones de Devaney cumple y por qué. Corrige cada condición por separado y señala si confundo sensibilidad con caos.
```

### Prompt para la IA: Revisa mi demostración del «período tres»

```
Voy a escribir con mis palabras cómo un grafo de intervalos A → B, B → A, B → B da puntos de cada período. Señala el primer paso sin justificar, en especial el que asegura que el período es el mínimo, sin darme la demostración completa.
```

## La idea clave

El caos no es azar: la regla es exacta, pero dos estados casi iguales se separan a un ritmo medido por $\lambda$, y la información inicial se agota. Lo que sobrevive es la forma del conjunto y sus estadísticas, y en la tienda, un itinerario que puede ser cualquiera. **Caos es determinismo con sensibilidad: el error inicial crece exponencialmente y acaba con la predicción.**

## Pruébate

### Pruébate

- **¿Qué significa sensibilidad a las condiciones iniciales?**
  Respuesta: Hay una constante $\delta$ tal que, en todo entorno de todo punto, algún vecino termina a más de $\delta$.
- **¿Qué signo tiene $\lambda$ en un ciclo estable y en el logístico con $r=4$?**
  Respuesta: Negativo en el ciclo; $\ln2>0$ para casi todo punto con $r=4$.
- **Si mejoras la precisión diez veces, ¿cuánto crece el horizonte?**
  Respuesta: Se le suman $\ln10/\lambda$ pasos; no se multiplica.
- **¿Por qué la tienda en punto flotante cae a cero?**
  Respuesta: Los números son fracciones binarias y cada paso pierde un bit, sin redondeo que lo reponga.
- **¿Cuál de las tres condiciones de Devaney sobra y bajo qué hipótesis?**
  Respuesta: La sensibilidad, si $X$ es infinito y $f$ continua con transitividad y periódicos densos.
- **¿Por qué hay ciclos de todos los períodos en $r=3{,}83$ y no se ve caos?**
  Respuesta: Porque son inestables y casi todo punto va al ciclo estable de 3.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema ergódico de Birkhoff y por qué justifica calcular $\lambda$ promediando a lo largo de una sola órbita?
   Pista: busca «Birkhoff ergodic theorem» y «invariant density logistic map».
2. ¿Cuál es la densidad invariante del logístico con $r=4$ y qué tiene que ver con $h$?
   Pista: busca «arcsine distribution logistic map».
3. ¿Qué es la derivada schwarziana y qué dice sobre cuántos ciclos estables puede tener el logístico?
   Pista: busca «Schwarzian derivative Singer theorem».
4. ¿Por qué un generador pseudoaleatorio hecho con un mapa caótico no sirve para criptografía?
   Pista: busca «chaos-based cryptography weaknesses» y mira [Criptografía](https://aaramirez.github.io/criptografia/temario.html).
5. ¿Cómo se calcula el espectro de Lyapunov de un sistema de varias dimensiones y qué es el algoritmo de Benettin?
   Pista: busca «Lyapunov spectrum» y «Benettin algorithm».

## Para saber más

### Para saber más

- [Chaos theory](https://en.wikipedia.org/wiki/Chaos_theory) · panorama con historia y definiciones, en inglés
- [Butterfly effect](https://en.wikipedia.org/wiki/Butterfly_effect) · el episodio de Lorenz de 1961 y la charla de 1972, en inglés
- [Lyapunov exponent](https://en.wikipedia.org/wiki/Lyapunov_exponent) · definición en varias dimensiones, en inglés
- [Tent map](https://en.wikipedia.org/wiki/Tent_map) · el mapa de la tienda y sus propiedades, en inglés
- [Dyadic transformation](https://en.wikipedia.org/wiki/Dyadic_transformation) · el mapa que dobla y por qué pierde bits en la computadora, en inglés
- [Symbolic dynamics](https://en.wikipedia.org/wiki/Symbolic_dynamics) · itinerarios y desplazamientos, en inglés
- [Sharkovskii's theorem](https://en.wikipedia.org/wiki/Sharkovskii%27s_theorem) · enunciado, recíproco y ejemplos, en inglés
- [A simple proof of Sharkovsky's theorem](https://arxiv.org/pdf/1702.07964) · una demostración legible, en inglés
- [Ensemble forecasting at ECMWF](https://www.ecmwf.int/en/newsletter/153/meteorology/25-years-ensemble-forecasting-ecmwf) · veinticinco años de pronósticos por conjuntos, en inglés

---

# El sistema de Lorenz: convección, el atractor extraño y el mapa de Lorenz

*Una olla de agua calentada desde abajo empieza a girar en rollos, y a partir de cierto calor los rollos cambian de sentido sin ningún orden. En 1963 Edward Lorenz redujo ese fenómeno a tres ecuaciones y encontró en ellas un movimiento que no se repite y no se puede predecir. Este capítulo deduce el modelo, demuestra que el volumen se contrae, que las órbitas quedan acotadas y cuándo se pierde la estabilidad de los puntos fijos, recorre el camino al caos, dibuja el atractor extraño, extrae de él un mapa de una variable que se parece a la tienda y termina con la rueda hidráulica caótica y la sincronización de dos sistemas de Lorenz.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html.

El material de Matemática está en proceso de curado: puede tener errores.

Pon una olla con agua a calentar. Mientras el fuego es suave, el calor atraviesa el agua sin que esta se mueva. Al subirlo, el agua del fondo se vuelve más liviana, sube por un lado, se enfría arriba y baja por el otro: se arman **rollos de convección** (*convection rolls*). Con más calor los rollos se vuelven inestables: el sentido de giro cambia, a veces tras una vuelta y a veces tras diez, sin ningún orden que se pueda anotar.

En 1963, Edward Lorenz, meteorólogo del MIT, quiso entender si el tiempo atmosférico se puede predecir a largo plazo. Redujo la convección a **tres ecuaciones** y las integró en una computadora: sin azar alguno, la solución nunca repetía su camino. El capítulo recorre ese modelo con la geometría del curso. Los dibujos usan la leyenda del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): estable, lleno y verde; inestable, hueco y naranja; silla, hueca con cruz. El caos mismo, con su definición y el exponente de Lyapunov, es del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html).

## Lorenz en 1963: de la convección a tres ecuaciones

> **Imagínalo así.** Una sopa en una olla ancha. Abajo, el fuego; arriba, el aire frío. Si el fuego es chico, la sopa está quieta y el calor pasa de una capa a la siguiente, como un balde que se pasa de mano en mano. Con más fuego esa cadena de manos no alcanza y el líquido mismo se pone a transportar el calor: sube por un lado y baja por el otro.

El problema físico se llama **convección de Rayleigh y Bénard** (*Rayleigh-Bénard convection*): una capa de fluido de altura $H$ entre dos placas, la de abajo mantenida $\Delta T$ más caliente que la de arriba. Dos números gobiernan el comportamiento. El **número de Prandtl** (*Prandtl number*), $\sigma=\nu/\kappa$, compara la viscosidad $\nu$ del fluido con la rapidez $\kappa$ con que difunde el calor (para el agua es cerca de 7). El **número de Rayleigh** (*Rayleigh number*), $\mathrm{Ra}$, crece con $\Delta T$ y con $H^3$ y mide cuánto empuja el calentamiento frente a lo que frenan la viscosidad y la difusión. Por debajo de un valor crítico $\mathrm{Ra}_c$ el fluido está quieto; por encima giran los rollos.

Las ecuaciones de un fluido (Navier-Stokes y calor, con la aproximación de Boussinesq) son ecuaciones en derivadas parciales: el estado es una función de $x$, $z$ y el tiempo, con infinitas variables. Lorenz partió de un desarrollo en modos que había propuesto Barry Saltzman en 1962 y se quedó con **tres** términos: una función de corriente (*stream function*) y una temperatura dadas por

$$
\begin{aligned}
\psi&\propto X(t)\,\operatorname{sen}\tfrac{\pi a x}{H}\operatorname{sen}\tfrac{\pi z}{H},\\
\theta&\propto Y(t)\cos\tfrac{\pi a x}{H}\operatorname{sen}\tfrac{\pi z}{H}-Z(t)\operatorname{sen}\tfrac{2\pi z}{H}.
\end{aligned}
$$

Al sustituir en las ecuaciones del fluido y despreciar todo lo demás, el movimiento de todo el fluido queda descrito por tres números que cambian con el tiempo.

*Diagrama: **De la olla a tres variables.** Una capa de fluido calentada desde abajo forma dos rollos que giran en sentidos contrarios; $X$ mide la intensidad del giro, $Y$ la diferencia de temperatura entre lo que sube y lo que baja y $Z$ cuánto se aparta de una recta la temperatura según la altura.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-1))

**Definición 11.1** (el sistema de Lorenz). Con $\sigma,\rho,\beta>0$, el **sistema de Lorenz** (*Lorenz system*) es

$$
\begin{aligned}
x'&=\sigma\,(y-x),\\
y'&=x\,(\rho-z)-y,\\
z'&=xy-\beta z.
\end{aligned}\tag{11.1}
$$

Aquí $x$, $y$, $z$ son $X$, $Y$, $Z$ del diagrama con el tiempo reescrito, $\sigma$ es el número de Prandtl, $\rho=\mathrm{Ra}/\mathrm{Ra}_c$ es el **número de Rayleigh relativo** y $\beta=4/(1+a^2)$ depende de la forma de los rollos.

Lorenz tomó $a^2=\tfrac12$, para lo que $\beta=\tfrac83$ y $\mathrm{Ra}_c=27\pi^4/4\approx657{,}5$, y eligió $\sigma=10$. Entonces $\rho=1$ es el umbral de la convección, y $\rho=28$ es el valor de su célebre simulación.

**Observación 11.2** (La galería). **El sistema de Lorenz** (entra aquí; vuelve en el [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html) y en el [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html), con Takens y SINDy): [(11.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-lorenz) con $\sigma=10$, $\beta=\tfrac83$, $\rho=28$. En este capítulo $\rho$ es el **parámetro** y no el radio en polares de los caps. 4 y 7.

El modelo es una versión drástica del fluido real: describe bien la convección cerca del umbral y mal muy por encima, pero es el ejemplo más pequeño de caos en un flujo. Lorenz lo publicó en «Deterministic nonperiodic flow» (*Journal of the Atmospheric Sciences*, 1963).

## Propiedades simples: simetría, contracción del volumen y puntos fijos

Antes de simular, se pueden demostrar cosas con papel. El método es el de siempre en R³, y el resto de la sección sigue sus cuatro primeros pasos.

*Diagrama: **Cómo estudiar un flujo de tres ecuaciones.** Divergencia, puntos fijos, jacobiano con Routh y Hurwitz, región atrapante; después, por simulación, el parámetro y las medidas del caos.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-5))

**Simetría.** Si $(x(t),y(t),z(t))$ resuelve [(11.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-lorenz), también lo hace $(-x(t),-y(t),z(t))$: al cambiar $(x,y)$ por $(-x,-y)$ cada ecuación se multiplica por $-1$ en los dos lados (la tercera, $z'=xy-\beta z$, no cambia). El sistema es simétrico respecto del eje $z$. Además, ese eje es invariante: si $x=y=0$, entonces $x'=y'=0$ y $z'=-\beta z$, así que $z(t)=z(0)e^{-\beta t}$ cae al origen.

### El volumen se contrae

**Teorema 11.3** (contracción del volumen). La divergencia de [(11.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-lorenz) es constante: $\nabla\cdot\mathbf f=-(\sigma+1+\beta)$. Por eso, el volumen de una región $D$ llevada por el flujo $\varphi_t$ se multiplica por $e^{-(\sigma+1+\beta)t}$: $\operatorname{vol}\varphi_t(D)=\operatorname{vol}(D)\,e^{-(\sigma+1+\beta)t}$.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#sd11-volumen).** $\partial_x[\sigma(y-x)]=-\sigma$, $\partial_y[x(\rho-z)-y]=-1$ y $\partial_z[xy-\beta z]=-\beta$. Por el teorema del cambio de variables, $\operatorname{vol}\varphi_t(D)=\int_D\det D\varphi_t(\mathbf x)\,d\mathbf x$. La matriz $M(t)=D\varphi_t(\mathbf x)$ resuelve la ecuación variacional $M'=D\mathbf f(\varphi_t(\mathbf x))\,M$, $M(0)=I$, y para una ecuación así $(\det M)'=\operatorname{tr}\big(D\mathbf f\big)\det M$ (fórmula de Jacobi). Como $\operatorname{tr}D\mathbf f=\nabla\cdot\mathbf f=-(\sigma+1+\beta)$ no depende del punto, $\det M(t)=e^{-(\sigma+1+\beta)t}$, y se integra sobre $D$. $\blacksquare$

∎

Con $\sigma=10$ y $\beta=\tfrac83$, $\sigma+1+\beta=13{,}666667$: en una unidad de tiempo el volumen se multiplica por $e^{-13{,}666667}=1{,}16\cdot10^{-6}$. Una nube de condiciones iniciales ocupa en un instante una millonésima parte de lo que ocupaba. El [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html) vio el caso $\nabla\cdot\mathbf f=0$ (Liouville), en el que el volumen se conserva y no hay atractores.

> **Laboratorio interactivo: Una nube que se aplasta: 2000 condiciones iniciales, su volumen y su reparto en el atractor**
>
> Dos mil puntos parten dentro de una esfera pequeña. Con «Animar», la nube se estira, se pliega y se reparte sobre las dos alas, mientras la lectura da el volumen que obliga la divergencia. Prueba radios iniciales de $0{,}1$ y de $5$: ¿cuánto tarda la nube en dejar de parecerse a una esfera?
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-lab-1

### Los puntos fijos

**Proposición 11.4** (puntos fijos). El origen es punto fijo para todo $\rho$. Si $\rho>1$ hay además dos, $C_\pm=\big(\pm\sqrt{\beta(\rho-1)},\,\pm\sqrt{\beta(\rho-1)},\,\rho-1\big)$. Si $\rho\le1$ el origen es el único.

**Demostración · [Proposición 11.4](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#sd11-fijos).** De $x'=0$ sale $y=x$. Con eso, $y'=0$ da $x(\rho-z)=x$, es decir $x=0$ o $z=\rho-1$. Si $x=0$, entonces $y=0$ y $z'=0$ da $z=0$. Si $z=\rho-1$, $z'=0$ da $x^2=\beta z=\beta(\rho-1)$, que tiene solución real solo si $\rho\ge1$, y es única módulo signo si $\rho>1$. $\blacksquare$

∎

Con $\rho=28$: $C_\pm=(\pm8{,}485281,\pm8{,}485281,27)$. En $\rho=1$ el origen deja de ser el único: es una **horquilla supercrítica** del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html), con la simetría que ya se vio.

El jacobiano en el origen es $\begin{pmatrix}-\sigma&\sigma&0\\\rho&-1&0\\0&0&-\beta\end{pmatrix}$. Sus valores propios son $-\beta$ y las raíces de $\lambda^2+(\sigma+1)\lambda+\sigma(1-\rho)=0$. Su producto es $\sigma(1-\rho)$: si $\rho<1$ hay dos con parte real negativa, y si $\rho>1$ el producto es negativo y una raíz es positiva. Con $\rho=28$: $11{,}827723$, $-2{,}666667$ y $-22{,}827723$. El origen es una **silla** con una dirección inestable, la de $(1,\,2{,}182772,\,0)$.

**Teorema 11.5** (el origen es globalmente estable si ρ < 1). Si $0<\rho<1$, toda órbita de [(11.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-lorenz) tiende al origen.

**Demostración · [Teorema 11.5](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#sd11-origen).** Sea $V=\dfrac{x^2}{\sigma}+y^2+z^2$, definida positiva y con $V\to\infty$ al irse el punto al infinito. Calculando,

$$
\begin{aligned}
V'&=2x(y-x)+2y(\rho x-xz-y)+2z(xy-\beta z)\\
&=-2\big[x^2-(1+\rho)xy+y^2+\beta z^2\big],
\end{aligned}
$$

porque los términos $\mp2xyz$ se cancelan. La forma cuadrática $x^2-(1+\rho)xy+y^2$ es definida positiva si y solo si $(1+\rho)^2<4$, es decir, si $\rho<1$. Entonces $V'<0$ salvo en el origen y el [teorema de Lyapunov](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html), con $V$ propia, da estabilidad asintótica global. $\blacksquare$

∎

### Las órbitas están acotadas

**Teorema 11.6** (región atrapante). Sea $W=x^2+y^2+(z-\sigma-\rho)^2$ y $\mu=\min(2\sigma,2,\beta)$. Para todo $c>c_0=\beta(\sigma+\rho)^2/\mu$, la bola $B_c=\{W\le c\}$ es **región atrapante** (*trapping region*): una órbita que entra en ella no sale, y toda órbita entra.

**Demostración · [Teorema 11.6](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#sd11-atrapante).** Con $w=z-\sigma-\rho$, los términos cruzados se cancelan:

$$
\begin{aligned}
W'&=2\sigma xy-2\sigma x^2+2\rho xy-2y^2-2xyz+2w\,(xy-\beta z)\\
&=-2\sigma x^2-2y^2-2\beta\,w\,(w+\sigma+\rho),
\end{aligned}
$$

usando $2w\,xy=2xyz-2(\sigma+\rho)xy$. Ahora $-2\beta(\sigma+\rho)w\le\beta w^2+\beta(\sigma+\rho)^2$ (desigualdad $2ab\le a^2+b^2$), así que

$$
\begin{aligned}
W'&\le-2\sigma x^2-2y^2-\beta w^2+\beta(\sigma+\rho)^2\\
&\le-\mu\,W+Q,\qquad Q=\beta(\sigma+\rho)^2 .
\end{aligned}
$$

Si $W=c>c_0$, $W'\le-\mu c+\mu c_0<0$: sobre el borde el campo apunta hacia adentro y $B_c$ es invariante hacia adelante. Fuera de ella, la desigualdad lineal $W'\le-\mu W+Q$ da $W(t)\le e^{-\mu t}W(0)+\tfrac Q\mu(1-e^{-\mu t})$, que tiende a $Q/\mu=c_0$ cuando $t\to\infty$: toda órbita acaba dentro de $B_c$. $\blacksquare$

∎

*Diagrama: **Una esfera que atrapa.** Corte $y=0$ con $\rho=28$: $c_0=1925{,}3$ (radio $43{,}9$ alrededor de $z=38$). Sobre la esfera el flujo apunta hacia adentro; la elipse es el único lugar donde $W$ puede crecer.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-6))

Con $\rho=28$, $c_0=1925{,}3$ y sobre el atractor el máximo de $W$ es de unos $1300$ en una corrida larga: la cota es generosa, pero las órbitas **no se escapan al infinito**.

**Proposición 11.7** (volumen cero). El conjunto $A=\bigcap_{t\ge0}\varphi_t(B_c)$ es compacto, invariante, atrae a toda órbita y tiene volumen cero.

**Demostración · [Proposición 11.7](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#sd11-volcero).** $B_c$ es compacta e invariante hacia adelante, así que los $\varphi_t(B_c)$ son compactos y decrecientes, y su intersección $A$ es compacta, no vacía e invariante. Como $\varphi_{t+s}(B_c)=\varphi_t(\varphi_s(B_c))\subset\varphi_t(B_c)$, estos compactos son anidados y convergen a su intersección: si $\mathbf x\in B_c$, $\operatorname{dist}(\varphi_t(\mathbf x),A)\to0$. Toda órbita entra en $B_c$, así que se acerca a $A$. El volumen de $\varphi_t(B_c)$ es $e^{-(\sigma+1+\beta)t}\operatorname{vol}(B_c)\to0$, y $A\subset\varphi_t(B_c)$ para todo $t$. $\blacksquare$

∎

Ese $A$ es un **conjunto atrayente global**, todavía no «el atractor» del [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html), que además exige que no se pueda achicar. Para $\rho=28$ lo es, según la simulación; si $24{,}06<\rho<24{,}74$, $A$ contiene también los $C_\pm$ estables y el atractor extraño es lo que queda al quitarlos. Pero volumen cero **no** quiere decir dimensión 2: una curva, una superficie y un conjunto de dimensión $2{,}06$ tienen todos volumen cero. Cuál es su forma lo decide la sección 4.

## La bifurcación de Hopf subcrítica y el nacimiento del caos

Recién nacidos en $\rho=1$, los puntos $C_\pm$ son estables. Para que pierdan la estabilidad un par de valores propios complejos tiene que cruzar el eje imaginario: es una bifurcación de Hopf, la que el [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) ya conoce. El jacobiano en $C_\pm$ es $\begin{pmatrix}-\sigma&\sigma&0\\1&-1&\mp x_*\\\pm x_*&\pm x_*&-\beta\end{pmatrix}$ con $x_*=\sqrt{\beta(\rho-1)}$. Su polinomio característico, igual en los dos puntos, es

$$
\begin{aligned}
&\lambda^3+(\sigma+\beta+1)\lambda^2\\
&\ +\beta(\sigma+\rho)\lambda+2\sigma\beta(\rho-1)=0 .
\end{aligned}\tag{11.2}
$$

**Lema 11.8** (Routh y Hurwitz para el cúbico). Sea $p(\lambda)=\lambda^3+a_2\lambda^2+a_1\lambda+a_0$ con $a_2,a_1,a_0>0$. Todas sus raíces tienen parte real negativa si y solo si $a_2a_1>a_0$. Si $a_2a_1<a_0$ hay raíces con parte real positiva. Si $a_2a_1=a_0$, las raíces son $-a_2$ y $\pm i\sqrt{a_1}$.

**Demostración · [Lema 11.8](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#sd11-rh).** Una raíz $\lambda=i\omega$ cumple $-i\omega^3-a_2\omega^2+ia_1\omega+a_0=0$: la parte imaginaria da $\omega^2=a_1$ (o $\omega=0$, imposible porque $a_0>0$), y la real, $a_0=a_2a_1$. Entonces $p=(\lambda+a_2)(\lambda^2+a_1)$ en ese caso. Dentro del conjunto conexo $\{a_i>0,\ a_2a_1>a_0\}$ ninguna raíz toca el eje imaginario; como las raíces dependen continuamente de los coeficientes, cuántas hay con $\operatorname{Re}<0$ es constante. En el punto $a_2=a_1=3$, $a_0=1$, $p=(\lambda+1)^3$ y son tres. Para $\{a_i>0,\ a_2a_1<a_0\}$, igualmente conexo, el mismo argumento da un número constante de raíces con $\operatorname{Re}<0$, y en $\lambda^3+\lambda^2+\lambda+2$ hay una raíz real $\approx-1{,}35$ y dos con parte real $\approx0{,}17$: no son tres. $\blacksquare$

∎

En [(11.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-carac), los tres coeficientes son positivos si $\rho>1$, y $a_2a_1>a_0$ equivale, tras simplificar, a $\sigma(\sigma+\beta+3)-\rho(\sigma-\beta-1)>0$. Si $\sigma>\beta+1$ (con $\sigma=10$, $\beta=\tfrac83$ es así) esto dice $\rho<\rho_H$ con

$$
\rho_H=\frac{\sigma(\sigma+\beta+3)}{\sigma-\beta-1}=\frac{470}{19}=24{,}736842 .\tag{11.3}
$$

**Teorema 11.9** (C± pierden la estabilidad en ρ_H). Para $1<\rho<\rho_H$, $C_\pm$ son asintóticamente estables. En $\rho=\rho_H$ los valores propios son $-(\sigma+\beta+1)=-13{,}666667$ y $\pm i\omega$ con $\omega^2=\beta(\sigma+\rho_H)$, es decir $\omega=9{,}624530$. Para $\rho>\rho_H$ hay un par con parte real positiva: $C_\pm$ son inestables.

La demostración es el lema con $a_2=\sigma+\beta+1$, $a_1=\beta(\sigma+\rho)$, $a_0=2\sigma\beta(\rho-1)$. El par cruza el eje con velocidad no nula: la parte real vale $-0{,}0072$ en $\rho=24{,}5$, $0$ en $\rho_H$ y $+0{,}0374$ en $\rho=26$. Los valores propios en $\rho=28$ son $-13{,}854578$ y $0{,}093956\pm10{,}194505\,i$: la parte real positiva es pequeña y el giro, rápido, de modo que la órbita se aleja de $C_\pm$ en una espiral abierta y lenta.

**¿Supercrítica o subcrítica?** El [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) enseña a decidirlo con el coeficiente de Lyapunov; para Lorenz ese cálculo da **subcrítica** (Marsden y McCracken, 1976). Significa que el ciclo que nace es inestable y existe del lado en que los puntos son estables. Se ve en la simulación: con $\rho=24{,}5$, una órbita que sale de $C_++(5,0,0)$ cae a $C_+$, mientras que una que sale de $C_++(10,0,0)$ sigue vagando por las dos alas hasta el final de la corrida de 1500 unidades de tiempo. El ciclo inestable intermedio separa las dos cuencas.

*Diagrama: **Los regímenes de Lorenz.** La coordenada $x$ de los puntos fijos contra $\rho$, con $\sigma=10$ y $\beta=\tfrac83$. Las ramas estables son continuas y las inestables, de guiones; la franja gris es lo que alcanza $x$ sobre el atractor para $\rho>24{,}74$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-3))

Ahora el camino completo, con los valores de la literatura (Kaplan y Yorke, y Yorke y Yorke, 1979), que las simulaciones confirman:

- $0<\rho<1$: el origen atrae todo.
- $1<\rho<13{,}93$: casi toda órbita va a $C_+$ o a $C_-$ (las que están sobre la variedad estable del origen, al origen). Los puntos son nodos para $\rho<1{,}3456$ y focos después.
- $\rho\approx13{,}9266$: la rama inestable del origen vuelve al origen: una **órbita homoclínica** (*homoclinic orbit*), como la que el [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) vio en el plano. Al pasarla aparece un conjunto invariante con órbitas de todo tipo: una **explosión homoclínica** (*homoclinic explosion*).
- $13{,}93<\rho<24{,}06$: **caos transitorio** (*transient chaos*). La órbita da vueltas irregulares por las dos alas y acaba en $C_+$ o $C_-$. La captura tarda entre 4 y 12 unidades de tiempo con $\rho=14{,}5$ y entre 20 y 72 con $\rho=20$, según el criterio de captura y los puntos probados (con distancia menor que $0{,}5$ a $C_\pm$ y 40 puntos al azar salen máximos de 11 y 42).
- $24{,}06<\rho<24{,}74$ (el $24{,}06$ es el valor aproximado de la literatura): el caos deja de ser transitorio. El atractor extraño **convive** con $C_\pm$, que siguen siendo estables.
- $\rho>24{,}74$: solo el atractor. Con $\rho=28$ es el de Lorenz.

El caos nació antes que la Hopf: el cambio de estabilidad de $C_\pm$ solo quitó los últimos refugios. Para $\rho$ mucho mayores aparecen ventanas periódicas (*periodic windows*): con $\rho=100$ los máximos de $z$ repiten tres valores y con $\rho=160$ dos. Con $\rho=200$ vuelve el desorden.

> **Laboratorio interactivo: El atractor en 3D: gira la figura y mueve ρ para ver los puntos fijos, la transición y el atractor**
>
> Arrastra la figura para girarla. Con $\rho$ cerca de $28$ aparece la mariposa; baja $\rho$ y mira a dónde cae la órbita; cerca de $24{,}5$ prueba «Otra semilla» varias veces. La lectura da los valores propios de cada punto fijo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-lab-2

## El atractor extraño

Con $\rho=28$ la órbita se enrolla alrededor de $C_+$, sale, se enrolla alrededor de $C_-$, vuelve, y nunca cierra su camino: los dos giros forman las alas de una mariposa.

*Diagrama: **El atractor de Lorenz en dos proyecciones.** Sobre el plano $(x,z)$ se ven las dos alas; sobre el plano $(x,y)$, dos lazos. Origen y $C_\pm$ son puntos fijos; $C_\pm$ son huecos porque ya son inestables.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-2))

La serie de tiempo lo dice de otra forma: $x(t)$ cambia de signo (de ala) de manera irregular.

*Diagrama: **Las tres coordenadas contra el tiempo,** $\rho=28$. Cada círculo sobre $x=0$ es un salto de una ala a la otra; $z$ crece en cada vuelta y se desploma al cambiar de ala.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-4))

### Qué lo hace «extraño»

Un **atractor extraño** (*strange attractor*), término de David Ruelle y Floris Takens (1971), es un atractor caótico (el [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html) da su definición): órbitas vecinas se separan exponencialmente, lo que mide el exponente de Lyapunov del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html). Con $\rho=28$ los tres exponentes son $\lambda_1=0{,}904\pm0{,}003$ (el valor publicado es $0{,}906$), $\lambda_2=0$ y $\lambda_3\approx-14{,}57$. Como la suma de los exponentes es el promedio de la divergencia, $\lambda_1+\lambda_2+\lambda_3=-(\sigma+1+\beta)=-13{,}666667$, y el tercero sale de los otros dos: $-13{,}667-0{,}906\approx-14{,}57$. El exponente nulo existe porque la perturbación a lo largo de la órbita ni crece ni decrece en promedio. La **dimensión de Kaplan y Yorke** (*Kaplan-Yorke dimension*) da $\approx2{,}062$ (su fórmula está en el [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html)): el atractor es **un poco más que una superficie**.

¿Cómo cabe eso? Por la unicidad del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), dos órbitas no se cruzan, y por Poincaré y Bendixson ([cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)) una órbita acotada del plano sin puntos fijos acaba en un ciclo: el caos necesita tres dimensiones. En ellas la órbita puede vivir en **muchas hojas**, una sobre otra, como un milhojas: cada vez que vuelve a una región se acomoda sobre una hoja distinta. La contracción de $-14{,}6$ aplasta las hojas entre sí; el estiramiento de $+0{,}9$ las separa a lo largo de ellas. Una sección transversal del atractor parece un conjunto de Cantor, con infinitas capas finas: de ahí la dimensión fraccionaria (la dimensión de los fractales es del [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html)).

> **Laboratorio interactivo: Dos trayectorias cercanas: mira cuánto tardan en separarse sobre el atractor**
>
> Dos órbitas parten del mismo punto del atractor, una desplazada $\delta=10^{e}$ en $x$. Con «Animar» mira cómo al principio van juntas y luego cada una elige su ala. En la otra gráfica, la distancia sube casi en línea recta. Cambia $e$ de $-12$ a $-1$ y anota cuánto tarda en llegar a $1$ cada vez.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-lab-3

Con $\delta=10^{-8}$, el laboratorio da que la distancia supera $1$ en $t=21{,}1$, y la estimación $\ln(10^8)/0{,}906=20{,}33$ no está lejos. Eso es el horizonte de predicción del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html): una órbita sola puede apartarse de la cuenta, pero **en promedio** sobre $200$ puntos del atractor el tiempo hasta separarse $1$ es $9{,}44$ para $\delta=10^{-4}$ y $29{,}91$ para $10^{-12}$, con desviación cercana a $2$. Cada diez veces más precisión suma unas $2{,}5$ unidades de tiempo, que es $\ln10/0{,}906$: el horizonte crece con el **logaritmo** de la precisión.

*Diagrama: **El horizonte de predicción.** Arriba: el logaritmo de la distancia crece en recta con pendiente $\lambda/\ln10$, desde tres separaciones iniciales. Abajo: el tiempo medio en que la distancia llega a $1$ suma $2{,}5$ por década de precisión.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-8))

Una órbita **calculada** no es la verdadera pasadas unas decenas de unidades de tiempo: los errores de redondeo también crecen como $e^{0{,}906t}$. Lo que se conserva es la forma del atractor y las estadísticas, porque lo que se observa, y lo que el sombreado (*shadowing*) garantiza en sistemas hiperbólicos ([cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)), es que la órbita calculada se parece a una verdadera con otro dato inicial. Por eso el paso del integrador importa: con $\delta=10^{-8}$, el método de Runge-Kutta de orden 4 (RK4, *fourth-order Runge-Kutta*) con paso $0{,}002$ da $21{,}13$ y con paso $0{,}01$ da $19{,}7$.

**¿Existe de verdad?** Las figuras no son una prueba, y durante casi cuarenta años no hubo una. En 1998, Steve Smale la incluyó en su lista de problemas para el siglo XXI (el número 14), que pregunta si el sistema de Lorenz tiene la dinámica del **atractor geométrico de Lorenz** (*geometric Lorenz attractor*), el modelo de la sección siguiente. En 1999 Warwick Tucker anunció una demostración con **aritmética de intervalos** (*interval arithmetic*) y **formas normales** (*normal forms*) cerca del origen, que se publicó en 2002 (*A rigorous ODE solver and Smale's 14th problem*): con $\sigma=10$, $\beta=\tfrac83$ y $\rho=28$, el sistema tiene esa dinámica y un atractor extraño.

## El mapa de Lorenz: los máximos sucesivos de z

Lorenz notó algo sencillo y profundo en 1963. Cada vuelta alrededor de $C_+$ o $C_-$ termina en un máximo de $z$. Si se anota cada máximo $z_n$ y el siguiente $z_{n+1}$, los puntos $(z_n,z_{n+1})$ **no llenan el plano**: caen sobre una curva delgada con forma de tienda de campaña. Una órbita en $\mathbb R^3$ queda descrita, casi, por un mapa de una variable.

> **Laboratorio interactivo: El mapa de Lorenz: dibuja cada máximo de z contra el siguiente y mira la tienda que aparece**
>
> Con «Animar» se van agregando máximos. Arriba, $z(t)$ con sus máximos marcados; abajo, el mapa. Muestra la telaraña y las rectas ajustadas, y después cambia $\rho$: ¿qué pasa con la forma cuando $\rho$ sube a $60$ o a $70$?
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-lab-4

Con $\rho=28$ y una corrida de 3155 máximos, estos quedan entre $30{,}9$ y $46{,}5$ (con corridas mucho más largas los extremos se estiran un poco: $29{,}7$ y $47{,}5$). La punta está en $z_n\approx38{,}6$ y la curva cruza la diagonal en $z\approx39{,}8$, el **punto fijo del mapa**. Lo que importa es la pendiente. Medida en bandas de ancho $2$ que no cruzan la punta, va de $1{,}15$ a $1{,}65$ en valor absoluto y es mayor cerca de la punta (el ajuste de cada rama da $1{,}7$): una tienda de pendiente $\pm2$ la resume a grandes rasgos.

*Diagrama: **El mapa de máximos.** Los puntos forman una curva delgada con una punta en $(38{,}6;\ 47{,}5)$. En guiones, la tienda de pendiente $\pm2$ que cabe entre los extremos; la telaraña se aleja del punto fijo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-7))

**Proposición 11.10** (todo ciclo de un mapa que estira es inestable). Sea $f:I\to I$ continua a trozos, derivable en cada trozo y con $|f'|\ge s>1$. Si $f^p(x_0)=x_0$ y el ciclo no pasa por un punto de corte (la punta es uno), el multiplicador $(f^p)'(x_0)=\prod_{k=0}^{p-1}f'\big(f^k(x_0)\big)$ cumple $|(f^p)'(x_0)|\ge s^p>1$, así que el ciclo es inestable.

La demostración es la regla de la cadena, factor por factor. El punto fijo del mapa de Lorenz, con multiplicador cercano a $-1{,}7$, y todo ciclo que no pase por la punta son inestables: la dinámica no se asienta en ninguno. Es la misma razón por la que la tienda del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html) es caótica. Si el mapa de Lorenz fuera exactamente una tienda de pendiente $2$, el exponente por máximo sería $\ln2=0{,}693$ y, con $0{,}7506$ unidades de tiempo entre máximos, el del flujo sería $\ln2/0{,}7506=0{,}924$: dentro del $2\,\%$ de $0{,}906$.

Dos cuidados. El mapa **no es exacto**: la nube tiene un grosor de unas $0{,}7$ unidades, porque la órbita vive en un atractor de dimensión $2{,}06$ y no $1$. Un modelo que sí lo explica con rigor es el atractor geométrico de Lorenz (Afraimovich, Bykov y Shilnikov, y Guckenheimer y Williams, hacia 1977 a 1979), cuyo **mapa de retorno** (*return map*), el que lleva cada cruce de una sección al siguiente, es unidimensional. Y la curva depende de $\rho$: con $\rho=60$ y $\rho=70$ la rama decreciente se aplana en su extremo derecho y su pendiente deja de superar $1$ en valor absoluto (el laboratorio mide $0{,}19$ y $0{,}09$ en las bandas más planas), así que ya no hay tienda que estire en todas partes.

### Práctica (en la terminal): Integrar Lorenz, dibujar el atractor y construir el mapa de máximos

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a integrar el sistema, sacar los máximos de $z$ y medir el mapa y la separación de dos órbitas. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `lorenz.py` junto a `dinamica.py` y ejecútalo con `python lorenz.py`. Tarda unos 30 segundos.

```
"""El sistema de Lorenz: el atractor, el mapa de máximos sucesivos de z y la separación de dos órbitas.

Uso: python lorenz.py   (necesita dinamica.py en la misma carpeta; tarda unos 30 segundos)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt

from dinamica import integrar, punto_fijo

sys.stdout.reconfigure(encoding="utf-8")

sigma, beta, rho = 10.0, 8 / 3, 28.0

def lorenz(x):
    return [sigma * (x[1] - x[0]), x[0] * (rho - x[2]) - x[1], x[0] * x[1] - beta * x[2]]

# 1. Puntos fijos: el origen y C+ (con x = y = sqrt(beta (rho - 1)) y z = rho - 1)
c = np.sqrt(beta * (rho - 1))
for nombre, semilla in (("origen", [0.1, 0.1, 0.1]), ("C+", [c, c, rho - 1])):
    p, valores = punto_fijo(lorenz, semilla)
    print(f"{nombre}: {np.round(p, 4)}, valores propios {np.round(valores, 4)}")

# 2. Una órbita larga: 1000 unidades de tiempo con un dato cada 0,005
t, x = integrar(lorenz, [1.0, 1.0, 1.0], 1000, n=200001)
z = x[2]
print("rangos sobre el atractor: x", x[0, 4000:].min().round(2), x[0, 4000:].max().round(2), "· z", z[4000:].min().round(2), z[4000:].max().round(2))

# 3. Máximos de z, afinados con una parábola por tres puntos
k = np.where((z[1:-1] > z[:-2]) & (z[1:-1] >= z[2:]))[0] + 1
k = k[t[k] > 20]
d = (z[k - 1] - z[k + 1]) / (2 * (z[k - 1] - 2 * z[k] + z[k + 1]))
maximos = z[k] - 0.25 * (z[k - 1] - z[k + 1]) * d
tiempos = t[k] + d * (t[1] - t[0])
zn, zn1 = maximos[:-1], maximos[1:]
punta = zn[np.argmax(zn1)]
cerca = (zn > punta) & (np.abs(zn1 - zn) < 0.5)
print(f"{len(maximos)} máximos entre {maximos.min():.2f} y {maximos.max():.2f}; tiempo medio entre máximos {np.diff(tiempos).mean():.4f}")
print(f"punta de la curva: z_n = {punta:.2f} con z_(n+1) = {zn1.max():.2f}")
print(f"punto fijo del mapa de Lorenz: cerca de z = {zn[cerca].mean():.2f}")
print(f"si el mapa fuera una tienda de pendiente 2: lambda = ln 2 / tiempo medio = {np.log(2) / np.diff(tiempos).mean():.3f}")

# 4. Dos órbitas que parten a 1e-8 una de otra
t0, x0 = integrar(lorenz, [1.0, 1.0, 1.0], 30)
A = x0[:, -1]
ta, a = integrar(lorenz, A, 40, n=4001)
tb, b = integrar(lorenz, A + [1e-8, 0, 0], 40, n=4001)
dist = np.linalg.norm(a - b, axis=0)
print(f"separación inicial 1e-8: la distancia supera 1 en t = {ta[np.argmax(dist > 1)]:.2f}")
print(f"estimación con lambda = 0,906: ln(1e8)/0,906 = {np.log(1e8) / 0.906:.2f}")

# 5. Las gráficas
fig = plt.figure(figsize=(12, 4.2))
ax = fig.add_subplot(1, 3, 1, projection="3d")
ax.plot(x[0, 4000:40000], x[1, 4000:40000], x[2, 4000:40000], lw=0.4)
ax.set_title("El atractor")
ax.set_xlabel("x")
ax.set_ylabel("y")
ax.set_zlabel("z")
bx = fig.add_subplot(1, 3, 2)
bx.plot(t[:6000], z[:6000], lw=0.8)
bx.plot(tiempos[tiempos < t[5999]], maximos[: np.sum(tiempos < t[5999])], "r.", ms=5)
bx.set_title("z(t) y sus máximos")
bx.set_xlabel("t")
cx = fig.add_subplot(1, 3, 3)
cx.plot(zn, zn1, ".", ms=1.5)
cx.plot([30, 48], [30, 48], "k--", lw=0.8)
cx.set_title("Mapa de Lorenz: z_n contra z_(n+1)")
cx.set_xlabel("z_n")
cx.set_ylabel("z_(n+1)")
fig.tight_layout()
plt.savefig("lorenz.png", dpi=120)
plt.show()
```

2. Mira primero los números. Los valores propios son los de esta sección. La separación a $10^{-8}$ sale del orden de $20$ unidades de tiempo (con otros datos iniciales, otro valor cercano).
3. Se abre una ventana con tres gráficas y se guarda `lorenz.png`.

**Qué observar:** el atractor en 3D tiene dos alas; en $z(t)$ los máximos son irregulares y todos caen entre unos $31$ y $46$; en el mapa, los puntos forman una tienda delgada con punta cerca de $z=38{,}6$ y cruce con la diagonal cerca de $39{,}8$. En la línea `A + [1e-8, 0, 0]` cambia `1e-8` por `1e-4` o por `1e-12` y mira cuánto cambia el tiempo de separación.

## La rueda hidráulica caótica y la sincronización con cifrado

### Una rueda que obedece a Lorenz

Hacia 1970, Willem Malkus y Louis Howard estudiaron un artefacto mecánico que cumple las ecuaciones de Lorenz. Es una rueda vertical con cubetas colgadas de su borde. Cada cubeta tiene un agujero en el fondo y, arriba, cae agua a ritmo fijo. Cuando las cubetas de un lado están más llenas, ese lado pesa más y empuja la rueda; al girar, las llena arriba y las vacía abajo.

*Diagrama: **La rueda de Malkus y Howard.** Cada cubeta se llena al pasar bajo el chorro y gotea por el fondo. El reparto de masa entre los lados empuja o frena la rueda.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-9))

Sea $\omega$ la velocidad angular, $I$ el momento de inercia, $\nu$ el rozamiento, $K$ el ritmo de goteo de una cubeta, $q_1$ el caudal que entra y $a_1,b_1$ los primeros coeficientes de Fourier de la distribución de masa en la rueda (horizontal y vertical). El modelo es

$$
\begin{aligned}
\omega'&=-\tfrac\nu I\,\omega+\tfrac{\pi gr}{I}\,a_1,\\
a_1'&=\omega b_1-Ka_1,\\
b_1'&=-\omega a_1+q_1-Kb_1 .
\end{aligned}\tag{11.4}
$$

Con $\tau=Kt$ y las variables $x=\omega/K$, $y=\pi gr\,a_1/(\nu K)$, $z=\rho-\pi gr\,b_1/(\nu K)$, [(11.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-rueda) se vuelve [(11.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-lorenz) con

$$
\sigma=\frac{\nu}{IK},\quad\rho=\frac{\pi g r\,q_1}{\nu K^2},\quad\beta=1 .
$$

Se comprueba derivando ecuación por ecuación. Como $\beta=1$ y no $\tfrac83$, la rueda es otro punto del mismo modelo, que también tiene su régimen caótico y su Hopf subcrítica, en $\rho_H=\sigma(\sigma+4)/(\sigma-2)$, que da $17{,}5$ con $\sigma=10$. Un cambio de signo del giro de la rueda es lo mismo que un salto de ala.

### Sincronizar dos Lorenz

Dos sistemas caóticos con datos iniciales distintos se separan exponencialmente. ¿Pueden, aun así, seguirse uno al otro? En 1990 Louis Pecora y Thomas Carroll mostraron que sí, si uno envía una señal al otro.

El **emisor** (*drive*) es [(11.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-lorenz) completo. El **receptor** (*response*) no tiene la ecuación de $x$: recibe $x(t)$ del emisor y resuelve solo las otras dos,

$$
y_2'=\rho x-y_2-xz_2,\qquad z_2'=xy_2-\beta z_2 .\tag{11.5}
$$

**Teorema 11.11** (la sincronización de Pecora y Carroll). Si $(x,y,z)$ resuelve [(11.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-lorenz) y $(y_2,z_2)$ resuelve [(11.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#eq:sd11-receptor) con ese $x(t)$, entonces $\big|(y-y_2,\,z-z_2)\big|\le e^{-\gamma t}\,\big|(y-y_2,\,z-z_2)\big|_{t=0}$, con $\gamma=\min(1,\beta)$: la distancia al emisor tiende a cero, cualquiera que sea el dato inicial del receptor.

**Demostración · [Teorema 11.11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#sd11-sinc).** Sean $e_y=y-y_2$ y $e_z=z-z_2$. Restando las ecuaciones, los términos de $x$ aparecen como coeficientes de los errores:

$$
e_y'=-e_y-x\,e_z,\qquad e_z'=x\,e_y-\beta\,e_z .
$$

Sea $V=e_y^2+e_z^2$. Entonces $V'=2e_ye_y'+2e_ze_z'=-2e_y^2-2xe_ye_z+2xe_ye_z-2\beta e_z^2=-2e_y^2-2\beta e_z^2\le-2\gamma\,V$. Por tanto $V(t)\le e^{-2\gamma t}V(0)$ y se saca raíz. $\blacksquare$

∎

Con el emisor desde $(1,1,1)$ y el receptor desde $(-5,10,40)$, la distancia entre los estados completos (el receptor integra su $x$, que no usa) es $40{,}5$ en $t=0$, $3{,}3\cdot10^{-3}$ en $t=5$ y $3{,}4\cdot10^{-7}$ en $t=10$. La cota $e^{-t}$ es holgada: la tasa medida es $1{,}84$.

> **Laboratorio interactivo: Sincronización: acopla dos sistemas de Lorenz y mira cómo el receptor copia al emisor**
>
> Envía $x$, $y$ o $z$ al receptor y compara si logra copiar al emisor y en cuánto tiempo. Con la cuarta opción, a $x$ se le suma un mensaje de bits (se explica abajo): el primer gráfico pone $x$ junto a la señal enviada $s=x+m$. Mueve el tamaño $A$ del mensaje: ¿desde qué $A$ se ve el mensaje a simple vista en $s$?
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-lab-5

No cualquier señal sirve. Si se envía $y$, el receptor $(x_2,z_2)$ también copia al emisor y la prueba es aún más corta ($e_x'=-\sigma e_x$ y $e_z'=ye_x-\beta e_z$). Si se envía $z$, no: la distancia queda del tamaño del atractor. La razón es el **exponente de Lyapunov condicional** (*conditional Lyapunov exponent*), el exponente del subsistema forzado por la señal. Estimados en una órbita larga: con $x$, $-1{,}81$ y $-1{,}85$; con $y$, $-2{,}67$ y $-10$; con $z$, $0{,}00$ y $-11{,}0$. Hace falta que todos sean negativos.

*Diagrama: **Dos esquemas.** Arriba, la sincronización: el emisor envía solo $x$. Al medio, el enmascaramiento (*masking*): se envía $s=x+m$ y el receptor recupera $m$ por resta. Abajo, la distancia al emisor según la señal enviada.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html#11-diagrama-10))

### El cifrado con caos y por qué no es un cifrado

Si el receptor se sincroniza con $x$, también se sincroniza con $x+m$ cuando el mensaje $m$ es pequeño. En 1993 Kevin Cuomo y Alan Oppenheim construyeron un circuito electrónico con este principio: el emisor envía $s=x+m$, el receptor regenera $\hat x$ y el mensaje se recupera por resta, $\hat m=s-\hat x$. La señal enviada parece ruido. En la simulación, con 20 bits de amplitud $\pm0{,}5$ (frente a un $x$ que llega a $18$), el receptor decide bien los 15 bits que siguen a la sincronización; la curva recuperada es ruidosa, porque el mensaje perturba al receptor, y se decide cada bit con el promedio durante su tiempo.

Es una **demostración física**, **no criptografía segura**: la única «clave» son las ecuaciones y los parámetros, y en 1995 Pérez y Cerdeira mostraron cómo extraer mensajes enmascarados por caos con herramientas de dinámica no lineal. La criptografía moderna se basa en otras ideas, que el curso de [Criptografía](https://aaramirez.github.io/criptografia/temario.html) desarrolla. Lo que sobrevive es la sincronización misma, que reaparece en el [cap. 13](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html).

> **En la práctica.** **Dónde vive Lorenz hoy.** El pronóstico por conjuntos (*ensemble forecasting*) que emite el [Centro Europeo de Predicción a Plazo Medio](https://www.ecmwf.int/en/newsletter/153/meteorology/25-years-ensemble-forecasting-ecmwf) (ECMWF, *European Centre for Medium-Range Weather Forecasts*) corre muchas simulaciones desde datos iniciales cercanos y mide cuánto se abren: la lección de este capítulo. [`scipy.integrate.solve_ivp`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) integra el sistema con métodos de Runge-Kutta o de pasos múltiples; [DynamicalSystems.jl](https://juliadynamics.github.io/DynamicalSystems.jl/dev/) calcula exponentes y dimensiones; y Lorenz es el banco de pruebas habitual de [PySINDy](https://pysindy.readthedocs.io/en/latest/), que el [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html) retoma.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Con $\sigma=10$, $\beta=\tfrac83$ y $\rho=24$, calcula $C_\pm$ y el valor de $\rho$ a partir del cual $C_\pm$ dejan de ser estables.

**Pista.** Usa $x^2=\beta(\rho-1)$ y la fórmula de $\rho_H$.

**Solución.** $x=y=\pm\sqrt{\tfrac83\cdot23}=\pm7{,}831560$ y $z=23$. Los puntos dejan de ser estables en $\rho_H=470/19=24{,}736842$, de modo que con $\rho=24$ todavía lo son.

**Ejercicio 11.2** ★☆☆. ¿En cuánto tiempo se reduce a la mitad el volumen de una nube de condiciones iniciales de Lorenz con $\sigma=10$, $\beta=\tfrac83$? ¿Qué fracción queda en $t=0{,}1$?

**Pista.** $\operatorname{vol}(t)=\operatorname{vol}(0)e^{-13{,}666667\,t}$.

**Solución.** $t=\ln2/13{,}666667=0{,}0507$. En $t=0{,}1$ queda $e^{-1{,}366667}=0{,}2550$ del volumen.

**Ejercicio 11.3** ★★☆. Demuestra que si $(x,y,z)$ resuelve Lorenz también lo hace $(-x,-y,z)$, y que sobre el eje $z$ las órbitas caen al origen.

**Pista.** Sustituye en cada ecuación; para el eje, mira $x=y=0$.

**Solución.** Si $\tilde x=-x$, $\tilde y=-y$, $\tilde z=z$: $\tilde x'=-\sigma(y-x)=\sigma(\tilde y-\tilde x)$; $\tilde y'=-x(\rho-z)+y=\tilde x(\rho-\tilde z)-\tilde y$; $\tilde z'=xy-\beta z=\tilde x\tilde y-\beta\tilde z$. Sobre el eje, $x'=y'=0$ y $z'=-\beta z$ da $z(t)=z(0)e^{-\beta t}\to0$.

**Ejercicio 11.4** ★★☆. Halla la dirección propia inestable del origen con $\rho=28$ y comprueba que es la dirección en que las órbitas salen del origen.

**Pista.** Resuelve $(J-\lambda I)\mathbf v=0$ con $\lambda=11{,}827723$ y $v_3=0$.

**Solución.** La primera fila da $-(\sigma+\lambda)v_1+\sigma v_2=0$, es decir $v_2=\dfrac{\lambda+\sigma}\sigma v_1=2{,}182772\,v_1$; la tercera fila da $v_3=0$. La rama inestable del origen sale tangente a esa recta, dentro del plano $z=0$.

**Ejercicio 11.5** ★★☆. Calcula $\rho_H$ para la rueda hidráulica ($\sigma=10$, $\beta=1$) y compara con Lorenz. ¿Qué pasa si $\sigma<\beta+1$?

**Pista.** $\rho_H=\sigma(\sigma+\beta+3)/(\sigma-\beta-1)$ y mira el signo del denominador.

**Solución.** $\rho_H=10\cdot14/8=17{,}5$, menor que $24{,}74$. Si $\sigma<\beta+1$ el denominador es negativo: la condición $\sigma(\sigma+\beta+3)-\rho(\sigma-\beta-1)>0$ se cumple para todo $\rho>0$, así que $C_\pm$ siempre son estables y no hay Hopf.

**Ejercicio 11.6** ★★☆. El tiempo medio entre máximos es $0{,}7506$ y el exponente del flujo es $0{,}906$. ¿Qué pendiente tendría una tienda simétrica con ese exponente? Compara con los datos.

**Pista.** $\lambda\,\bar T=\ln s$.

**Solución.** $\ln s=0{,}906\cdot0{,}7506=0{,}680$, $s=e^{0{,}680}=1{,}97$, casi $2$. Los datos dan $1{,}15$ en la banda más suave, $1{,}65$ cerca de la punta y $1{,}7$ en el ajuste de cada rama: una tienda de pendiente cercana a $2$ es una buena idealización, pero la curva real no es una recta.

**Ejercicio 11.7** ★★★. Demuestra que al enviar $y$ el receptor $(x_2,z_2)$ con $x_2'=\sigma(y-x_2)$, $z_2'=x_2y-\beta z_2$ se sincroniza, y da la tasa.

**Pista.** Los errores cumplen una ecuación triangular: resuelve primero la de $e_x$.

**Solución.** $e_x=x-x_2$ cumple $e_x'=\sigma(y-x)-\sigma(y-x_2)=-\sigma e_x$, así que $e_x=e_x(0)e^{-\sigma t}$. Después $e_z'=ye_x-\beta e_z$ con $y$ acotado ($|y|\le M$ sobre la región atrapante): $|e_z(t)|\le e^{-\beta t}|e_z(0)|+\int_0^te^{-\beta(t-s)}M|e_x(0)|e^{-\sigma s}ds\to0$ a razón $e^{-\beta t}$ (con $\beta<\sigma$).

**Ejercicio 11.8** ★★★. Muestra por qué la misma prueba falla al enviar $z$: escribe el sistema de errores y la derivada de $V=e_x^2/\sigma+e_y^2$.

**Pista.** El receptor $(x_2,y_2)$ cumple $x_2'=\sigma(y_2-x_2)$, $y_2'=\rho x_2-y_2-x_2z$.

**Solución.** $e_x'=\sigma(e_y-e_x)$ y $e_y'=(\rho-z)e_x-e_y$. Con $V=e_x^2/\sigma+e_y^2$: $V'=-2e_x^2+2(1+\rho-z)e_xe_y-2e_y^2$. La forma es definida negativa solo si $|1+\rho-z|<2$, es decir, si $27<z<31$ con $\rho=28$. Sobre el atractor $z$ recorre de $4$ a $46$: $V$ no decrece siempre y la prueba no sirve; la simulación confirma que no hay sincronización.

**Ejercicio 11.9** ★★★. Con $\lambda_1=0{,}906$ y $\lambda_2=0$, halla $\lambda_3$ y, con la fórmula del [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html), la dimensión de Kaplan y Yorke. ¿Por qué esa dimensión es mayor que $2$?

**Pista.** La suma de los exponentes es el promedio de la divergencia.

**Solución.** $\lambda_3=-13{,}666667-0{,}906=-14{,}572667$ y $D_{KY}=2+0{,}906/14{,}572667=2{,}0622$. Es mayor que $2$ porque $\lambda_1+\lambda_2>0$: las dos direcciones que no contraen todavía estiran algo, y la superficie no alcanza para contener el conjunto.

## Con la IA

### Prompt para la IA: Ponme a prueba con el camino de Lorenz al caos

```
Te diré un valor de $\rho$ entre $0$ y $40$ (con $\sigma=10$, $\beta=8/3$). Dime qué hace una órbita típica: adónde va, si hay caos y de qué tipo, si hay coexistencia y qué cambia en los puntos fijos. Corrígeme si me contradigo y pide la medida que lo comprobaría.
```

### Prompt para la IA: Revisa mi prueba de contracción del volumen

```
Te paso mi cálculo de $\nabla\cdot\mathbf f$ y mi argumento con el determinante del flujo. Dime si la fórmula de Jacobi está bien aplicada, si la divergencia es constante y si el factor $e^{-13{,}67}$ por unidad de tiempo está bien. Señala el primer error sin rehacer todo.
```

## La idea clave

Lorenz comprimió el fluido en tres ecuaciones con una simetría, una divergencia constante negativa y dos puntos fijos que pierden la estabilidad en una Hopf subcrítica. El volumen se contrae como $e^{-13{,}67\,t}$, así que el atractor tiene volumen cero y, sin embargo, dentro de él las órbitas vecinas se separan como $e^{0{,}906\,t}$: dimensión $2{,}06$, hojaldrado, y el mapa de máximos de $z$ lo reduce a una tienda. Dos sistemas así se sincronizan con una sola señal, pero eso no los vuelve un cifrado. **Tres ecuaciones deterministas bastan para un movimiento que nunca se repite ni se puede predecir a largo plazo.**

## Pruébate

### Pruébate

- **¿Qué dice la divergencia de Lorenz y qué consecuencia tiene?**
  Respuesta: Vale $-(\sigma+1+\beta)=-13{,}67$: el volumen de cualquier nube se multiplica por $e^{-13{,}67t}$, así que el atractor tiene volumen cero.
- **¿Para qué valores de $\rho$ es estable el origen y cuándo nacen $C_\pm$?**
  Respuesta: Es globalmente estable si $\rho<1$; en $\rho=1$ nacen $C_\pm$ por una horquilla y el origen pasa a ser silla.
- **¿Por qué decimos que la Hopf de $C_\pm$ es subcrítica y qué se observa?**
  Respuesta: El ciclo que nace es inestable y existe para $\rho<\rho_H=24{,}74$; entre $24{,}06$ y $24{,}74$ el atractor extraño convive con $C_\pm$ estables.
- **¿Cuántos exponentes de Lyapunov tiene Lorenz y cuánto suman?**
  Respuesta: Tres: $0{,}906$, $0$ y $\approx-14{,}57$; suman la divergencia, $-13{,}667$.
- **¿Qué muestra el mapa de Lorenz?**
  Respuesta: Que cada máximo de $z$ casi determina el siguiente: una curva en forma de tienda con $|f'|>1$, por lo que todo ciclo que no pase por la punta es inestable.
- **¿Por qué el receptor de Pecora y Carroll copia al emisor con $x$ pero no con $z$?**
  Respuesta: Con $x$ los errores cumplen $V'=-2e_y^2-2\beta e_z^2$; con $z$ el subsistema forzado no contrae (exponente condicional $\approx0$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿De dónde sale el valor crítico $\mathrm{Ra}_c=27\pi^4/4$ y qué es la aproximación de Boussinesq?
   Pista: busca «Rayleigh-Benard critical Rayleigh number derivation Boussinesq».
2. ¿Qué es el modelo geométrico de Lorenz y por qué sí tiene un mapa de retorno unidimensional exacto?
   Pista: busca «geometric Lorenz attractor Williams».
3. ¿Cómo se demuestra una afirmación sobre una órbita caótica con aritmética de intervalos?
   Pista: busca «interval arithmetic validated numerics Lorenz Tucker».
4. ¿Cómo se elige el paso de un integrador y qué es un método adaptativo?
   Pista: busca «Runge-Kutta error order step size adaptive».

## Para saber más

### Para saber más

- [Lorenz system](https://en.wikipedia.org/wiki/Lorenz_system) · las ecuaciones, la derivación, los puntos fijos y el atractor, en inglés
- [Rayleigh-Bénard convection](https://en.wikipedia.org/wiki/Rayleigh%E2%80%93B%C3%A9nard_convection) · el experimento físico detrás del modelo, en inglés
- [Malkus waterwheel](https://en.wikipedia.org/wiki/Malkus_waterwheel) · la rueda hidráulica caótica, en inglés
- [Synchronization of chaos](https://en.wikipedia.org/wiki/Synchronization_of_chaos) · la sincronización de Pecora y Carroll y sus usos, en inglés
- [Smale's problems](https://en.wikipedia.org/wiki/Smale%27s_problems) · el problema 14 y la prueba de Tucker, en inglés
- [Strange attractor](https://en.wikipedia.org/wiki/Strange_attractor) · definición y ejemplos, en inglés
- [Kaplan-Yorke conjecture](https://en.wikipedia.org/wiki/Kaplan%E2%80%93Yorke_conjecture) · la dimensión a partir de los exponentes, en inglés
- [Routh-Hurwitz stability criterion](https://en.wikipedia.org/wiki/Routh%E2%80%93Hurwitz_stability_criterion) · el criterio usado para C_\pm, en inglés
- [Butterfly effect](https://en.wikipedia.org/wiki/Butterfly_effect) · el episodio de 1961 y la charla de 1972, en inglés

---

# Fractales y atractores extraños: dimensión, Hénon y la herradura de Smale

*Cuanto más fina es la regla con que se mide una costa, más larga sale, y los atractores caóticos se parecen a la costa. Este capítulo le pone un número a esa estructura (dimensiones de conteo de cajas, de correlación y de Kaplan-Yorke), construye el conjunto de Cantor, explica el estirar y plegar con un modelo exacto, estudia el mapa de Hénon, demuestra que la herradura de Smale es el desplazamiento de dos símbolos y cierra con Rössler y el péndulo forzado, vistos con una sección de Poincaré.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html.

El material de Matemática está en proceso de curado: puede tener errores.

¿Cuánto mide la costa de Gran Bretaña? Lewis Fry Richardson notó que depende de la regla: con una de 100 km sale una cifra, con una de 10 km una mayor, y la longitud no se estabiliza. En 1967 Benoît Mandelbrot lo explicó con una **dimensión fraccionaria** (*fractional dimension*): con los datos de Richardson, la costa oeste se comporta como una curva de dimensión cercana a $1{,}25$. Una curva lisa tiene dimensión $1$ y una superficie $2$; la costa está en medio, porque a cada aumento muestra bahías dentro de bahías.

Los atractores caóticos tienen el mismo problema. El atractor de Lorenz del [cap. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) tiene volumen cero, pero no es una superficie: son láminas apiladas, y entre cada par hay otras. Para decir «cuánto» ocupa hace falta una dimensión que no sea entera. Este capítulo la define, la mide y explica de dónde sale esa estructura: un atractor que **estira** (por eso hay [caos](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)) y **pliega** (por eso es fractal). El atractor se definió en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html); el exponente de Lyapunov y el desplazamiento, en el [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html).

## El conjunto de Cantor y la autosimilitud

> **Imagínalo así.** Toma una regla de un metro, córtala en tres tramos iguales y tira el del medio. Con cada uno de los dos que quedaron haz lo mismo, y sigue. Después de cien pasos la regla casi no existe como regla: es una nube de trocitos, cada vez más finos, que sin embargo siguen estando todos.

**Definición 12.1** (conjunto de Cantor). Sea $C_0=[0,1]$. Para $n\ge0$, $C_{n+1}$ se obtiene quitando de cada intervalo de $C_n$ su tercio central abierto. Así $C_n$ tiene $2^n$ intervalos cerrados de longitud $3^{-n}$. El **conjunto de Cantor** (*Cantor set*) es $C=\bigcap_{n\ge0}C_n$.

*Diagrama: **Los seis primeros niveles de Cantor.** Del nivel 0 al 5: en cada paso se duplica el número de intervalos y se divide por tres su longitud. Los puntos de la parte izquierda tienen primera cifra $0$ en base 3; los de la derecha, $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-1))

**Proposición 12.2** (el conjunto de Cantor mide cero y no está vacío). $C$ es cerrado, contiene a $0$ y a $1$ y tiene longitud (*Lebesgue measure*) igual a $0$.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-medida).** Es cerrado por ser intersección de cerrados. Un extremo de un intervalo de $C_n$ nunca se quita después (solo se quitan tercios centrales abiertos), así que está en todos los $C_m$: $C\ne\emptyset$. En el paso $k$ se quitan $2^{k-1}$ intervalos de longitud $3^{-k}$, y

$$
\sum_{k\ge1}\frac{2^{k-1}}{3^{k}}=\frac13\sum_{k\ge0}\Big(\frac23\Big)^{k}=\frac13\cdot3=1 .
$$

La suma parcial hasta $n$ vale $1-(2/3)^n$, así que $C_n$ tiene longitud $1-\sum_{k\le n}2^{k-1}/3^k=(2/3)^n$, y como $C\subset C_n$, la longitud de $C$ es menor o igual que $(2/3)^n$ para todo $n$: es $0$. $\blacksquare$

∎

**Proposición 12.3** (el conjunto de Cantor no es numerable). Un número está en $C$ si y solo si se puede escribir en base 3 con cifras $0$ y $2$: $x=\sum_{k\ge1}a_k3^{-k}$, $a_k\in\{0,2\}$. Además, la aplicación $s\mapsto x_s=\sum_{k\ge0}2s_k3^{-(k+1)}$ es una biyección de $\Sigma_2$ (las sucesiones de ceros y unos del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)) sobre $C$, y $C$ **no es numerable** (*uncountable*).

**Demostración · [Proposición 12.3](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-ternario).** Por inducción, el intervalo de $C_n$ de cifras $a_1\dots a_n$ es $[\alpha,\alpha+3^{-n}]$ con $\alpha=\sum_{k\le n}a_k3^{-k}$: sus tercios izquierdo y derecho son $[\alpha,\alpha+3^{-(n+1)}]$ (cifra $0$) y $[\alpha+2\cdot3^{-(n+1)},\alpha+3^{-n}]$ (cifra $2$), y el central, que se quita, es el de cifra $1$. Un punto está en $C$ si está en un intervalo de cada nivel; los intervalos encajados fijan una sucesión de cifras $a_k\in\{0,2\}$ y el punto es la suma de la serie. La imagen de cada $s$ está en $C$ por lo mismo.

*Inyectiva.* Si $s\ne t$ y el primer índice distinto es $n$, con $s_n=0$ y $t_n=1$, entonces $x_t-x_s\ge 2\cdot3^{-(n+1)}-\sum_{k>n}2\cdot3^{-(k+1)}=3^{-(n+1)}>0$. *No numerable.* Dada una lista $s^{(1)},s^{(2)},\dots$ de elementos de $\Sigma_2$, la sucesión $t_{j-1}=1-s^{(j)}_{j-1}$ difiere de la $j$-ésima en el lugar $j-1$, así que no está en la lista (argumento diagonal de Cantor). Como $s\mapsto x_s$ es biyección, $C$ tampoco es numerable. $\blacksquare$

∎

Conviven longitud nula y una cantidad no numerable de puntos (la [numerabilidad](https://aaramirez.github.io/mate-analisis-real/02-numerabilidad.html) y la [medida de Lebesgue](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html) tienen su propio curso). Además, ningún intervalo $[a,b]$ con $a<b$ cabe en $C$: si $3^{-n}<b-a$, el intervalo, que es conexo (*connected*, de una sola pieza), no cabe en ninguno de los trozos de longitud $3^{-n}$ de $C_n$.

Ahora la propiedad que da nombre a este mundo. Con $f_0(x)=x/3$ y $f_1(x)=x/3+2/3$,

$$
C=f_0(C)\cup f_1(C) .\tag{12.1}
$$

El conjunto está hecho de **dos copias de sí mismo reducidas a un tercio**: es **autosemejante** (*self-similar*), y el trozo de $C$ dentro de cada intervalo de $C_n$ es una copia de $C$ reducida $3^{-n}$ veces. Es el primer **fractal** (igual en inglés; del latín *fractus*, «quebrado»).

> **Laboratorio interactivo: Cantor: construye el conjunto nivel por nivel y mira cómo cambian la longitud y la dimensión**
>
> Sube el nivel $n$: la longitud total baja como $(2/3)^n$ pero el número de piezas se duplica. Escribe un número entre 0 y 1 y mira si está en $C$ (prueba $1/4$, $1/2$ y $9/10$). Con la lupa, el entorno del número se ve parecido a cualquier escala.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-1

El conjunto de Cantor ya estaba escondido en los sistemas dinámicos. La tienda de pendiente $3$ (la de la galería tiene pendiente $2$) lleva $[0,\frac13]$ y $[\frac23,1]$ sobre $[0,1]$ y manda el tercio central fuera, de modo que los puntos que **nunca** salen forman exactamente $C$. Otra cosa es la **sierra** $x\mapsto3x\bmod1$, que no es la tienda: no dobla, solo corta y reinicia. Si $x_s$ es el punto de [Proposición 12.3](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-ternario), la sierra cumple $3x_s\bmod1=x_{\sigma s}$, con $\sigma$ el desplazamiento del cap. 10, salvo en $s=0111\dots$ y $s=1111\dots$ (los puntos $\tfrac13$ y $1$, que tienen dos escrituras en base 3 y la sierra manda a $0$). Dentro de $C$, entonces, la dinámica es el desplazamiento, que ya sabemos caótico.

## Dimensiones fractales: conteo de cajas y correlación

> **Imagínalo así.** Para saber cuánto «llena» un objeto, cúbrelo con baldosas de lado $\varepsilon$ y cuenta cuántas necesitas. Para un hilo el número crece como $1/\varepsilon$ (al achicar la baldosa a la mitad, el doble); para una mancha, como $1/\varepsilon^2$ (el cuádruple). Para una nube de polvo puede crecer menos que $1/\varepsilon$ y más que una cantidad fija: eso es una dimensión fraccionaria.

**Definición 12.4** (dimensión de conteo de cajas). Sea $A\subset\mathbb R^m$ acotado y $N(\varepsilon)$ el menor número de cubos de lado $\varepsilon$ que lo cubren. La **dimensión de conteo de cajas** (*box-counting dimension*, también dimensión de caja) es

$$
D_0=\lim_{\varepsilon\to0}\frac{\ln N(\varepsilon)}{\ln(1/\varepsilon)},\tag{12.2}
$$

si el límite existe (si no, se usan el límite inferior y el superior). Dicho de otro modo, $N(\varepsilon)\approx\varepsilon^{-D_0}$.

Un segmento tiene $N=1/\varepsilon$ y $D_0=1$; un cuadrado, $D_0=2$; un conjunto finito, $D_0=0$. Contar las celdas de una cuadrícula de lado $\varepsilon$ que tocan al conjunto, en vez del mínimo, cambia $N$ por un factor acotado y no cambia el exponente.

**Proposición 12.5** (la dimensión del conjunto de Cantor). $D_0(C)=\dfrac{\ln2}{\ln3}=0{,}630930$.

**Demostración · [Proposición 12.5](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-dim-cantor).** Entre dos intervalos vecinos de $C_n$ hay un hueco de longitud al menos $3^{-n}$. Sea $3^{-(n+1)}\le\varepsilon<3^{-n}$. *Cota superior:* los $2^{n+1}$ intervalos de $C_{n+1}$ tienen longitud $3^{-(n+1)}\le\varepsilon$ y cubren $C$, así que $N(\varepsilon)\le2^{n+1}$. *Cota inferior:* un intervalo de longitud $\varepsilon<3^{-n}$ no puede tocar a dos trozos de $C_n$ (contendría un hueco entero), y cada uno de los $2^n$ trozos contiene puntos de $C$: $N(\varepsilon)\ge2^n$. Entonces

$$
\frac{n\ln2}{(n+1)\ln3}\le\frac{\ln N(\varepsilon)}{\ln(1/\varepsilon)}\le\frac{(n+1)\ln2}{n\ln3},
$$

y las dos cotas tienden a $\ln2/\ln3$ cuando $\varepsilon\to0$ (es decir, $n\to\infty$). $\blacksquare$

∎

El mismo razonamiento da la regla general: si un conjunto es unión de $N$ copias de sí mismo reducidas por la razón $r$, y las copias apenas se tocan (la **condición del conjunto abierto**, de Moran y de Hutchinson), entonces $D_0=\ln N/\ln(1/r)$. Con ella:

*Diagrama: **Tres fractales autosemejantes.** Cantor ($N=2$, $r=\tfrac13$, $D=0{,}630930$), Koch ($N=4$, $r=\tfrac13$, $D=1{,}261860$) y Sierpiński ($N=3$, $r=\tfrac12$, $D=1{,}584963$), con la recta ($D=1$) y el cuadrado ($D=2$) como referencia.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-2))

La curva de Koch tiene longitud infinita (el nivel $n$ mide $(4/3)^n$), área cero y dimensión $1{,}26$: una costa matemática. La **dimensión de Hausdorff** (*Hausdorff dimension*), que usa coberturas de tamaños distintos, coincide aquí con $D_0$, pero en general no.

**La dimensión de correlación.** Contar cajas pide una cuadrícula y muchísimos puntos. La **dimensión de correlación** (*correlation dimension*), que propusieron Grassberger y Procaccia en 1983, cuenta pares: si $x_1,\dots,x_M$ son puntos de la órbita sobre el atractor, sea

$$
C(\varepsilon)=\lim_{M\to\infty}\frac{\#\{(i,j):i\ne j,\ \lvert x_i-x_j\rvert<\varepsilon\}}{M(M-1)} ,\qquad C(\varepsilon)\approx\varepsilon^{D_2}.\tag{12.3}
$$

$C(\varepsilon)$ es la probabilidad de que dos puntos elegidos al azar de la órbita estén a menos de $\varepsilon$. No necesita cuadrícula, solo distancias.

**Proposición 12.6** (D₂ ≤ D₀). Sea $\mu$ la distribución de los puntos de la órbita y $A$ el conjunto donde viven. Entonces $D_2\le D_0$.

**Demostración · [Proposición 12.6](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-d2d0).** Se cubre $A\subset\mathbb R^m$ con una cuadrícula de celdas de lado $\varepsilon/\sqrt m$, de diámetro $\varepsilon$. Sean $M(\varepsilon)$ las celdas ocupadas y $p_i$ su probabilidad, con $\sum p_i=1$. Dos puntos de la misma celda están a menos de $\varepsilon$, así que

$$
C(\varepsilon)\ge\sum_ip_i^2\ge\frac{(\sum_ip_i)^2}{M(\varepsilon)}=\frac1{M(\varepsilon)},
$$

por la desigualdad de Cauchy-Schwarz. Tomando logaritmos, $\ln C\ge-\ln M$, y al dividir por $\ln\varepsilon<0$ se invierte la desigualdad: $\ln C/\ln\varepsilon\le\ln M/\ln(1/\varepsilon)$. Pasando al límite, $D_2\le D_0$. $\blacksquare$

∎

La igualdad vale si los puntos se reparten parejo; si la órbita pasa mucho más tiempo en unas regiones que en otras, $D_2<D_0$. Hay una familia $D_0\ge D_1\ge D_2\ge\dots$ (la **dimensión de información**, *information dimension*, es $D_1$).

**Medir una dimensión.** Se cuentan cajas de lado $2^{-k}$ para varios $k$, se grafica $\ln N$ contra $\ln(1/\varepsilon)$ y se lee la pendiente de un tramo recto. Con $M$ puntos, $N(\varepsilon)\le M$, así que cuando $\varepsilon$ es tan fino que cada caja tiene un solo punto la curva se aplana y la pendiente medida **baja**.

> **Laboratorio interactivo: Conteo de cajas: cubre una figura con cajas cada vez más pequeñas y lee la dimensión en la pendiente**
>
> Elige una figura y mueve «Cajas de lado $2^{-j}$» para ver las cajas ocupadas. En la gráfica, los puntos son $N$ contra $1/\varepsilon$; la recta verde es el ajuste en el tramo que eliges con «desde» y «hasta». Baja el número de puntos y mira cómo se aplana el final. Con Koch y $C\times C$ la pendiente oscila unas décimas, porque las cajas de lado $2^{-j}$ no encajan con las piezas de $3^{-n}$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-2

Con el atractor de Hénon y cajas de lado $2^{-3}$ a $2^{-10}$, la pendiente sale $1{,}236$ con cuatro millones de puntos y apenas $1{,}02$ con diez mil.

*Diagrama: **El conteo de cajas de Hénon.** $\log_2N$ contra $k$ para cajas de lado $2^{-k}$, con $10^4$, $10^5$ y $4\cdot10^6$ puntos. Los tres coinciden al principio; con pocos puntos la curva se aplana antes. Con cuatro millones la pendiente es $1{,}236$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-3))

*Diagrama: **Estimar la dimensión de un atractor.** Descartar el transitorio, reunir puntos, contar cajas, graficar $\ln N$ contra $\ln(1/\varepsilon)$ y buscar un tramo recto: si no hay, más puntos o menos escalas finas; si hay, su pendiente es $D$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-4))

## Estirar y plegar: el mecanismo del atractor extraño

> **Imagínalo así.** Un pastelero estira la masa al doble de largo, la corta por la mitad y apila una mitad sobre la otra. Si repite el gesto, una gota de colorante termina repartida en capas finísimas, y dos granitos que estaban pegados quedan en capas muy distintas. Así se mezcla la harina, y así se mezcla un atractor caótico.

Un atractor extraño necesita tres cosas. (a) Es **disipativo** (*dissipative*): el volumen se contrae (en Lorenz por $e^{-13{,}67\,t}$), así que el atractor mide cero. (b) Es **sensible**: en alguna dirección dos puntos vecinos se separan, $\lambda_1>0$. (c) Es **acotado**. Una región que se estira pero no puede salirse de su caja tiene que **plegarse** sobre sí misma; repetido, el pliegue da capas dentro de capas, y en la dirección transversal un conjunto de Cantor.

**Definición 12.7** (atractor extraño). Un atractor ([cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html)) es **extraño** (*strange*) si es caótico (su exponente mayor es positivo) y tiene estructura fractal (en general, una dimensión no entera).

**Observación 12.8** (caótico y fractal son cosas distintas). Son independientes. En el espacio de estados $[0,1]$, el atractor de la tienda es todo el intervalo: caótico y nada fractal. Y existen atractores extraños **no caóticos**, con exponentes no positivos (Grebogi, Ott, Pelikan y Yorke, 1984). En los ejemplos de este capítulo van juntas por el estirar y plegar: estirar da la sensibilidad, plegar da las capas.

El modelo más simple de estirar y plegar se resuelve a mano. Es una versión con contracción de la **aplicación del panadero** (*baker's map*).

**Definición 12.9** (el panadero disipativo). Sea $0<a<\tfrac12$. En $[0,1]^2$,

$$
B(x,y)=\begin{cases}(2x,\;a\,y)& x<\tfrac12,\\ (2x-1,\;a\,y+\tfrac12)& x\ge\tfrac12.\end{cases}\tag{12.4}
$$

Estira el cuadrado al doble en $x$, lo achata a $a$ en $y$, lo corta por la mitad y apila la mitad derecha sobre la izquierda, dejando un hueco de altura $\tfrac12-a$.

*Diagrama: **Estirar, cortar y apilar.** Un paso del panadero con $a=0{,}3$ y el resultado tras $1$, $2$ y $3$ pasos: $2$, $4$ y $8$ capas con huecos cada vez más finos.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-5))

**Teorema 12.10** (un atractor con dimensión y exponentes exactos). Con $0<a<\tfrac12$ y $S=[0,1]^2$, se cumple $B^n(S)=[0,1]\times K_n$ con $K_n$ unión de $2^n$ intervalos de longitud $a^n$, y el atractor es $\Lambda=[0,1]\times K$, donde $K=\bigcap K_n$ es un conjunto de Cantor autosemejante. Su dimensión es

$$
D_0=1+\frac{\ln2}{\ln(1/a)},\tag{12.5}
$$

los exponentes de Lyapunov son $\lambda_1=\ln2>0$ y $\lambda_2=\ln a<0$, y vale $D_0=1+\lambda_1/\lvert\lambda_2\rvert$.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-baker-dim).** La imagen del cuadrado es $[0,1]\times\big([0,a]\cup[\tfrac12,\tfrac12+a]\big)$, porque cada mitad en $x$ se estira a $[0,1]$ y la altura pasa a $a$. Si $B^n(S)=[0,1]\times K_n$, entonces $B^{n+1}(S)=B(B^n(S))=[0,1]\times(aK_n\cup(aK_n+\tfrac12))$, que es de la misma forma con $2^{n+1}$ intervalos de longitud $a^{n+1}$; son disjuntos porque $K_n\subset[0,1]$ da $aK_n\subset[0,a]$ y $aK_n+\tfrac12\subset[\tfrac12,\tfrac12+a]$, y $a<\tfrac12$. La intersección $\Lambda=\bigcap B^n(S)$ es $[0,1]\times K$ con $K=aK\cup(aK+\tfrac12)$: dos copias de razón $a$ separadas, y por la regla de autosemejanza $D_0(K)=\ln2/\ln(1/a)$. Para el producto con un intervalo, $N_\Lambda(\varepsilon)\approx\varepsilon^{-1}N_K(\varepsilon)$ (hay $1/\varepsilon$ cajas a lo largo de $x$ por cada caja de $K$), de donde [(12.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#eq:sd12-baker-d). El jacobiano es diagonal y constante, $\operatorname{diag}(2,a)$, y los exponentes son los logaritmos de sus entradas. $\blacksquare$

∎

Con $a=0{,}3$ sale $D_0=1+\ln2/\ln(10/3)=1{,}5757$; con $a\to\tfrac12$ las capas se tocan y $D_0\to2$.

**Observación 12.11** (no lo simules con x → 2x mod 1). Con $2x\bmod1$ en punto flotante binario cada paso corre los bits de $x$ y a los $53$ pasos solo queda cero, igual que en la tienda del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html). Para dibujar el atractor genera $x$ al azar y las alturas $y=\sum_{k\ge0}\epsilon_k\,a^{k}/2$ con $\epsilon_k$ bits al azar.

**La dimensión de Kaplan-Yorke.** Para un atractor cualquiera no hay una fórmula como [(12.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#eq:sd12-baker-d), pero los exponentes sugieren una. Se ordenan $\lambda_1\ge\lambda_2\ge\dots\ge\lambda_n$ y se toma el mayor $j$ con $\lambda_1+\dots+\lambda_j\ge0$. La **dimensión de Kaplan-Yorke** (*Kaplan-Yorke dimension*, abreviada $D_{KY}$) es

$$
D_{KY}=j+\frac{\lambda_1+\dots+\lambda_j}{\lvert\lambda_{j+1}\rvert}.\tag{12.6}
$$

Para el panadero es exacta. Kaplan y Yorke la propusieron en 1979 como conjetura para la dimensión de información $D_1$; se ha demostrado para atractores de superficies (Young, 1982). Para Lorenz, con $0{,}904$, $0$ y $-14{,}571$, da $2+0{,}904/14{,}571=2{,}062$: **el volumen es cero (se contrae) y aun así la dimensión pasa de $2$**: no son lo mismo, porque las láminas del atractor no llenan ninguna región.

## El mapa de Hénon

En 1976 Michel Hénon, astrónomo de Niza, buscó el mapa plano más simple con el mecanismo de la sección del atractor de Lorenz.

**Definición 12.12** (el mapa de Hénon)

$$
H(x,y)=\big(1-a\,x^2+y,\;b\,x\big),\qquad x_{n+1}=1-a\,x_n^2+y_n,\quad y_{n+1}=b\,x_n .\tag{12.7}
$$

**Observación 12.13** (La galería). **El mapa de Hénon** (entra aquí): $x_{n+1}=1-ax_n^2+y_n$, $y_{n+1}=bx_n$, con $a=1{,}4$ y $b=0{,}3$.

Se descompone en tres gestos, uno por cada ingrediente del panadero. Sean $\Phi(x,y)=(x,\;y+1-ax^2)$, $R_b(x,y)=(bx,\;y)$ y $T(x,y)=(y,x)$. Entonces $H=T\circ R_b\circ\Phi$: primero un **pliegue** que dobla el plano como una parábola, después una **contracción** horizontal por $b$ y al final un **intercambio** de ejes.

*Diagrama: **Un paso de Hénon.** Un rectángulo con rejilla, tras el pliegue $\Phi$, la contracción $R_b$ y el intercambio $T$. Cada gesto cambia el área por $1$, $b$ y $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-6))

**Proposición 12.14** (Hénon es invertible y contrae el área). Si $b\ne0$, $H$ es un difeomorfismo (*diffeomorphism*: biyección suave con inversa suave) de $\mathbb R^2$, con inversa $H^{-1}(x',y')=\big(y'/b,\;x'-1+a\,y'^2/b^2\big)$, y $\det DH=-b$ en todo punto. Si $0<b<1$, $H$ multiplica las áreas por $b$ en cada paso. Los exponentes cumplen $\lambda_1+\lambda_2=\ln b$.

**Demostración · [Proposición 12.14](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-henon-inv).** De $y'=bx$ sale $x=y'/b$, y de $x'=1-ax^2+y$ sale $y=x'-1+ax^2$: así queda definida $H^{-1}$, suave si $b\ne0$. El jacobiano es $\begin{pmatrix}-2ax&1\\b&0\end{pmatrix}$, de determinante $-b$ para todo $(x,y)$. El área de la imagen de una región es la integral de $\lvert\det DH\rvert=b$ sobre ella (cambio de variables), es decir, $b$ veces la anterior. Si $\mathbf u_n$ es un vector tangente, el área de un paralelogramo de lados $\mathbf u,\mathbf v$ crece por $\lvert\det DH\rvert$ en cada paso, y su tasa de crecimiento media es $\lambda_1+\lambda_2$; luego $\lambda_1+\lambda_2=\ln\lvert\det DH\rvert=\ln b$. $\blacksquare$

∎

Con $b=0{,}3$, tras diez pasos el área queda multiplicada por $0{,}3^{10}=5{,}9\cdot10^{-6}$: de esa contracción nace un atractor de área cero.

**Proposición 12.15** (los puntos fijos de Hénon). Los puntos fijos cumplen $ax^2+(1-b)x-1=0$ e $y=bx$, y existen si $(1-b)^2+4a>0$. En ellos, los multiplicadores son $\lambda=-ax\pm\sqrt{a^2x^2+b}$.

**Demostración · [Proposición 12.15](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-henon-fijos).** $x=1-ax^2+y$ con $y=bx$ da $ax^2+(1-b)x-1=0$. El polinomio característico de $\begin{pmatrix}-2ax&1\\b&0\end{pmatrix}$ es $\lambda^2+2ax\,\lambda-b=0$. $\blacksquare$

∎

Con $a=1{,}4$ y $b=0{,}3$: $x=0{,}631354$ y $-1{,}131354$. El primero, $(0{,}631354;\,0{,}189406)$, tiene multiplicadores $-1{,}923739$ y $0{,}155946$; el segundo, $(-1{,}131354;\,-0{,}339406)$, $3{,}259822$ y $-0{,}092030$. Los dos son **sillas**: uno de módulo mayor que $1$ y otro menor. El multiplicador negativo $-1{,}92$ significa que la variedad inestable se refleja en cada paso (hay un pliegue), y el producto de los dos multiplicadores es $-b$, como debe.

*Diagrama: **Hénon visto de cerca.** El atractor completo y dos ampliaciones sucesivas; en cada una, cada banda se descompone en otras.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-7))

El atractor numérico es una curva con capas: lisa a lo largo de la banda y Cantor a lo ancho. Se parece a la clausura de la variedad inestable de la silla $(0{,}631;\,0{,}189)$, que se pliega una y otra vez sobre sí misma. Sus números:

- Exponentes $\lambda_1=0{,}419$ y $\lambda_2=-1{,}623$ (suman $\ln0{,}3=-1{,}204$, como dice [Proposición 12.14](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-henon-inv)), así que hay caos.
- Kaplan-Yorke: $D_{KY}=1+0{,}419/1{,}623=1{,}258$.
- Conteo de cajas: la pendiente con cuatro millones de puntos es $1{,}236$ y baja con menos puntos; las estimaciones cuidadosas dan $1{,}261\pm0{,}003$. La de correlación sale cerca de $1{,}2$ ($1{,}21\pm0{,}01$ en el artículo de 1983), un poco menor, como dice [Proposición 12.6](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-d2d0).

> **Laboratorio interactivo: Hénon: itera el mapa y haz zoom en el atractor para ver la estructura que se repite**
>
> Toca o arrastra en el atractor completo para elegir una zona, y sube la ampliación. La órbita sigue iterando y llena la zona de puntos. Prueba $a$ más chico: el atractor se vuelve un ciclo. La lectura da los exponentes y la dimensión de Kaplan-Yorke con los valores de la galería.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-3

Una advertencia de rigor: Benedicks y Carleson **demostraron** (1991) que el atractor es caótico para $b$ chico y un conjunto de valores de $a$ de medida positiva cerca de $2$. Para $a=1{,}4$, $b=0{,}3$ hay evidencia numérica, no demostración.

### Práctica (en la terminal): Estimar la dimensión del atractor de Hénon

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a contar cajas y pares de puntos del atractor de Hénon y compararlos con los exponentes. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `henon.py` y ejecútalo con `python henon.py`. Tarda menos de un minuto.

```
"""Dimensión de conteo de cajas y de correlación del atractor de Hénon, y su exponente de Lyapunov.

Uso: python henon.py   (tarda menos de un minuto)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial import cKDTree

sys.stdout.reconfigure(encoding="utf-8")

a, b = 1.4, 0.3

# 1. Puntos fijos y multiplicadores: x = 1 - a x² + b x  →  a x² + (1 - b) x - 1 = 0
for signo in (1, -1):
    x = (-(1 - b) + signo * np.sqrt((1 - b) ** 2 + 4 * a)) / (2 * a)
    mult = np.linalg.eigvals([[-2 * a * x, 1], [b, 0]]).real
    print(f"punto fijo ({x:.6f}, {b * x:.6f}), multiplicadores {mult[0]:.6f} y {mult[1]:.6f}")

# 2. Cuatro millones de puntos: 4000 órbitas en paralelo, 1000 pasos cada una (se descartan 100).
#    A la vez se sigue un vector tangente en cada una para estimar el exponente mayor.
rng = np.random.default_rng(2026)
X = rng.random(4000) * 0.1
Y = rng.random(4000) * 0.1
u = np.tile([[1.0], [0.0]], (1, 4000))
suma = np.zeros(4000)
nube = []
for i in range(1100):
    j1 = -2 * a * X * u[0] + u[1]
    j2 = b * u[0]
    X, Y = 1 - a * X * X + Y, b * X
    n = np.hypot(j1, j2)
    u = np.array([j1, j2]) / n
    if i >= 100:
        suma += np.log(n)
        nube.append(np.array([X, Y]))
P = np.concatenate(nube, axis=1)
l1 = suma.mean() / 1000
l2 = np.log(b) - l1  # la suma de los exponentes es ln|det| = ln b
print(f"exponentes {l1:.3f} y {l2:.3f}; suma = ln b = {np.log(b):.3f}; Kaplan-Yorke {1 + l1 / abs(l2):.3f}")

# 3. Conteo de cajas de lado 2^-k
def cuenta(P, ks):
    N = []
    for k in ks:
        e = 2.0 ** -k
        ix = np.floor((P[0] + 2) / e).astype(np.int64)
        iy = np.floor((P[1] + 2) / e).astype(np.int64)
        N.append(len(np.unique(ix * 10**7 + iy)))
    return np.array(N)

ks = np.arange(3, 11)
for etiqueta, Q in (("4 millones de puntos", P), ("10 mil puntos", P[:, :10_000])):
    N = cuenta(Q, ks)
    pendiente = np.polyfit(ks * np.log(2), np.log(N), 1)[0]
    print(f"{etiqueta}: N = {N.tolist()}; pendiente {pendiente:.3f}")
N = cuenta(P, ks)

# 4. Dimensión de correlación: fracción de pares de puntos a distancia menor que r
Q = P[:, :40_000].T
arbol = cKDTree(Q)
r = 2.0 ** -np.arange(3, 11)
C = (arbol.count_neighbors(arbol, r) - len(Q)) / (len(Q) * (len(Q) - 1))
sel = (r >= 2.0**-9) & (r <= 2.0**-4)
d2 = np.polyfit(np.log(r[sel]), np.log(C[sel]), 1)[0]
print(f"dimensión de correlación (r entre 2^-9 y 2^-4, 40 mil puntos): {d2:.3f}")

fig, (izq, der) = plt.subplots(1, 2, figsize=(11, 4.2))
izq.plot(P[0, :200_000], P[1, :200_000], ",", color="tab:blue")
izq.set_title("El atractor de Hénon (a = 1,4; b = 0,3)")
izq.set_xlabel("x")
izq.set_ylabel("y")
der.plot(ks * np.log(2), np.log(N), "o-", label="cajas: ln N")
der.plot(np.log(1 / r), np.log(C), "s--", label="correlación: ln C")
der.set_xlabel("ln(1/ε)")
der.legend()
der.set_title("La pendiente es la dimensión")
fig.tight_layout()
plt.savefig("henon.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
punto fijo (0.631354, 0.189406), multiplicadores -1.923739 y 0.155946
punto fijo (-1.131354, -0.339406), multiplicadores 3.259822 y -0.092030
exponentes 0.419 y -1.623; suma = ln b = -1.204; Kaplan-Yorke 1.258
4 millones de puntos: N = [63, 148, 349, 833, 1931, 4558, 10600, 25723]; pendiente 1.236
10 mil puntos: N = [63, 148, 343, 792, 1741, 3432, 5554, 7480]; pendiente 1.018
dimensión de correlación (r entre 2^-9 y 2^-4, 40 mil puntos): 1.202
```

**Qué observar:** con cuatro millones de puntos la pendiente de las cajas es $1{,}236$, un poco menos que $D_{KY}=1{,}258$, y con diez mil cae a $1{,}02$. La dimensión de correlación sale cerca de $1{,}2$, menor que la de cajas, como pide $D_2\le D_0$. El programa guarda `henon.png`.

> **En la práctica.** Con una serie medida (un voltaje, una presión) la dimensión de correlación se estima igual, tras reconstruir el espacio de estados con retardos (Takens, [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)). `nolds` en Python y DynamicalSystems.jl en Julia ya traen estas medidas y los exponentes.

## La herradura de Smale

En 1960, en Río de Janeiro, Stephen Smale estudió una carta de Norman Levinson sobre el oscilador de van der Pol forzado. De ahí sacó un mapa del cuadrado que **estira, pliega y vuelve a colocar** la figura, que publicó en 1967: la **herradura** (*horseshoe*). Es el esqueleto matemático del caos, y se puede demostrar mucho sobre ella.

Para tener cuentas exactas se usa una versión lineal. Sea $S=[0,1]^2$, con $V_0=[0,\tfrac13]\times[0,1]$ y $V_1=[\tfrac23,1]\times[0,1]$ (franjas verticales), y $H_0=[0,1]\times[0,\tfrac13]$ y $H_1=[0,1]\times[\tfrac23,1]$ (franjas horizontales). La **herradura lineal** $f$ está definida solo sobre $V_0\cup V_1$:

$$
f(x,y)=\Big(3x,\ \tfrac y3\Big)\ \text{en }V_0,\qquad f(x,y)=\Big(3-3x,\ 1-\tfrac y3\Big)\ \text{en }V_1 .\tag{12.8}
$$

En $V_0$ estira por $3$ en horizontal y achata por $3$ en vertical; en $V_1$ lo hace con un giro de $180°$. La imagen del cuadrado entero (con el tercio central estirado fuera de $S$) es una U que cruza $S$ en $H_0$ y $H_1$: $f(V_0)=H_0$ y $f(V_1)=H_1$. Los puntos del tercio central **escapan** de $S$.

*Diagrama: **Una herradura.** Izquierda: el cuadrado con $V_0$ y $V_1$. Centro: su imagen, estirada y doblada en U, cuyas patas son $H_0$ y $H_1$. Derecha: los $16$ rectángulos de los puntos que no escapan en dos pasos hacia cada lado.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-8))

> **Laboratorio interactivo: La herradura: estira y pliega un cuadrado varias veces y mira qué puntos no escapan nunca**
>
> Sube los pasos hacia delante y hacia atrás para ver las franjas que sobreviven. Arrastra el punto para leer su itinerario, o escríbelo. Lanza $2000$ puntos y cuenta cuántos sobreviven. Los iterados hacia delante se marcan con números positivos y los de hacia atrás con negativos.
>
> Arrastra el punto de color. Los números marcan sus iterados: positivos hacia delante, negativos hacia atrás. Si escribes un itinerario, el punto se coloca solo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-4

Quedan por definir los puntos que no escapan **nunca**, ni al futuro ni al pasado: $\Lambda=\{p\in S:\ f^k(p)\text{ está definido y en }V_0\cup V_1\text{ para todo }k\in\mathbb Z\}$. Cada $p\in\Lambda$ tiene un **itinerario** (*itinerary*) $s_k\in\{0,1\}$, con $f^k(p)\in V_{s_k}$. Sea $\Sigma_2^{\mathbb Z}$ el conjunto de sucesiones bi-infinitas de ceros y unos, con la distancia $d(s,t)=\sum_{k\in\mathbb Z}\lvert s_k-t_k\rvert/2^{\lvert k\rvert}$, y $\sigma$ el desplazamiento $(\sigma s)_k=s_{k+1}$, que ahora se puede deshacer.

**Lema 12.16** (las franjas del itinerario). Para cada palabra $s_0\dots s_n$, el conjunto $VS(s_0\dots s_n)=\{p:f^k(p)\in V_{s_k},\ 0\le k\le n\}$ es una franja vertical $[\alpha,\alpha+3^{-(n+1)}]\times[0,1]$. Para $s_{-1}\dots s_{-n}$, el conjunto $HS=\{p:\ f^{-k}(p)\text{ existe y está en }V_{s_{-k}},\ 1\le k\le n\}$ es una franja horizontal $[0,1]\times[\beta,\beta+3^{-n}]$. La unión de las franjas verticales de nivel $n$ es $C_{n+1}\times[0,1]$, con $C_{n+1}$ el nivel $n+1$ del [Definición 12.1](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-cantor).

**Demostración · [Lema 12.16](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-franjas).** Por inducción en $n$. Para $n=0$, $VS(s_0)=V_{s_0}$. Supón que $VS(s_1\dots s_n)=[\alpha,\alpha+w]\times[0,1]$ con $w=3^{-n}$. Entonces $VS(s_0\dots s_n)=V_{s_0}\cap f^{-1}\big(VS(s_1\dots s_n)\big)$, y como $f$ lleva $V_{s_0}$ linealmente sobre $H_{s_0}$, que cruza todo el ancho de $S$, la preimagen de la franja vertical es una franja vertical de ancho $w/3$ que sigue cubriendo toda la altura (el giro de $180°$ solo la refleja). Las horizontales son análogas con $f^{-1}$, con los papeles de $x$ e $y$ cambiados. Sea $U_n$ la unión de los anchos de las franjas de nivel $n$. Las ramas inversas de $f$ son $x\mapsto x/3$ y $x\mapsto1-x/3$, así que $U_n=\tfrac13U_{n-1}\cup\big(1-\tfrac13U_{n-1}\big)$, con $U_0=C_1$. Como $C_n$ es simétrico ($1-C_n=C_n$), $1-\tfrac13C_n=\tfrac23+\tfrac13C_n$ y por tanto $U_n=\tfrac13C_n\cup(\tfrac23+\tfrac13C_n)=C_{n+1}$. $\blacksquare$

∎

**Teorema 12.17** (la herradura lineal es el desplazamiento de dos símbolos). La aplicación $\varphi:\Lambda\to\Sigma_2^{\mathbb Z}$ que a cada punto le da su itinerario es un homeomorfismo (*homeomorphism*) y $\varphi\circ f=\sigma\circ\varphi$ sobre $\Lambda$. Además $\Lambda=C\times C$.

**Demostración · [Teorema 12.17](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-conjugacion).** *Conmuta:* $f^k(f(p))=f^{k+1}(p)$ da $s_k(f(p))=s_{k+1}(p)$. *Inyectiva:* si $p,q$ tienen el mismo itinerario, para cada $n$ están en el rectángulo $VS(s_0\dots s_n)\cap HS(s_{-1}\dots s_{-n})$, de lados $3^{-(n+1)}$ y $3^{-n}$; como los lados tienden a cero, $p=q$. *Sobreyectiva:* dada $s$, los rectángulos $R_n=VS(s_0\dots s_n)\cap HS(s_{-1}\dots s_{-n})$ son no vacíos (una franja vertical y una horizontal de $S$ siempre se cortan), compactos y encajados, y su intersección es un punto $p$ que cumple $f^k(p)\in V_{s_k}$ para todo $k$: $\varphi(p)=s$. *Continua y con inversa continua:* $V_0$ y $V_1$ están a distancia $\tfrac13$. Si $p,q\in\Lambda$ cumplen $\lvert x_p-x_q\rvert<3^{-(n+1)}$ y $\lvert y_p-y_q\rvert<3^{-(n+1)}$, ambos están en la misma $V_i$; $f$ multiplica la diferencia en $x$ por $3$ y la en $y$ la divide por $3$, así que la hipótesis persiste hasta el paso $n$ hacia delante y, con $f^{-1}$, hacia atrás: los itinerarios coinciden en $\lvert k\rvert\le n$, y $d(\varphi p,\varphi q)\le2^{-n+1}$. A la inversa, si $s,t$ coinciden en $\lvert k\rvert\le n$, los puntos están en el mismo rectángulo de lados $3^{-n}$ y $3^{-(n+1)}$. Para $\Lambda=C\times C$: por el lema, los puntos con $f^k(p)\in V_0\cup V_1$ para $0\le k\le n$ son $C_{n+1}\times[0,1]$, y los que lo cumplen hacia atrás son $[0,1]\times C_n$; la intersección sobre todos los $n$ es $C\times C$. $\blacksquare$

∎

Como el desplazamiento de dos símbolos bi-infinito es caótico según Devaney (se prueba como en el [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)), $f$ restringida a $\Lambda$ también: los puntos periódicos son densos, hay una órbita densa y hay sensibilidad. La conjugación cuenta los puntos periódicos sin buscarlos: hay $2^n$ puntos fijos de $f^n$, uno por cada palabra de $n$ símbolos que se repite. Y como $\Lambda=C\times C$, tiene área cero y dimensión $2\ln2/\ln3=1{,}2619$.

**La herradura no es un atractor:** es un **repulsor** (*repeller*). Sobreviven $n$ pasos hacia delante los puntos de $C_n\times[0,1]$, una fracción $(2/3)^n$ que decae a razón $\ln(3/2)=0{,}405$ por paso. Casi todo punto escapa y el caos de $\Lambda$ es **transitorio** (como en Lorenz entre $\rho=13{,}93$ y $24{,}06$, [cap. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html)). Y es **robusta**: una perturbación pequeña conserva un conjunto invariante conjugado con el desplazamiento. Por el teorema de Smale-Birkhoff (sin demostración), un mapa del plano tiene una herradura (para alguna iterada) cerca de cada punto homoclínico transversal, es decir, donde la variedad estable y la inestable de una silla se cruzan de lado. Con $a=1{,}4$ el atractor no es una herradura (la herradura es un repulsor); lo que conserva de ella es el mecanismo.

## El atractor de Rössler y el péndulo forzado

### El atractor de Rössler

Otto Rössler buscó en 1976 el flujo caótico más simple, con una sola no linealidad.

**Observación 12.18** (La galería). **El atractor de Rössler** (entra aquí): $x'=-y-z$, $y'=x+ay$, $z'=b+z(x-c)$, con $a=b=0{,}2$ y $c=5{,}7$.

La geometría se lee de las ecuaciones. En el plano $(x,y)$ hay un foco inestable (*unstable focus*): la órbita **espirala hacia fuera** (estira). Mientras $x<c$, la ecuación $z'=b+z(x-c)$ mantiene $z$ casi en cero; cuando $x$ pasa de $c$, $z$ crece y levanta la órbita, que cae después sobre el centro del plano (pliega y reinyecta). Sus puntos fijos cumplen $z=-y$, $x=-ay$ y $ay^2+cy+b=0$: el interior es $(0{,}007;\,-0{,}035;\,0{,}035)$, con valores propios $0{,}097\pm0{,}995\,i$ y $-5{,}687$ (un foco inestable en el plano), y el exterior $(5{,}69;\,-28{,}46;\,28{,}46)$, con $\pm5{,}43\,i$ y $0{,}193$.

El divergente del campo es $a+x-c$, casi siempre negativo. Los exponentes son $0{,}071$; $0$; $-5{,}39$. Suman $-5{,}32$, que coincide con la media de $a+x-c$ a lo largo de la órbita ($\langle x\rangle=0{,}18$). Con $j=2$, $D_{KY}=2+0{,}071/5{,}39=2{,}013$: casi una superficie, pero no del todo. El exponente $-5{,}39$ aplasta tanto que, visto de lado, el atractor parece una **hoja con muchos pliegues** y su dinámica se reduce a un mapa unidimensional.

### La sección de Poincaré

Para ver ese mapa se mira la órbita solo cuando cruza una superficie.

**Definición 12.19** (sección de Poincaré y mapa de primer retorno). Sea un flujo en $\mathbb R^n$ y $\Sigma$ una hipersuperficie de dimensión $n-1$ que las órbitas cruzan **transversalmente** (nunca tangentes). La **sección de Poincaré** (*Poincaré section*) es el conjunto de cortes de una órbita con $\Sigma$ en un sentido fijado. El **mapa de primer retorno** (*first-return map*) $P$ lleva cada punto de $\Sigma$ en el siguiente corte de su órbita.

Sirve porque convierte un flujo de dimensión $n$ en un **mapa** de dimensión $n-1$, y conserva lo esencial: un punto fijo de $P$ es una órbita periódica del flujo y su multiplicador es el del ciclo, y un atractor del flujo se corta en un atractor de $P$ con una dimensión menos (si el flujo tiene $D$, la sección tiene $D-1$). En Rössler con $\Sigma=\{y=0,\ x>0\}$, cruzada con $y$ creciente, se corta una vez por vuelta, cada $5{,}9$ unidades de tiempo.

*Diagrama: **Rössler y su retorno.** A la izquierda, la órbita proyectada en el plano $(x,y)$ y la sección $y=0$, $x>0$. A la derecha, el mapa de primer retorno $x_n\mapsto x_{n+1}$: es casi una curva, no monótona, que estira donde sube y pliega donde baja.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-9))

Cuando $c$ crece, la sección pasa de un punto fijo ($c=2{,}5$) a dos ($c=3{,}5$) y a cuatro ($c=4$) por duplicación de período, y con $c=4{,}3$ el corte ya no se repite: es la ruta de Feigenbaum del [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html) dentro de un flujo.

### El péndulo forzado

**Observación 12.20** (La galería). **El péndulo forzado** (entró en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html) como péndulo y aquí se fuerza): $\theta''+0{,}5\,\theta'+\operatorname{sen}\theta=1{,}5\cos(\tfrac23t)$. Su rozamiento ($0{,}5$) es mayor que el del péndulo del cap. 1 ($0{,}2$).

Un péndulo con rozamiento y un impulso periódico de amplitud $F$ no es un sistema autónomo. Con $\varphi=\tfrac23t$, el sistema $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-0{,}5\,\omega+F\cos\varphi$, $\varphi'=\tfrac23$ es un flujo en el espacio $S^1\times\mathbb R\times S^1$. La sección natural es **estroboscópica** (*stroboscopic*): se mira $(\theta\bmod2\pi,\ \omega)$ una vez por período del forzamiento, $T=2\pi/\Omega=3\pi\approx9{,}42$. El mapa de retorno es entonces un mapa del plano (un cilindro), y la sección es la fotografía de un estroboscopio.

El divergente del campo $(\omega,\ -\operatorname{sen}\theta-0{,}5\,\omega+F\cos\varphi,\ \tfrac23)$ es $-0{,}5$, constante: la suma de los tres exponentes es exactamente $-0{,}5$. Con $F=1{,}5$ el exponente mayor es $0{,}112\pm0{,}003$; el segundo es $0$ (la dirección de la órbita) y el tercero $-0{,}612$. Así $D_{KY}=2+0{,}112/0{,}612=2{,}183$, y la sección tiene dimensión $1{,}18$.

> **Laboratorio interactivo: El péndulo forzado y su sección de Poincaré: mueve la amplitud $F$ y mira qué forma toma la nube de puntos de la sección**
>
> Con $F=1{,}5$ la sección es una nube con pliegues y el exponente es $\approx0{,}112$. Mueve $F$ despacio. La lectura cuenta cuántos puntos distintos hay entre los últimos $60$ y estima el exponente. ¿Para qué valores de $F$ la nube se reduce a unos pocos puntos? Cuenta cuántos puntos hay justo antes de que reaparezca la nube.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-5

*Diagrama: **La sección del péndulo y la ruta a su caos.** Izquierda: la sección con $F=1{,}5$, con sus pliegues. Derecha: la velocidad $\omega$ de la sección contra $F$: ramas periódicas, duplicaciones de período, zonas llenas de puntos (caos) y ventanas periódicas dentro de ellas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-10))

En el diagrama de la derecha se ve la ruta que ya conocemos: ramas de un punto, que se duplican a $2$ y $4$ antes de caer en la zona caótica, y ventanas periódicas dentro del caos.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Cantor: ¿cuántos intervalos tiene $C_6$, cuánto mide cada uno, cuánta longitud queda y cuánta se ha quitado?

**Pista.** Son $2^n$ intervalos de longitud $3^{-n}$.

**Solución.** $64$ intervalos de longitud $1/729$; quedan $64/729=(2/3)^6=0{,}087791$ y se han quitado $665/729=0{,}912209$.

**Ejercicio 12.2** ★☆☆. Demuestra que $\tfrac14\in C$ escribiéndolo en base 3, y que $\tfrac12\notin C$.

**Pista.** Suma una serie geométrica de cifras $2$ en lugares alternados.

**Solución.** $\sum_{k\ge1}2\cdot9^{-k}=2\cdot\tfrac18=\tfrac14$, es decir, $\tfrac14=0{,}0202\dots_3$: solo cifras $0$ y $2$, y está en $C$. En cambio $\sum_{k\ge1}3^{-k}=\tfrac12$, es decir, $\tfrac12=0{,}111\dots_3$, que está en el tercio central $(\tfrac13,\tfrac23)$ y se quitó en el primer paso.

**Ejercicio 12.3** ★★☆. Se construye un «Cantor» quitando en cada paso el tramo central de longitud $\tfrac12$ del intervalo (quedan dos de razón $\tfrac14$). ¿Qué dimensión tiene? ¿Qué razón $r$ da dimensión $0{,}756471$?

**Pista.** Dos copias de razón $r$: $D=\ln2/\ln(1/r)$.

**Solución.** $D=\ln2/\ln4=\tfrac12$. Para $D=0{,}756471$ hace falta $\ln(1/r)=\ln2/0{,}756471=0{,}916291=\ln2{,}5$, es decir $r=0{,}4$: se quita el quinto central.

**Ejercicio 12.4** ★★☆. Demuestra que $C$ es **perfecto** (*perfect set*): es cerrado y no tiene puntos aislados.

**Pista.** Los extremos de los intervalos de $C_n$ están en $C$.

**Solución.** Es cerrado por la proposición de la medida. Sea $x\in C$ y $n\ge0$: $x$ está en un intervalo de $C_n$ de longitud $3^{-n}$, cuyos dos extremos están en $C$. Alguno de los dos es distinto de $x$ y está a distancia a lo sumo $3^{-n}$. Entonces hay puntos de $C$, distintos de $x$, arbitrariamente cerca: $x$ no es aislado.

**Ejercicio 12.5** ★★☆. Con los exponentes de Rössler $0{,}071$; $0$ y $-5{,}39$, calcula $D_{KY}$ y, sabiendo que la divergencia es $a+x-c$, la media de $x$ en el atractor.

**Pista.** La suma de los exponentes es la media de la divergencia.

**Solución.** $D_{KY}=2+0{,}071/5{,}39=2{,}0132$. Como $\sum\lambda_i=-5{,}319=0{,}2+\langle x\rangle-5{,}7$, sale $\langle x\rangle=0{,}181$.

**Ejercicio 12.6** ★★☆. En el panadero disipativo, halla $a$ para que $D_0=1{,}5$ y explica qué pasa cuando $a\to\tfrac12$ y cuando $a\to0$.

**Pista.** Resuelve $1+\ln2/\ln(1/a)=1{,}5$.

**Solución.** $\ln(1/a)=2\ln2$, así que $a=\tfrac14$. Si $a\to\tfrac12$, las capas se tocan, $K\to[0,1]$ y $D_0\to2$: el atractor llena el cuadrado. Si $a\to0$, $D_0\to1$: las capas se aplastan y el atractor es casi un segmento.

**Ejercicio 12.7** ★★☆. En la herradura lineal, halla los puntos fijos de $f$ y la órbita de período $2$ con itinerario $0101\dots$; cuenta los puntos de período mínimo $3$.

**Pista.** Todo itinerario periódico de período $n$ da un punto fijo de $f^n$. La coordenada $x$ sale del futuro y la $y$ del pasado.

**Solución.** Itinerario $000\dots$: $(0,0)$. Itinerario $111\dots$: $x=1-x/3$ da $x=\tfrac34$ y lo mismo en $y$: $(\tfrac34,\tfrac34)$. Para $0101\dots$ (futuro $s_0=0,s_1=1,\dots$; pasado $s_{-1}=1,s_{-2}=0,\dots$): $x=\tfrac13\big(1-\tfrac x3\big)$, $x=\tfrac3{10}$, e $y=1-\tfrac13\cdot\tfrac y3$, $y=\tfrac9{10}$. Así $f(0{,}3;\,0{,}9)=(0{,}9;\,0{,}3)$ y $f(0{,}9;\,0{,}3)=(0{,}3;\,0{,}9)$. Hay $2^3=8$ puntos fijos de $f^3$, de los cuales $2$ son fijos de $f$: quedan $6$ de período mínimo $3$ (dos órbitas).

**Ejercicio 12.8** ★★★. Un punto al azar de $S$, con distribución uniforme, ¿cuántos pasos hacia delante sobrevive en promedio? Relaciónalo con $\ln(3/2)$.

**Pista.** La probabilidad de sobrevivir al menos $n$ pasos es el área de $C_n\times[0,1]$.

**Solución.** $P(\text{sobrevivir}\ge n)=(2/3)^n$. El número medio de pasos que sobrevive es $\sum_{n\ge1}(2/3)^n=2$. La probabilidad decae como $e^{-\gamma n}$ con $\gamma=\ln(3/2)=0{,}405$: la **tasa de escape**. En el laboratorio, de $2000$ puntos sobreviven aproximadamente $2000\cdot(2/3)^n$ ($395$ con $n=4$), con fluctuaciones de unos $\pm18$.

**Ejercicio 12.9** ★★★. Demuestra que los exponentes del péndulo forzado suman $-0{,}5$, y con $\lambda_1=0{,}112$ halla los otros dos y $D_{KY}$.

**Pista.** La suma de los exponentes es la media de la divergencia del campo. Un exponente de una órbita no fija es $0$.

**Solución.** La divergencia es $0-0{,}5+0=-0{,}5$, constante: $\sum\lambda_i=-0{,}5$. Uno es $0$ (la dirección del flujo), así que $\lambda_3=-0{,}5-0{,}112=-0{,}612$ y $D_{KY}=2+0{,}112/0{,}612=2{,}183$.

## Con la IA

### Prompt para la IA: Ponme a prueba con dimensiones fractales

```
Dame los datos de un conteo de cajas y yo calcularé la dimensión. Después dime dónde hay sesgos: pocos puntos, escalas demasiado finas o cajas mal alineadas.
```

### Prompt para la IA: Revisa mi demostración con la herradura

```
Te paso mi argumento de que un conjunto invariante de un mapa plano es conjugado con el desplazamiento de dos símbolos. Comprueba las franjas, el reparto de expansión y contracción y la continuidad. Señala el primer paso débil.
```

## La idea clave

Un atractor extraño es lo que queda cuando un sistema acotado y disipativo **estira** en una dirección (exponente positivo) y **pliega** para volver a caber (capas dentro de capas, estructura de Cantor). Esa estructura se mide con una dimensión no entera: de conteo de cajas, de correlación o, con los exponentes, de Kaplan-Yorke. La herradura de Smale es el modelo exacto: estirar y plegar equivale al desplazamiento de dos símbolos. **Un atractor extraño estira y pliega: por eso es fractal y por eso es caótico.**

## Pruébate

### Pruébate

- **¿Por qué el conjunto de Cantor mide cero y no es numerable?**
  Respuesta: Se quitan longitudes que suman $1$, pero sus puntos corresponden a las sucesiones de cifras $0$ y $2$, que no son numerables.
- **¿Cuál es la dimensión del conjunto de Cantor y cómo sale?**
  Respuesta: $\ln2/\ln3=0{,}6309$: dos copias a razón $\tfrac13$, o $2^n$ cajas de lado $3^{-n}$.
- **¿Por qué la pendiente del conteo baja con pocos puntos?**
  Respuesta: Con un solo punto por caja, $N$ deja de crecer y la curva se aplana.
- **¿Por qué se cumple $D_2\le D_0$?**
  Respuesta: Los pares dentro de la misma celda dan $C(\varepsilon)\ge1/M(\varepsilon)$ por Cauchy-Schwarz.
- **¿Qué dice $\lambda_1+\lambda_2=\ln b$ de Hénon?**
  Respuesta: Que el área se contrae por $b$ en cada paso: es $\ln\lvert\det DH\rvert$.
- **¿Por qué la herradura no es un atractor?**
  Respuesta: Solo sobrevive una fracción $(2/3)^n$ a $n$ pasos: casi todo punto escapa, y el caos es transitorio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué conjunto numerable tiene dimensión de caja $1$ y dimensión de Hausdorff $0$?
   Pista: busca «countable set box-counting dimension Hausdorff dimension rationals».
2. ¿Qué es una medida de Sinai-Ruelle-Bowen (SRB) y por qué es la «natural» de un atractor?
   Pista: busca «SRB measure physical measure attractor».
3. ¿Qué es el espectro multifractal $D_q$ y qué dice de cómo se reparte la medida sobre un atractor?
   Pista: busca «multifractal spectrum generalized dimensions D_q».
4. ¿Qué es la entropía topológica y cuánto vale la de la herradura?
   Pista: busca «topological entropy of the Smale horseshoe».
5. ¿Qué es el mapa de Lozi y por qué se ha demostrado que su atractor extraño es caótico, a diferencia del de Hénon?
   Pista: busca «Lozi map strange attractor Misiurewicz proof».

## Para saber más

### Para saber más

- [Hénon, «A two-dimensional mapping with a strange attractor» (1976)](https://projecteuclid.org/journals/communications-in-mathematical-physics/volume-50/issue-1/A-two-dimensional-mapping-with-a-strange-attractor/cmp/1103900150.full) · el artículo original, en inglés
- [Horseshoe map](https://en.wikipedia.org/wiki/Horseshoe_map) · la herradura de Smale, en inglés
- [nolds](https://nolds.readthedocs.io/en/latest/) · medidas de dimensión y exponentes de series de tiempo en Python, en inglés
- [DynamicalSystems.jl](https://juliadynamics.github.io/DynamicalSystems.jl/stable/) · sistemas dinámicos y caos en Julia, en inglés

---

# Osciladores acoplados y sincronización: del péndulo de Huygens al modelo de Kuramoto

*En 1665, enfermo y en cama, Christiaan Huygens vio que dos relojes de péndulo colgados de la misma viga acababan balanceándose al unísono, en sentido contrario. Nadie los empujaba: se hablaban a través de la madera. Este capítulo convierte esa observación en matemática. Primero reduce un oscilador a su fase y estudia el flujo en el círculo; después acopla dos osciladores y demuestra cuándo se anclan, cuánto tarda el batido y qué pasa en el toro; sigue con las lenguas de Arnold y la escalera del diablo del mapa del círculo; y termina con el modelo de Kuramoto, donde cien osciladores se ponen de acuerdo de golpe al cruzar un acoplamiento crítico que se calcula en una línea.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Los relojes de Huygens y la sincronización

En febrero de 1665 Christiaan Huygens, que llevaba unos días en cama por una enfermedad, miró dos de sus relojes de péndulo, colgados uno junto al otro de la misma viga, y notó algo raro: los péndulos se movían en sentidos contrarios, siempre, con una precisión que ningún reloj tiene por separado. Si los perturbaba, al cabo de un rato volvían a ponerse de acuerdo. Huygens lo atribuyó, con razón, a una «simpatía» transmitida por la viga: el movimiento de cada péndulo mueve un poco la madera, y la madera empuja al otro. Hoy el fenómeno se llama **sincronización** (*synchronization*): dos o más osciladores que interactúan ajustan sus ritmos hasta moverse de manera coordinada.

> **Imagínalo así.** Cuando un público aplaude al final de un concierto, a los pocos segundos las palmadas se alinean en un compás común, sin director y aunque cada persona aplauda a su propio ritmo (se midió en teatros: Néda y colaboradores, 2000). Nadie manda: cada uno corrige un poco su ritmo al oír a los demás. Eso es lo que hacen las ecuaciones de este capítulo.

Para entenderlo hay que decir qué es un oscilador. En los [caps. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html) y [7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) aparecieron los **ciclos límite** (*limit cycles*): órbitas cerradas que atraen a sus vecinas. Un oscilador con ciclo límite estable tiene una propiedad muy cómoda: cualquier perturbación pequeña se amortigua en la dirección transversal al ciclo (el radio vuelve a su valor), y solo queda libre la posición a lo largo del ciclo. Esa posición es la **fase** (*phase*) $\theta\in\mathbb R/2\pi\mathbb Z$, un ángulo que sin perturbación avanza a ritmo constante, $\theta'=\omega$, con $\omega$ la **frecuencia natural** (*natural frequency*).

**Observación 13.1** (La galería). **Hopf y van der Pol** (la forma normal, *normal form*, entró en el [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) y van der Pol en el [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html); vuelven aquí como osciladores): para $\mu>0$, la Hopf supercrítica (*supercritical Hopf*) $z'=(\mu+i\omega)z-\lvert z\rvert^2z$, con $z=\rho e^{i\theta}$, tiene el ciclo de radio $\sqrt\mu$ y fase $\theta'=\omega$. El oscilador de van der Pol, con su parámetro chico, es casi uno de Hopf: un ciclo casi circular con fase casi uniforme, así que lo que sigue vale también para él.

Cuando dos osciladores interactúan, la fase de cada uno recibe un empujón que depende de la fase del otro. Para el caso más simple, esa dependencia sale exacta de la forma normal.

**Proposición 13.2** (dos osciladores de Hopf acoplados). Sean $z_1,z_2\in\mathbb C$ con $z_j'=(\mu+i\omega_j)z_j-\lvert z_j\rvert^2z_j+k\,(z_{3-j}-z_j)$, $\mu>0$ y $k>0$ (acoplamiento difusivo, *diffusive coupling*). Con $z_j=\rho_je^{i\theta_j}$ y $\varphi=\theta_1-\theta_2$: (a) el conjunto $\rho_1=\rho_2$ es invariante y en él

$$
\begin{aligned}
\theta_1'&=\omega_1+k\operatorname{sen}(\theta_2-\theta_1),\\
\theta_2'&=\omega_2+k\operatorname{sen}(\theta_1-\theta_2),
\end{aligned}\tag{13.1}
$$

y el radio común cumple $\rho^2=\mu-k(1-\cos\varphi)$ en un anclaje; (b) en un anclaje, ese conjunto es localmente estable si $k<\mu$.

**Demostración · [Proposición 13.2](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-reduccion).** Dividiendo la ecuación de $z_1$ por $e^{i\theta_1}$ queda $\rho_1'+i\rho_1\theta_1'=(\mu+i\omega_1)\rho_1-\rho_1^3+k(\rho_2e^{i(\theta_2-\theta_1)}-\rho_1)$. La parte imaginaria da $\theta_1'=\omega_1+k\,(\rho_2/\rho_1)\operatorname{sen}(\theta_2-\theta_1)$, y la real, $\rho_1'=\rho_1(\mu-\rho_1^2)+k(\rho_2\cos(\theta_2-\theta_1)-\rho_1)$; lo mismo con $1\leftrightarrow2$. (a) Si $\rho_1=\rho_2=\rho$, las dos ecuaciones radiales son idénticas, así que $\rho_1-\rho_2$ sigue siendo cero, y el cociente $\rho_2/\rho_1$ vale $1$: queda [(13.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-dos). En un anclaje $\rho'=0$ da $\mu-\rho^2-k(1-\cos\varphi)=0$. (b) Para $d=\rho_1-\rho_2$ pequeño, restando las ecuaciones radiales, $d'=\big(\mu-\rho_1^2-\rho_1\rho_2-\rho_2^2-k(1+\cos\varphi)\big)d$. En el anclaje, $\rho_1=\rho_2=\rho$ con $\rho^2=\mu-k(1-\cos\varphi^*)$, y el factor vale $\mu-3\rho^2-k(1+\cos\varphi^*)=-2\big(\mu-k+2k\cos\varphi^*\big)$, negativo si $k<\mu$ porque $\cos\varphi^*\ge0$ en el anclaje estable. Es estabilidad local en el anclaje. $\blacksquare$

∎

Esto no es un caso especial: la **reducción de fase** (*phase reduction*, de Winfree en 1967 y Kuramoto en los años setenta) muestra que cualquier par de osciladores de ciclo límite, con acoplamiento débil, se comporta como [(13.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-dos) con otra función periódica en lugar del seno (se enuncia con referencia). Y ahí entra la pieza de la galería.

**Observación 13.3** (La galería). **Dos osciladores** (entra aquí): $\theta_1'=\omega_1+K\operatorname{sen}(\theta_2-\theta_1)$, $\theta_2'=\omega_2+K\operatorname{sen}(\theta_1-\theta_2)$; con $\varphi=\theta_1-\theta_2$ y $\Delta\omega=\omega_1-\omega_2$, $\varphi'=\Delta\omega-2K\operatorname{sen}\varphi$. Aquí el acoplamiento **no** se divide entre nada; en el modelo de Kuramoto de abajo sí.

*Diagrama: **Los relojes de Huygens.** Dos péndulos cuelgan de una viga ligera que se mueve un poco; la diferencia de fases $\varphi=\theta_1-\theta_2$ crece desde un valor pequeño hasta $\pi$ (oposición de fase) cuando el acoplamiento empuja hacia ella ($K<0$ en esta convención).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-1))

Con la viga, el acoplamiento tiende a la **oposición de fase** (*anti-phase*), $\varphi=\pi$, y eso es lo que vio Huygens; Bennett, Schatz, Rockwood y Wiesenfeld lo reprodujeron y modelaron en 2002, y según el montaje también puede salir en fase. El mismo fenómeno vive en una pasarela: el puente del Milenio de Londres abrió el 10 de junio de 2000 y se cerró a los dos días porque oscilaba de lado a lado cuando lo cruzaba mucha gente. Strogatz y otros (*Nature* 438, 43–44, 2005) lo explicaron como una retroalimentación entre el balanceo del puente y el paso de los peatones, que tienden a caminar al compás; aún hay debate sobre cuánto de ese efecto es sincronización de pasos y cuánto es la respuesta individual de cada peatón. El puente reabrió en febrero de 2002 con amortiguadores. (El puente de Tacoma Narrows, que suele ponerse de ejemplo, fue otra cosa: un aleteo aeroelástico, sin sincronización ni resonancia simple.)

## Flujos en el círculo y el oscilador no uniforme

La fase vive en un **círculo** (*circle*) $S^1=\mathbb R/2\pi\mathbb Z$: $\theta$ y $\theta+2\pi$ son el mismo punto. Un flujo en el círculo es una ecuación $\theta'=f(\theta)$ con $f$ periódica. Como en la recta del [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), la solución es monótona mientras no pase por un cero de $f$; la novedad es que, sin ceros, la solución **da vueltas** y hay un período. El ejemplo que importa es el **oscilador no uniforme** (*non-uniform oscillator*), que gira más rápido en unas zonas que en otras:

$$
\theta'=\omega-a\operatorname{sen}\theta,\qquad a>0 .\tag{13.2}
$$

Con $a=1$ es el péndulo sobreamortiguado con un empujón constante $\omega$ (el péndulo de la galería con rozamiento enorme) y la **unión de Josephson** (*Josephson junction*), un dispositivo superconductor.

**Teorema 13.4** (el flujo en el círculo). Sea $\omega\ge0$. (a) Si $\omega<a$ hay dos puntos fijos, $\theta^*=\operatorname{arcsen}(\omega/a)$ estable y $\pi-\theta^*$ inestable, y toda órbita, salvo el inestable, converge a $\theta^*$. (b) Si $\omega=a$ hay uno solo, $\pi/2$, semiestable. (c) Si $\omega>a$ no hay puntos fijos, todas las órbitas son periódicas y dan una vuelta en el tiempo

$$
T=\frac{2\pi}{\sqrt{\omega^2-a^2}} .\tag{13.3}
$$

**Demostración · [Teorema 13.4](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-circulo).** (a) Los ceros de $f(\theta)=\omega-a\operatorname{sen}\theta$ son $\theta^*$ y $\pi-\theta^*$, simples, con $f'(\theta^*)=-a\cos\theta^*=-\sqrt{a^2-\omega^2}<0$ (estable) y $f'(\pi-\theta^*)=+\sqrt{a^2-\omega^2}$ (inestable). Quitados esos dos puntos queda el círculo en dos arcos, y en cada uno $f$ no cambia de signo: en $(\theta^*,\pi-\theta^*)$, $f<0$ y la solución baja hacia $\theta^*$; en el otro arco, $f>0$ y sube hasta $\theta^*+2\pi\equiv\theta^*$. (b) Con $\omega=a$, $f=a(1-\operatorname{sen}\theta)\ge0$ solo se anula en $\pi/2$: las órbitas suben hasta $\pi/2+2\pi$, y es semiestable. (c) Con $\omega>a$, $f>0$ en todo el círculo, así que $\theta$ crece sin parar y el tiempo de una vuelta es $T=\int_0^{2\pi}d\theta/(\omega-a\operatorname{sen}\theta)$. Esa integral es la del [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) (con $u=\tan(\theta/2)$) y vale $2\pi/\sqrt{\omega^2-a^2}$. $\blacksquare$

∎

El tercer caso es el del [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) con otro nombre: en $\omega=a$ nace la rotación por una **silla-nodo sobre el círculo** (*saddle-node on a circle*), la de la [recta](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html) pegada en anillo. Con $a=1$ y $\omega=1+\varepsilon$, $T\approx\pi\sqrt2/\sqrt\varepsilon$: cien veces más cerca del valor crítico, diez veces más lento. Casi todo el tiempo se gasta en el **cuello** (*bottleneck*), el pasillo estrecho donde estaba el punto fijo que acaba de desaparecer.

*Diagrama: **Tres retratos en el círculo.** Con $\omega=0{,}5$ hay un punto fijo estable (lleno) y uno inestable (hueco); en $\omega=1$ chocan en uno semiestable; con $\omega=1{,}5$ la fase gira siempre, más despacio arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-2))

> **Laboratorio interactivo: Flujo en el círculo: mueve el parámetro y mira la silla-nodo que detiene la rotación**
>
> Mueve $\omega$ a ambos lados de $1$. A la izquierda, el círculo con tres puntos; a la derecha, la velocidad $\theta'$ contra $\theta$, cuyos ceros son los puntos fijos. La lectura da el período y cuánto tiempo pasa la órbita en el cuarto lento. Usa los botones $\omega=1+10^{-k}$ para acercarte al cuello.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-lab-1

*Diagrama: **El cuello.** Izquierda: con $\omega=1{,}05$, $\theta$ sube a escalones y se demora cerca de $\pi/2$ (módulo $2\pi$). Derecha: el período contra $\omega$ crece sin límite al acercarse a $1$; la rotación uniforme, $2\pi/\omega$, casi no cambia.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-3))

Un hecho general: en el círculo **no hay** movimientos más complicados. Como $\theta'=f(\theta)$ es una ecuación de primer orden, toda órbita es un punto fijo, una rotación periódica o tiende a un punto fijo. La riqueza llega al pasar a dos fases.

## Dos osciladores acoplados: el toro y el anclaje de fases

El estado de dos osciladores son dos fases, $(\theta_1,\theta_2)$, y el espacio de fases es el **toro** (*torus*) $\mathbb T^2=S^1\times S^1$, que se dibuja como un cuadrado de lado $2\pi$ con los lados opuestos pegados. Sin acoplamiento, $\theta_j'=\omega_j$ y la órbita es una recta de pendiente $\omega_2/\omega_1$ en el cuadrado.

**Proposición 13.5** (rectas en el toro). Sean $\omega_1,\omega_2>0$ sin acoplamiento. (a) Si $\omega_2/\omega_1=p/q$ con $p,q$ enteros primos entre sí, toda órbita es periódica, con período $2\pi q/\omega_1$. (b) Si $\omega_2/\omega_1$ es irracional, ninguna órbita se cierra y todas son **densas** (*dense*) en el toro (Kronecker, 1884): se acercan tanto como se quiera a cualquier punto.

**Demostración · [Proposición 13.5](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-toro).** (a) En $t=2\pi q/\omega_1$, $\theta_1$ avanzó $2\pi q$ y $\theta_2$, $2\pi q\,\omega_2/\omega_1=2\pi p$: los dos vuelven al punto de partida. (b) Se mira el estado cada vez que $\theta_1$ completa una vuelta: $\theta_2$ cambia por la **rotación** $R(x)=x+\alpha$ (módulo $2\pi$) con $\alpha=2\pi\omega_2/\omega_1$, y $\alpha/2\pi$ irracional. Los puntos $R^n(0)=n\alpha$ son distintos entre sí (si $n\alpha-m\alpha\in2\pi\mathbb Z$ con $n\ne m$, el cociente sería racional), así que no hay ciclo. Dado $\varepsilon>0$, entre los primeros $N>2\pi/\varepsilon$ puntos, dos están a menos de $\varepsilon$ (principio del palomar, *pigeonhole principle*): $R^k$ con $k\ne0$ es una rotación por un ángulo $\delta$ con $0<\lvert\delta\rvert<\varepsilon$. Sus múltiplos $j\delta$ avanzan en pasos menores que $\varepsilon$ y recorren el círculo: el conjunto $\{n\alpha\}$ es $\varepsilon$-denso. Como $\varepsilon$ es cualquiera, es denso en el círculo. Falta pasar de la sección al toro: entre dos pasadas por $\theta_1=0$ el flujo recorre un arco acotado (tiempo $2\pi/\omega_1$). Dado un punto $(a,b)$ del toro con $a\in(0,2\pi]$, correr el flujo hacia atrás el tiempo $a/\omega_1$ lo lleva a un punto $q$ de la sección; la órbita pasa por la sección a menos de $\varepsilon$ de $q$, y correrla hacia adelante el mismo tiempo (el flujo es una traslación, que conserva las distancias) la deja a menos de $\varepsilon$ de $(a,b)$. Así, densidad en la sección implica densidad en el toro. $\blacksquare$

∎

*Diagrama: **Dos tipos de recta.** Razón $2/3$: la órbita se cierra tras tres vueltas de $\theta_1$ y dos de $\theta_2$. Razón irracional ($0{,}618\ldots$): la recta no se cierra nunca y llena el toro. Es el movimiento **cuasiperiódico** (*quasi-periodic*), con dos frecuencias inconmensurables.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-4))

Si cada oscilador tiene un ciclo límite estable, el producto de los dos ciclos es un **toro atractor** (*attracting torus*): las órbitas cercanas se acercan a él, y sobre él el movimiento es el de esta sección.

Ahora se acoplan. Con la pieza de la galería, la diferencia $\varphi=\theta_1-\theta_2$ obedece

$$
\varphi'=\Delta\omega-2K\operatorname{sen}\varphi ,\tag{13.4}
$$

porque $\varphi'=\omega_1-\omega_2+K\operatorname{sen}(\theta_2-\theta_1)-K\operatorname{sen}(\theta_1-\theta_2)$. Es **exactamente** [(13.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-circulo) con $\omega\to\Delta\omega$ y $a\to2K$: toda la sección anterior se aplica.

**Teorema 13.6** (anclaje y batido). Sea $\Delta\omega\ge0$ y $K>0$. (a) Si $\Delta\omega<2K$ hay **anclaje de fases** (*phase locking*): $\varphi\to\varphi^*=\operatorname{arcsen}\big(\Delta\omega/2K\big)$ y los dos osciladores giran con la misma frecuencia, $(\omega_1+\omega_2)/2$. (b) Si $\Delta\omega=2K$ está el borde, $\varphi^*=\pi/2$. (c) Si $\Delta\omega>2K$ no hay anclaje: $\varphi$ da una vuelta en el **período de batido** (*beat period*)

$$
T=\frac{2\pi}{\sqrt{\Delta\omega^2-4K^2}},\tag{13.5}
$$

y las frecuencias medias de los osciladores son $\nu_{1,2}=\tfrac12(\omega_1+\omega_2)\pm\tfrac12\sqrt{\Delta\omega^2-4K^2}$.

**Demostración · [Teorema 13.6](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-anclaje).** Las partes (a) a (c) sobre $\varphi$ son el [Teorema 13.4](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-circulo) con $a=2K$ (la estabilidad pide $\cos\varphi^*>0$, que es la rama $\operatorname{arcsen}$). Como $\theta_1'+\theta_2'=\omega_1+\omega_2$ exactamente (los senos se cancelan), $\theta_1+\theta_2=(\omega_1+\omega_2)t+c$. En (a), $\varphi\to\varphi^*$ constante y cada $\theta_j$ crece como $\tfrac12(\omega_1+\omega_2)t$. En (c), $\varphi(t+T)=\varphi(t)+2\pi$ y $\varphi(t)/t\to2\pi/T=\sqrt{\Delta\omega^2-4K^2}$; con $\theta_{1,2}=\tfrac12\big[(\theta_1+\theta_2)\pm\varphi\big]$ se obtienen las frecuencias de la tesis. $\blacksquare$

∎

Con $\Delta\omega=1$: si $K=0{,}4$ hay deriva y el batido dura $2\pi/\sqrt{1-0{,}64}=10{,}471976$; con $K=0{,}5$ está el borde ($\varphi^*=\pi/2$); con $K=0{,}6$, $\varphi^*=0{,}985111$ (y el punto inestable en $2{,}156482$); con $K=1$, $\varphi^*=0{,}523599$. Hay algo más fino en (c): $\nu_1<\omega_1$ y $\nu_2>\omega_2$. Con $\omega_1=1{,}5$, $\omega_2=0{,}5$ y $K=0{,}4$ las frecuencias medias son $1{,}3$ y $0{,}7$: los osciladores **se atraen antes de anclarse**, y en $2K=\Delta\omega$ las dos frecuencias se funden en una. Con $K<0$ el signo del seno cambia y el estable pasa a la rama de $\pi$: oposición de fase, como los relojes de Huygens.

*Diagrama: **La ecuación de $\varphi$ en tres casos** ($\Delta\omega=1$). $K=0{,}4$: la curva no toca el eje, hay deriva. $K=0{,}5$: tangente, borde. $K=0{,}6$: dos ceros, $\varphi^*$ estable (lleno) y $\pi-\varphi^*$ inestable (hueco).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-5))

> **Laboratorio interactivo: Dos osciladores: cambia el acoplamiento y la diferencia de frecuencias y mira cuándo se anclan**
>
> Mueve $K$ y $\Delta\omega$. A la izquierda, la órbita en el toro desplegado (un punto la recorre); a la derecha, $\varphi'$ contra $\varphi$. Si hay anclaje, la órbita se vuelve una recta de pendiente $1$; si no, se tuerce y llena el cuadrado. La lectura da el batido o el $\varphi^*$ y las frecuencias medias. Prueba $K$ negativo: es el caso de Huygens.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-lab-2

*Diagrama: **Decidir si dos osciladores se anclan.** Se escribe la ecuación de $\varphi$ y se compara $\lvert\Delta\omega\rvert$ con $2\lvert K\rvert$: si es menor o igual, hay anclaje con frecuencia común; si es mayor, batido y frecuencias que se acercan.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-6))

## Las lenguas de Arnold

Si en lugar de otro oscilador, un oscilador recibe un empujón periódico (un marcapasos que estimula un corazón, una luz que parpadea sobre una célula), conviene mirar su fase solo una vez por período del empuje. La fase se normaliza a un círculo de longitud $1$ ($\theta\in\mathbb R/\mathbb Z$), y la receta más simple es el **mapa del círculo** (*circle map*).

**Observación 13.7** (La galería). **El mapa del círculo** (entra aquí): $\theta_{n+1}=\theta_n+\Omega-\dfrac K{2\pi}\operatorname{sen}(2\pi\theta_n)$ (módulo $1$). $\Omega$ es cuánto avanza la fase por período si $K=0$ y $K$ mide la intensidad del empujón.

Su **levantamiento** (*lift*) a la recta es $F(x)=x+\Omega-\frac K{2\pi}\operatorname{sen}(2\pi x)$, con $F(x+1)=F(x)+1$. Si $K<1$, $F'(x)=1-K\cos2\pi x>0$: $F$ es creciente y el mapa es un difeomorfismo (*diffeomorphism*) del círculo (con $K>1$ deja de ser inyectivo, y aparece el caos de los [caps. 9 y 10](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html)). El **número de rotación** (*rotation number*) es el avance medio por paso,

$$
\nu(\Omega,K)=\lim_{n\to\infty}\frac{F^n(x)-x}{n}.\tag{13.6}
$$

Poincaré mostró que, para $K<1$, el límite existe, no depende de $x$, y **es racional si y solo si hay una órbita periódica** (se enuncia con referencia). Si $\nu=p/q$, la órbita se cierra tras $q$ pasos dando $p$ vueltas: es un **anclaje** $p{:}q$. El conjunto de $(\Omega,K)$ con $\nu=p/q$ es la **lengua de Arnold** (*Arnold tongue*) $p/q$ (por Vladimir Arnold, años sesenta).

**Proposición 13.8** (la lengua 0/1). Para $0<K<1$ y $\Omega\in[-\tfrac12,\tfrac12]$, $\nu=0$ si y solo si $\lvert\Omega\rvert\le K/2\pi$.

**Demostración · [Proposición 13.8](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-lengua01).** Por el teorema de Poincaré, $\nu=0$ equivale a una órbita periódica sin vueltas; como $F$ es creciente, un punto periódico sin vueltas es fijo (si $F(x)>x$, la órbita sube sin volver). Entonces hay que resolver $F(x)\equiv x$ módulo $1$: $\Omega=\frac K{2\pi}\operatorname{sen}2\pi x+m$ con $m$ entero. Como $\lvert\frac K{2\pi}\operatorname{sen}\cdot\rvert\le K/2\pi<\tfrac12$, solo sirve $m=0$, y la ecuación $\operatorname{sen}2\pi x=2\pi\Omega/K$ tiene solución si y solo si $\lvert2\pi\Omega/K\rvert\le1$. $\blacksquare$

∎

La lengua $0/1$ tiene ancho $K/\pi$: con $K=1$ ocupa el $31{,}8\,\%$ de los valores de $\Omega$. Las demás hay que calcularlas: el borde de la lengua $p/q$ es donde el máximo o el mínimo de $F^q(x)-x-p$ pasa por cero, y se halla por bisección. Con $K=0{,}5$ la lengua $1/2$ es $\Omega\in[0{,}4903;\,0{,}5097]$ y con $K=1$ es $[0{,}4630;\,0{,}5370]$; las lenguas $1/3$ y $2/3$ miden $0{,}0042$ de ancho con $K=0{,}5$ y $0{,}0306$ con $K=1$. Para $K$ chico, el ancho de la lengua $p/q$ es del orden de $K^q$: la $1/2$ mide casi $K^2/4\pi$ y la $1/3$, mucho menos. Por eso en la figura de abajo solo se ven bien las de denominador pequeño.

*Diagrama: **Las lenguas de Arnold.** Plano $(\Omega,K)$. Cada cuña parte de una fracción $p/q$ del eje $K=0$ y se ensancha al subir $K$; las de denominador chico son más anchas. En $K=1$ casi no queda espacio entre ellas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-7))

> **Laboratorio interactivo: Lenguas de Arnold: barre frecuencia y acoplamiento y mira las regiones de anclaje**
>
> Arrastra la cruz sobre el plano o usa los dos deslizadores. A la derecha, el mapa $\theta_{n+1}$ contra $\theta_n$ con la telaraña de una órbita: dentro de una lengua se cierra en un ciclo de $q$ pasos. La lectura da $\nu$ y, si hay anclaje, los bordes de la lengua con ese $K$. Parte de $K=0{,}5$, $\Omega=0{,}5$ y compara con la lengua $1/3$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-lab-3

Si se fija $K$ y se mueve $\Omega$, $\nu(\Omega)$ es una función creciente, continua, de $0$ a $1$, constante en cada lengua: una escalera. Para $K<1$ queda un resto de valores de $\Omega$ con $\nu$ irracional, y la escalera tiene pendiente entre los escalones. Cuanto más sube $K$, más se ensanchan los escalones. Calculando con peldaños de denominador hasta $12$, las mesetas cubren $\approx8{,}5\,\%$ del eje con $K=0{,}25$, $\approx19\,\%$ con $K=0{,}5$, $\approx34\,\%$ con $K=0{,}75$ y $\approx62\,\%$ con $K=1$. En $K=1$, el valor crítico, la escalera es **completa**, la **escalera del diablo** (*devil's staircase*): la unión de las lenguas tiene medida total y los $\Omega$ con $\nu$ irracional forman un conjunto de medida cero, pero no vacío, de dimensión cercana a $0{,}87$ (Jensen, Bak y Bohr, 1983, con cálculos numéricos; la medida cero está demostrada).

*Diagrama: **La escalera del diablo.** Número de rotación contra $\Omega$ para $K=0{,}5$ y $K=1$. En verde, las mesetas $p/q$; con $K=1$ llenan casi todo el eje, y entre ellas la curva es una escalera de escalones de todos los tamaños.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-8))

> **Laboratorio interactivo: La escalera del diablo: número de rotación contra $\Omega$ y sus escalones**
>
> Mueve $K$ de $0$ a $1$ y mira ensancharse las mesetas. Después acerca la ventana con el deslizador $e$ (el ancho de la ventana es $10^{-e}$) o con los botones, a la lengua $1/2$ y a la $1/3$: dentro de los tramos inclinados aparecen escalones más chicos. La lectura da el porcentaje de la ventana cubierto por mesetas con $q\le12$. El cálculo se hace por tramos: el porcentaje se afina mientras se completa la gráfica.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-lab-4

Las lenguas explican por qué a un oscilador se le puede **enganchar** (*entrain*) con una señal periódica de frecuencia parecida, o con múltiplos y submúltiplos de ella: un marcapasos que estimula al doble de la frecuencia cardiaca produce un anclaje $1{:}2$.

## El modelo de Kuramoto y la transición a la sincronía

¿Qué pasa con muchos osciladores? En 1975 Yoshiki Kuramoto propuso el modelo más simple en el que todos se acoplan con todos, y lo dejó resuelto en lo esencial.

**Observación 13.9** (La galería). **Kuramoto** (entra aquí): $\theta_i'=\omega_i+\dfrac KN\displaystyle\sum_{j=1}^N\operatorname{sen}(\theta_j-\theta_i)$, con frecuencias de Lorentz de ancho $\gamma=0{,}5$ y $N=100$. **Ojo con la normalización:** aquí el acoplamiento se divide entre $N$. Con $N=2$ queda $\varphi'=\Delta\omega-K\operatorname{sen}\varphi$, que es la pieza «Dos osciladores» con $K_{\text{dos}}=K_{\text{Kuramoto}}/2$.

Las frecuencias $\omega_i$ salen de una **distribución de Lorentz** (*Lorentzian*, o de Cauchy), de densidad $g(\omega)=\dfrac{\gamma/\pi}{\omega^2+\gamma^2}$, centrada en $0$ (el centro se quita pasando a un sistema que gira). Para tenerlas deterministas, se usan los **cuantiles** (*quantiles*): $\omega_i=\gamma\tan\!\big(\pi(\tfrac{i-1/2}N-\tfrac12)\big)$. La clave del modelo es un único número que resume a todos, el **parámetro de orden** (*order parameter*):

$$
r\,e^{i\psi}=\frac1N\sum_{j=1}^Ne^{i\theta_j},\qquad 0\le r\le1 .\tag{13.7}
$$

Es el centro de masa de los puntos sobre el círculo unidad. Con las fases repartidas parejo, $r\approx0$ (**incoherencia**); con todas juntas, $r=1$ (**sincronía total**). Aquí $r$ es el orden, no el radio polar de los [caps. 4 y 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html) ni el $\rho$ de Lorenz.

Multiplicando [(13.7)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-orden) por $e^{-i\theta_i}$ y tomando la parte imaginaria, $\frac1N\sum_j\operatorname{sen}(\theta_j-\theta_i)=r\operatorname{sen}(\psi-\theta_i)$: cada oscilador **solo siente la media**,

$$
\theta_i'=\omega_i+Kr\operatorname{sen}(\psi-\theta_i).\tag{13.8}
$$

Es el oscilador no uniforme de [(13.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-circulo) con $a=Kr$ y empujón $\omega_i$ (en el sistema que gira con $\psi$). Por el [Teorema 13.4](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-circulo), el oscilador **se ancla** a la media si $\lvert\omega_i\rvert\le Kr$ y **deriva** si no. Si en el estado estacionario $r$ es constante, $r$ mismo lo producen los anclados, porque los que derivan se compensan: $\langle\cos\theta\rangle=0$ para cada uno por la simetría $\theta\mapsto\pi-\theta$ de su densidad $\propto1/\lvert\omega-Kr\operatorname{sen}\theta\rvert$, y $\langle\operatorname{sen}\theta\rangle$ cancela entre $\omega$ y $-\omega$ porque $g$ es par. Para los anclados, $\operatorname{sen}\theta=\omega/Kr$ y $\cos\theta>0$.

**Teorema 13.10** (el acoplamiento crítico y $r(K)$). Bajo la hipótesis de **autoconsistencia** (*self-consistency*: $N\to\infty$, estado estacionario con $r$ constante, $g$ par y los anclados en el punto estable, $\cos\theta>0$): $r$ resuelve

$$
r=Kr\int_{-\pi/2}^{\pi/2}\cos^2\theta\;g(Kr\operatorname{sen}\theta)\,d\theta .\tag{13.9}
$$

Por tanto solo puede nacer una rama $r>0$ en $K_c=\dfrac{2}{\pi g(0)}$. Para la distribución de Lorentz de ancho $\gamma$: $K_c=2\gamma$ y, para $K>K_c$,

$$
r=\sqrt{1-\frac{K_c}K}.\tag{13.10}
$$

**Demostración · [Teorema 13.10](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-kuramoto).** Como $r=\operatorname{Re}\langle e^{i\theta}\rangle$ y solo cuentan los anclados, $r=\int_{\lvert\omega\rvert\le Kr}\cos\theta(\omega)\,g(\omega)\,d\omega$. Con $\omega=Kr\operatorname{sen}\theta$, $d\omega=Kr\cos\theta\,d\theta$ y sale [(13.9)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-auto). Si $r>0$ se simplifica un $r$: $1=K\int\cos^2\theta\,g(Kr\operatorname{sen}\theta)\,d\theta$. Cuando $r\to0^+$ el integrando tiende a $g(0)\cos^2\theta$, cuya integral es $g(0)\pi/2$, así que $1=K_cg(0)\pi/2$. Para Lorentz, $g(0)=1/\pi\gamma$ y $K_c=2\gamma$. Para calcular $r$, con $s=Kr$ y la sustitución $u=\tan\theta$,

$$
\int_{-\pi/2}^{\pi/2}\frac{d\theta}{\gamma^2+s^2\operatorname{sen}^2\theta}=\int_{-\infty}^{\infty}\frac{du}{\gamma^2+(\gamma^2+s^2)u^2}=\frac{\pi}{\gamma\sqrt{\gamma^2+s^2}} .
$$

Con $D=\gamma^2+s^2\operatorname{sen}^2\theta$ se tiene $\cos^2\theta=1-\operatorname{sen}^2\theta=(s^2+\gamma^2-D)/s^2$, o sea $\cos^2\theta/D=\frac{s^2+\gamma^2}{s^2D}-\frac1{s^2}$, y la integral vale $\frac\pi{s^2}\big(\frac{\sqrt{\gamma^2+s^2}}{\gamma}-1\big)$. Como $g(s\operatorname{sen}\theta)=\frac\gamma\pi\frac1D$, [(13.9)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-auto) pasa a $r=\dfrac{\sqrt{\gamma^2+s^2}-\gamma}{s}$ con $s=Kr$, es decir $Kr^2+\gamma=\sqrt{\gamma^2+K^2r^2}$. Al elevar al cuadrado: $K^2r^4+2\gamma Kr^2=K^2r^2$, y como $r\ne0$, $r^2=1-2\gamma/K$. $\blacksquare$

∎

La demostración no prueba que el estado coherente se alcance; para el modelo de Lorentz, Ott y Antonsen (2008) lo reducen a una sola ecuación, $r'=\big(\tfrac K2-\gamma\big)r-\tfrac K2r^3$, que es la **horquilla supercrítica** (*supercritical pitchfork*) del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html): $r=0$ pierde la estabilidad en $K_c$ y nace $r\approx\sqrt{K-K_c}$ (se enuncia con referencia). Con $\gamma=0{,}5$, $K_c=1$ y [(13.10)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-r) da $0{,}447214$ ($K=1{,}25$), $0{,}577350$ ($1{,}5$), $0{,}707107$ ($2$), $0{,}816497$ ($3$) y $0{,}866025$ ($4$). Es una **transición de fase** (*phase transition*) sin que nadie dirija nada: la coherencia aparece sola y los anclados se unen cada vez más a la media, que a su vez los atrae.

*Diagrama: **Tres fotos de cien osciladores ($r$ instantáneo).** Con $K=0{,}5$ los puntos se reparten por todo el círculo y la flecha $r$ es corta; con $K=1{,}5$ ya se junta un racimo; con $K=4$ casi todos están anclados.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-9))

> **Laboratorio interactivo: Kuramoto: sube el acoplamiento de cien osciladores y mira aparecer la sincronía**
>
> Mueve $K$ de $0$ a $4$. A la izquierda, los cien osciladores sobre el círculo (llenos: anclados; anillos: derivan) y la flecha del promedio; a la derecha, $r$ medido contra $K$ y la curva teórica. «Medir r para K de 0 a 4» barre $K$ y deja puntos. Al cargar la página, con la semilla (*seed*) $2026$ y $N=100$, $K=2$ da $0{,}7084$, cerca de la teoría $0{,}7071$. Bajo $K_c$, $r$ no es cero: prueba «Otra semilla».
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-lab-5

Con cien osciladores, $r$ medido en la simulación (cuantiles de Lorentz, fases iniciales al azar con semilla $2026$) vale $0{,}0846$; $0{,}1305$; $0{,}5800$; $0{,}7084$; $0{,}8176$ y $0{,}8644$ para $K=0{,}5$; $1$; $1{,}5$; $2$; $3$ y $4$. Sobre $K_c$ siguen la teoría. Bajo $K_c$ el modelo finito da un resto que desaparece al crecer $N$: de orden $1/\sqrt N$ lejos de $K_c$ ($0{,}1$ para $N=100$, que se compara con la fila $K=0{,}5$) y, en $K=K_c$, más lento, $\approx N^{-1/4}$ (con $N=500$, $r=0{,}0881$ en $K=1$, casi el doble de $1/\sqrt{500}$). La tabla es la de la práctica; el laboratorio promedia $20$ unidades de tiempo y sigue el estado anterior, así que bajo $K_c$ da otro resto ($\approx0{,}05$ en $K=0{,}5$), y $0{,}7084$ solo en la carga.

*Diagrama: **$r$ contra $K$.** La curva teórica (verde) es $0$ hasta $K_c=1$ y después sube como $\sqrt{1-1/K}$; la rama $r=0$ pasa a ser inestable (guiones naranja). Los puntos son simulaciones con $N=100$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#13-diagrama-10))

### Práctica (en la terminal): Kuramoto: el parámetro de orden en función del acoplamiento

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a anclar dos osciladores y medir $r$ en cien. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `kuramoto.py` junto a `dinamica.py` y ejecútalo con `python kuramoto.py`. Tarda menos de un minuto.

```
"""Kuramoto: dos osciladores que se anclan y cien que se ponen de acuerdo, con el parámetro de orden r contra K.

Uso: python kuramoto.py   (necesita dinamica.py en la misma carpeta; tarda menos de un minuto)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt

from dinamica import integrar

sys.stdout.reconfigure(encoding="utf-8")

# 1. Dos osciladores con Δω = 1: la teoría dice que se anclan si K ≥ 0,5
print("Dos osciladores (ω₁ = 1,5; ω₂ = 0,5)")
for K in (0.4, 0.6):
    par = lambda x, K=K: [1.5 + K * np.sin(x[1] - x[0]), 0.5 + K * np.sin(x[0] - x[1])]
    t, x = integrar(par, [0, 0], 200, n=4001)
    fi = x[0] - x[1]
    if K < 0.5:
        print(f"  K = {K}: deriva; diferencia de frecuencias medida {(fi[-1] - fi[0]) / 200:.4f}; teoría {np.sqrt(1 - 4 * K * K):.4f}")
    else:
        print(f"  K = {K}: anclados; φ final {fi[-1]:.4f}; teoría {np.arcsin(1 / (2 * K)):.4f}")

# 2. Kuramoto con frecuencias de Lorentz (γ = 0,5, K_c = 1), cuantiles deterministas
def kuramoto(Ks, n, dt=0.02, T=200.0, semilla=2026, g=0.5):
    """RK4 sobre todos los K a la vez. Devuelve el r promedio de la segunda mitad y r(t)."""
    Ks = np.asarray(Ks, float)
    w = g * np.tan(np.pi * ((np.arange(1, n + 1) - 0.5) / n - 0.5))
    th = np.random.default_rng(semilla).uniform(0, 2 * np.pi, (len(Ks), n))

    def campo(t):
        e = np.exp(1j * t)
        return w + Ks[:, None] * (np.conj(e) * e.mean(1)[:, None]).imag

    pasos = int(T / dt)
    r = np.empty((pasos, len(Ks)))
    for i in range(pasos):
        k1 = campo(th)
        k2 = campo(th + dt / 2 * k1)
        k3 = campo(th + dt / 2 * k2)
        k4 = campo(th + dt * k3)
        th = th + dt / 6 * (k1 + 2 * k2 + 2 * k3 + k4)
        r[i] = np.abs(np.exp(1j * th).mean(1))
    return r[pasos // 2:].mean(0), r

Ks = np.array([0.5, 1, 1.5, 2, 3, 4])
teoria = lambda K: np.sqrt(np.maximum(1 - 1 / K, 0))
r100, serie = kuramoto(Ks, 100)
r500, serie500 = kuramoto(Ks[:3], 500, dt=0.01)
print("\n    K    r (N=100)   r (N=500)   teoría (N→∞)")
for i, K in enumerate(Ks):
    extra = f"{r500[i]:.4f}" if i < 3 else "   -  "
    print(f"{K:5.2f}    {r100[i]:.4f}     {extra}      {teoria(K):.4f}")
print("Bajo K_c el r medido no es cero: queda un resto. Lejos de K_c (K = 0,5) es de orden 1/√N,")
print(f"que aquí es {1 / np.sqrt(100):.2f} para N = 100 y {1 / np.sqrt(500):.3f} para N = 500; en K = K_c baja más despacio.")

fig, (izq, der) = plt.subplots(1, 2, figsize=(11, 4.2))
k = np.linspace(0.01, 4, 400)
izq.plot(k, teoria(k), "g-", label="teoría: √(1 − 1/K) para K > 1")
izq.plot(Ks, r100, "o", label="N = 100")
izq.plot(Ks[:3], r500, "s", mfc="none", label="N = 500")
izq.set_xlabel("K")
izq.set_ylabel("r")
izq.legend()
t = np.arange(serie.shape[0]) * 0.02
der.plot(t, serie[:, 3], label="K = 2, N = 100")
der.plot(t, serie[:, 0], label="K = 0,5, N = 100")
der.plot(np.arange(serie500.shape[0]) * 0.01, serie500[:, 0], label="K = 0,5, N = 500")
der.set_xlabel("t")
der.set_ylabel("r(t)")
der.legend()
fig.tight_layout()
plt.savefig("kuramoto.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
Dos osciladores (ω₁ = 1,5; ω₂ = 0,5)
  K = 0.4: deriva; diferencia de frecuencias medida 0.6005; teoría 0.6000
  K = 0.6: anclados; φ final 0.9851; teoría 0.9851

    K    r (N=100)   r (N=500)   teoría (N→∞)
 0.50    0.0846     0.0542      0.0000
 1.00    0.1305     0.0881      0.0000
 1.50    0.5800     0.5776      0.5774
 2.00    0.7084        -        0.7071
 3.00    0.8176        -        0.8165
 4.00    0.8644        -        0.8660
Bajo K_c el r medido no es cero: queda un resto. Lejos de K_c (K = 0,5) es de orden 1/√N,
que aquí es 0.10 para N = 100 y 0.045 para N = 500; en K = K_c baja más despacio.
```

**Qué observar:** con $K=0{,}4$ los dos osciladores derivan y la diferencia de frecuencias medida es la del batido, $\sqrt{1-4K^2}=0{,}6$; con $K=0{,}6$ se anclan en $\varphi^*=0{,}9851$. En la tabla, $r$ sigue la teoría por encima de $K_c=1$ y bajo $K_c$ no es cero, pero baja de $0{,}0846$ a $0{,}0542$ al pasar de $100$ a $500$ osciladores en $K=0{,}5$ (el orden $1/\sqrt N$ da $0{,}10$ y $0{,}045$). En $K=K_c$ baja más despacio: de $0{,}1305$ a $0{,}0881$, un cociente $\approx5^{1/4}$, es decir, $\approx N^{-1/4}$. El programa guarda `kuramoto.png`, con la curva $r(K)$ y las series $r(t)$ para $K=0{,}5$ con $N=100$ y $N=500$: la de $500$ fluctúa menos.

## Luciérnagas, neuronas, redes eléctricas y puentes

El mismo cuadro, fases que se atraen, aparece donde hay ritmos. Las luciérnagas de algunos bosques del sudeste de Asia (*Pteroptyx*) y de los Apalaches (*Photinus carolinus*) encienden sus luces al unísono. Las células del nodo sinoauricular (*sinoatrial node*), el marcapasos natural del corazón, laten juntas porque se acoplan eléctricamente; Peskin (1975) las modeló como osciladores que se empujan al disparar, y Mirollo y Strogatz (1990) demostraron que ese tipo de acoplamiento los sincroniza. Las neuronas sincronizadas en el cerebro dan los ritmos que se miden con el electroencefalograma (*electroencephalogram*, EEG), y el reloj del sueño y la vigilia vive en un grupo de neuronas que se ponen de acuerdo cada día.

> **En la práctica.** **Lazos de seguimiento de fase.** La ecuación [(13.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-phi) es, con otros nombres, la de un **lazo de seguimiento de fase** (*phase-locked loop*, PLL): un oscilador local (el de frecuencia $\omega_2$) se ajusta para seguir una señal externa de frecuencia $\omega_1$ y se «ancla» si la diferencia está dentro del rango de enganche, $\lvert\Delta\omega\rvert\le2K$. Los PLL están en radios, televisores, procesadores y en los equipos que dan la hora común a una red de telecomunicaciones. Un láser se puede enganchar a otro («inyección», *injection locking*) por el mismo mecanismo.
>
> **Redes eléctricas.** Los generadores de una red están acoplados por las líneas y tienen que girar a la misma frecuencia (50 o 60 Hz). Su ecuación de oscilación (*swing equation*) es de segundo orden, pero muy parecida a Kuramoto, y Filatrella, Nielsen y Pedersen (2008) y Dörfler, Chertkov y Bullo (2013) la estudian así: el anclaje corresponde a una red estable, y perder el anclaje, a una caída en cascada.
>
> **Estructuras y personas.** El puente del Milenio se arregló con amortiguadores, para que la oscilación lateral no se alimentara. En muchos otros dispositivos, desde conjuntos de uniones Josephson hasta metrónomos sobre una tabla móvil, la sincronización se estudia con este modelo.

El caso de redes que no son «todos con todos» abre otra pregunta: con topologías más reales, el acoplamiento crítico cambia. La [complejidad](https://aaramirez.github.io/teoria-de-sistemas/13-complejidad.html) y la emergencia (muchas piezas simples que producen un orden global) son el tema de otro curso. Una sorpresa de las redes de osciladores iguales es el **estado quimera** (*chimera state*): una parte sincroniza y otra no, aunque todos sean idénticos. Y la sincronización de sistemas caóticos, que el [cap. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) vio con Pecora y Carroll, es el mismo fenómeno con otro tipo de oscilador; el [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html) da la herramienta, la **sección de Poincaré** (*Poincaré section*), que convierte un flujo en el toro en un mapa del círculo.

## Ejercicios

**Ejercicio 13.1** ★☆☆. En $\theta'=\omega-\operatorname{sen}\theta$, ¿para qué $\omega>1$ el período es el doble del de una rotación uniforme de la misma $\omega$? Da ese período.

**Pista.** Iguala [(13.3)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-periodo), con $a=1$, a $2\cdot2\pi/\omega$.

**Solución.** Se pide $2\pi/\sqrt{\omega^2-1}=4\pi/\omega$, es decir $\omega=2\sqrt{\omega^2-1}$ y $\omega^2=4/3$: $\omega=2/\sqrt3=1{,}154701$. El período es $2\pi\sqrt3=10{,}882796$, el doble de $2\pi/\omega=5{,}441398$.

**Ejercicio 13.2** ★☆☆. Dos osciladores con $\omega_1=1{,}3$, $\omega_2=0{,}7$ y $K=0{,}2$: ¿se anclan? Calcula el período de batido y las frecuencias medias.

**Pista.** Compara $\Delta\omega$ con $2K$ y usa [(13.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#eq:sd13-batido).

**Solución.** $\Delta\omega=0{,}6>2K=0{,}4$: no se anclan. $T=2\pi/\sqrt{0{,}36-0{,}16}=14{,}049629$ y $\nu_{1,2}=1\pm\tfrac12\sqrt{0{,}2}=1{,}223607$ y $0{,}776393$.

**Ejercicio 13.3** ★☆☆. Demuestra que si $\Delta\omega=0$ y $K<0$, la oposición de fase $\varphi=\pi$ es estable y la fase $\varphi=0$ es inestable. Con $K=-0{,}3$, ¿con qué rapidez se acerca $\varphi$ a $\pi$?

**Pista.** Linealiza $\varphi'=-2K\operatorname{sen}\varphi$ en cada punto fijo.

**Solución.** La derivada es $-2K\cos\varphi$: en $\varphi=\pi$ vale $2K<0$ (estable) y en $0$ vale $-2K>0$ (inestable). Con $K=-0{,}3$ la distancia a $\pi$ se multiplica por $e^{-0{,}6t}$: baja a la mitad cada $\ln2/0{,}6\approx1{,}155$ unidades de tiempo.

**Ejercicio 13.4** ★★☆. Demuestra que el mapa del círculo es un difeomorfismo creciente del círculo si $K<1$ y que deja de ser inyectivo si $K>1$. ¿En qué punto se anula $F'$ cuando $K=1$?

**Pista.** Calcula $F'(x)=1-K\cos2\pi x$ y recuerda que $F(x+1)=F(x)+1$.

**Solución.** Si $K<1$, $F'>0$ en todo $\mathbb R$, así que $F$ es estrictamente creciente y, como $F(x+1)=F(x)+1$, induce una biyección del círculo con inversa $C^1$. Si $K>1$, $F'$ cambia de signo (se anula donde $\cos2\pi x=1/K$), $F$ sube y baja, y hay dos puntos con la misma imagen. Con $K=1$, $F'(0)=0$.

**Ejercicio 13.5** ★★☆. Calcula, con $\gamma=0{,}5$ y $K=3$, qué fracción de los osciladores está anclada en el límite $N\to\infty$ y compárala con el laboratorio 5.

**Pista.** Están anclados los $\lvert\omega\rvert\le Kr$; integra la densidad de Lorentz.

**Solución.** Con $r=\sqrt{2/3}=0{,}816497$, $Kr=2{,}449490$. La fracción es $\int_{-Kr}^{Kr}g=\frac2\pi\arctan(Kr/\gamma)=\frac2\pi\arctan(4{,}898979)=0{,}8718$: el $87{,}2\,\%$. Con cien osciladores salieron $88$ de $100$ con el laboratorio 5.

**Ejercicio 13.6** ★★★. Muestra que la ecuación de autoconsistencia da $K_c=4\gamma/\pi$ para frecuencias uniformes en $[-\gamma,\gamma]$ y calcúlalo para $\gamma=1$.

**Pista.** Usa $K_c=2/(\pi g(0))$ con $g(0)=1/2\gamma$.

**Solución.** La densidad uniforme es $g=1/2\gamma$ en el intervalo, así que $g(0)=1/2\gamma$ y $K_c=2\cdot2\gamma/\pi=4\gamma/\pi$. Con $\gamma=1$, $K_c=1{,}273240$. Con la uniforme la transición es abrupta ($r$ salta a un valor finito, Pazó, 2005), pero la incoherencia pierde la estabilidad en este valor.

**Ejercicio 13.7** ★★☆. En los dos osciladores de Hopf del [Proposición 13.2](https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html#sd13-reduccion) con $\mu=1$, $k=0{,}1$, $\omega_1=1{,}1$ y $\omega_2=1$: ¿se anclan? Halla $\varphi^*$ y el radio común. Una simulación dio $\varphi=0{,}5236$ y radios $0{,}9933$.

**Pista.** Usa el resultado exacto sobre $\rho_1=\rho_2$: $\varphi'=\Delta\omega-2k\operatorname{sen}\varphi$ y $\rho^2=\mu-k(1-\cos\varphi)$.

**Solución.** $\Delta\omega=0{,}1<2k=0{,}2$: se anclan, con $\varphi^*=\operatorname{arcsen}(0{,}5)=0{,}523599$. El radio es $\rho=\sqrt{1-0{,}1(1-\cos0{,}523599)}=\sqrt{0{,}986603}=0{,}9933$. Coinciden con la simulación porque la reducción es **exacta** sobre $\rho_1=\rho_2$ y esa variedad atrae.

**Ejercicio 13.8** ★★☆. Demuestra que si $\omega_2/\omega_1$ es irracional, la órbita de $(\theta_1,\theta_2)$ en el toro no pasa dos veces por el mismo punto, y que si es $p/q$ el período mínimo es $2\pi q/\omega_1$ (con $p,q$ primos entre sí).

**Pista.** Una órbita regresa si existe $t>0$ con $\omega_1t\in2\pi\mathbb Z$ y $\omega_2t\in2\pi\mathbb Z$ a la vez.

**Solución.** Si $\omega_1t=2\pi m$ y $\omega_2t=2\pi n$ con $m,n$ enteros positivos, entonces $\omega_2/\omega_1=n/m$ es racional; luego con razón irracional no hay regreso. Si $\omega_2/\omega_1=p/q$ irreducible, $n/m=p/q$ obliga a $m=qj$, $n=pj$ con $j\ge1$ entero (porque $p$ y $q$ no tienen factores comunes), y el menor $t$ es con $j=1$: $t=2\pi q/\omega_1$.

## Con la IA

### Prompt para la IA: Ponme a prueba con sincronización

```
Te doy los datos de dos osciladores acoplados ($\omega_1$, $\omega_2$ y $K$) y tú me dices, sin simular, si se anclan, en qué fase y con qué frecuencia; después cambias un dato para llevarme al borde $\Delta\omega=2K$ y me preguntas qué ve la órbita en el toro. Corrígeme si confundo el $K$ de la pieza «Dos osciladores» con el $K$ de Kuramoto.
```

### Prompt para la IA: Revisa mi simulación de Kuramoto

```
Te paso mi código con $N$ osciladores y frecuencias de Lorentz. Verifica que el acoplamiento se divide entre $N$, que el paso de integración es lo bastante chico para la frecuencia más grande ($\gamma\tan(\pi(1/2-1/2N))$) y que promedio $r$ después del transitorio. Dime qué esperarías ver bajo y sobre $K_c$ y por qué $r$ no cae a cero con $N$ finito.
```

## La idea clave

Un oscilador se reduce a su fase, y dos fases acopladas forman una ecuación en el círculo: si la diferencia de frecuencias cabe en el acoplamiento, $\lvert\Delta\omega\rvert\le2K$, se anclan y comparten un ritmo; si no, derivan con un batido. Con un forzamiento periódico, el anclaje $p{:}q$ llena las lenguas de Arnold, y con muchos osciladores, el acoplamiento crítico $K_c=2/\pi g(0)$ separa la incoherencia de la sincronía. **Muchos osciladores débilmente acoplados pueden ponerse de acuerdo sin que nadie los dirija.**

## Pruébate

### Pruébate

- **¿Cuándo se anclan dos osciladores acoplados?**
  Respuesta: Cuando $\lvert\Delta\omega\rvert\le2\lvert K\rvert$; entonces $\varphi'=\Delta\omega-2K\operatorname{sen}\varphi$ tiene un punto fijo estable.
- **¿Qué es el período de batido y de qué depende?**
  Respuesta: Lo que tarda $\varphi$ en dar una vuelta, $2\pi/\sqrt{\Delta\omega^2-4K^2}$; crece sin límite al acercarse a $\Delta\omega=2K$.
- **¿Por qué una recta en el toro con razón irracional llena el toro?**
  Respuesta: Porque sus pasadas por una sección son una rotación irracional del círculo, cuyas órbitas son densas.
- **¿Qué es una lengua de Arnold?**
  Respuesta: La región del plano $(\Omega,K)$ donde el número de rotación es una fracción fija $p/q$; nace en $p/q$ del eje $K=0$ y se ensancha con $K$.
- **¿Por qué el $K$ de Kuramoto no es el de «Dos osciladores»?**
  Respuesta: Kuramoto divide entre $N$; con $N=2$ queda $K/2$, así que $K_{\text{Kuramoto}}=2K_{\text{dos}}$.
- **¿Por qué $r$ no es cero bajo $K_c$ en la simulación?**
  Respuesta: Con $N$ finito quedan un resto que desaparece al crecer $N$: de orden $1/\sqrt N$ lejos de $K_c$ y más lento ($\approx N^{-1/4}$) en $K_c$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la curva de respuesta de fase de un oscilador y cómo se mide en una neurona o en una célula?
   Pista: busca «phase response curve».
2. ¿Cómo aparece un estado quimera en una red de osciladores idénticos y por qué rompe la simetría?
   Pista: busca «chimera state Kuramoto Battogtokh».
3. ¿Por qué la razón áurea se llama el número «más irracional»?
   Pista: busca «golden ratio continued fraction worst approximable».
4. ¿Para qué lleva un filtro un lazo de seguimiento de fase?
   Pista: busca «phase-locked loop loop filter».
5. ¿Qué dice la ecuación de oscilación (*swing equation*) de un generador?
   Pista: busca «swing equation power system».

## Para saber más

### Para saber más

- [Kuramoto model](https://en.wikipedia.org/wiki/Kuramoto_model) · el modelo, el parámetro de orden y el acoplamiento crítico, en inglés
- [Arnold tongue](https://en.wikipedia.org/wiki/Arnold_tongue) · las lenguas y el anclaje p/q, en inglés
- [Circle map](https://en.wikipedia.org/wiki/Circle_map) · el mapa del círculo y su número de rotación, en inglés
- [Devil's staircase](https://en.wikipedia.org/wiki/Devil%27s_staircase) · la escalera completa, en inglés
- [Synchronization (Scholarpedia)](http://www.scholarpedia.org/article/Synchronization) · una visión general, en inglés
- [Phase response curve (Scholarpedia)](http://www.scholarpedia.org/article/Phase_response_curve) · cómo un empujón cambia la fase, en inglés
- [Millennium Bridge, London](https://en.wikipedia.org/wiki/Millennium_Bridge,_London) · el caso del puente, en inglés
- [Phase-locked loop](https://en.wikipedia.org/wiki/Phase-locked_loop) · los PLL en electrónica, en inglés
- [Swing equation](https://en.wikipedia.org/wiki/Swing_equation) · el generador como oscilador, en inglés
- [scipy.integrate.solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · el integrador de la práctica

---

# Aplicaciones: epidemias, ecología, economía, ingeniería y datos

*Una epidemia sube, llega a un pico y se apaga sola, aunque quede gente sin contagiar. Enriquecer el ambiente de una presa puede dejarla al borde de la extinción, un pedido que tarda en llegar hace oscilar un almacén, y un sistema caótico puede domarse con empujones pequeños. Este capítulo usa lo aprendido en el curso para entender cinco campos: demuestra el umbral y el tamaño final del modelo SIR, la Hopf de los depredadores y los umbrales 1/e y π/2 de la demora, deduce la ley de control del caos de Ott, Grebogi y Yorke, y enseña a reconstruir un atractor con una sola serie (Takens) y a aprender las ecuaciones de los datos (SINDy).*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html.

El material de Matemática está en proceso de curado: puede tener errores.

Una epidemia no termina porque se acaben las personas, sino mucho antes: sube, llega a un pico y baja, y cuando se apaga queda gente sin contagiar. ¿Qué la frena, si nadie la detiene? La respuesta tiene una forma que ya conoces: un equilibrio que cambia de estabilidad cuando un número cruza el valor $1$. El capítulo recorre cinco campos (epidemias, ecología, economía, ingeniería y datos), y en todos aparecen los objetos del curso: puntos fijos, ciclos, bifurcaciones y atractores.

*Diagrama: **La misma geometría en cada ciencia.** Una fila por campo, con el objeto del curso que lo explica: el umbral $R_0=1$, la Hopf y la duplicación, la demora con $\tau/T=\pi/2$, la estabilización de equilibrios y de órbitas inestables, y la reconstrucción y el aprendizaje de la dinámica.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-1))

Los retratos de fase siguen la leyenda del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): punto estable lleno, inestable hueco, silla hueca con cruz, ciclo estable verde y grueso. **Aviso de notación:** en este capítulo $\tau$ es la **demora** (el tiempo que tarda en llegar un pedido o en actuar un efecto), no la traza de una matriz; las trazas se escriben en palabras.

## Epidemias: el modelo SIR, el umbral y la inmunidad de grupo

> **Imagínalo así.** Un incendio en un bosque no se apaga porque se acabe el fuego, sino porque cada árbol en llamas encuentra cada vez menos árboles sin quemar a su alrededor. Cuando por cada árbol ardiendo hay menos de uno nuevo que se enciende, el incendio retrocede, aunque queden árboles sin tocar.

El modelo clásico de Kermack y McKendrick (1927) divide a la población en tres grupos: **susceptibles** (*susceptible*, los que pueden contagiarse), **infectados** (*infectious*, los que contagian) y **recuperados** (*recovered*, los que ya no cuentan). De ahí el nombre **SIR**.

**Observación 14.1** (La galería). **SIR** (entra aquí): $S'=-\beta SI$, $I'=\beta SI-\gamma I$, $R'=\gamma I$, con $S,I,R$ **fracciones** de la población ($S+I+R=1$) y $R_0=\beta/\gamma$.

Aquí $\beta$ es la tasa de contagio (por día) y $\gamma$ la de recuperación: un infectado se recupera en promedio en $1/\gamma$ días. El **número básico de reproducción** (*basic reproduction number*) $R_0=\beta/\gamma$ es cuántas personas contagia en promedio un infectado que llega a una población toda susceptible: contagia a ritmo $\beta$ durante $1/\gamma$ días. Como $R=1-S-I$, basta mirar el plano $(S,I)$. Todos los puntos del eje $I=0$ son equilibrios, una recta entera: sin infectados nada cambia. Los de $S<1/R_0$ son **estables** (un poco de contagio los deja cerca), pero no **atractores**: cada perturbación termina en otro punto del eje, no en el mismo. Los de $S>1/R_0$ son inestables.

**Teorema 14.2** (umbral, pico y tamaño final del SIR). Sea $R_0=\beta/\gamma$, con $S(0)=S_0$, $I(0)=I_0>0$, $S_0+I_0=1$ y $R(0)=0$.

(a) $I$ crece mientras $S>1/R_0$ y decrece cuando $S<1/R_0$. Hay epidemia (al principio $I$ sube) si y solo si $R_0S_0>1$.

(b) Si $R_0S_0>1$, el máximo de $I$ vale

$$
I_{\max}=I_0+S_0-\frac1{R_0}-\frac{\ln(R_0S_0)}{R_0}.\tag{14.1}
$$

(c) $S$ baja a un límite $S_\infty>0$ y $I\to0$. Si $R_0S_0>1$, $S_\infty$ es la única raíz en $(0,1/R_0)$ de

$$
S_\infty=S_0\,e^{-R_0(1-S_\infty)}.\tag{14.2}
$$

(d) Si una fracción $p$ de la población está inmunizada al empezar y se agrega un solo infectado, no hay epidemia si y solo si $p\ge1-1/R_0$.

**Demostración · [Teorema 14.2](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#sd14-sir).** (a) $I'/I=\beta S-\gamma=\gamma(R_0S-1)$, y $S$ solo baja ($S'=-\beta SI\le0$). Con $S=S_0$ al comienzo, $I'(0)>0$ si y solo si $R_0S_0>1$.

(b) Mientras $I>0$, $S$ es estrictamente decreciente y se puede tomar como variable: $dI/dS=-1+1/(R_0S)$. Integrando, $I+S-\tfrac1{R_0}\ln S$ es constante a lo largo de cada órbita. $I$ es máxima donde $I'=0$, es decir, en $S=1/R_0$. Igualando el valor de la cantidad conservada en $t=0$ y en el máximo sale [(14.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-pico).

(c) $S$ es decreciente y positiva, así que tiene límite $S_\infty\ge0$. Además $R'=\gamma I\ge0$ y $R\le1$, luego $R$ tiene límite, y por tanto $I=1-S-R$ también. Si el límite de $I$ fuera $L>0$, tendríamos $R'\to\gamma L>0$ y $R\to\infty$: absurdo. Entonces $I\to0$ y $R_\infty=1-S_\infty$. Como $S'/S=-\beta I=-(\beta/\gamma)R'$, integrando $\ln(S_\infty/S_0)=-R_0R_\infty$, que es [(14.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-final).

Veamos que $S_\infty<1/R_0$. Si fuera $S_\infty\ge1/R_0$, entonces $S(t)>S_\infty\ge 1/R_0$ para todo $t$, así que $I'/I>0$ siempre y $I$ crecería sin acercarse a $0$. Para la unicidad, sea $h(s)=\ln s+R_0(1-s)-\ln S_0$. En $(0,1/R_0)$, $h'(s)=1/s-R_0>0$, $h\to-\infty$ cuando $s\to0^+$ y $h(1/R_0)=(R_0-1-\ln R_0)-\ln S_0>0$ porque $R_0-1-\ln R_0>0$ si $R_0\ne1$. Una función estrictamente creciente que cambia de signo tiene exactamente un cero.

(d) La población susceptible inicial es $S_0=1-p$ (con $I_0\to0$). Por (a) no hay epidemia si y solo si $R_0(1-p)\le1$, es decir, $p\ge1-1/R_0$. $\blacksquare$

∎

Con casi toda la población susceptible ($S_0\to1$, $I_0\to0$), [(14.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-final) queda $z=1-e^{-R_0z}$, donde $z=1-S_\infty$ es el **tamaño final** (*final size*) de la epidemia: la fracción que se contagió en total.

| $R_0$ | tamaño final $z$ | pico de $I$ | umbral de grupo $1-1/R_0$ |
|---|---|---|---|
| 1,5 | 0,582812 | 0,063023 | 0,333 |
| 2 | 0,796812 | 0,153426 | 0,5 |
| 2,5 | 0,892645 | 0,233484 | 0,6 |

Con $R_0=2$ el pico llega cuando $S=\tfrac12$, el umbral de la **inmunidad de grupo** (*herd immunity*, la fracción de inmunes con que cada caso contagia a menos de uno), pero la epidemia sigue: $S_\infty=0{,}203188$. Todavía contagia a casi el 30 % por inercia: el umbral protege **si se alcanza antes**, con vacunación. Si la vacuna protege solo a una fracción $e$, la cobertura necesaria es $(1-1/R_0)/e$.

*Diagrama: **El plano $(S,I)$ y las curvas de infectados.** A la izquierda, órbitas del SIR con $R_0=2$: suben hasta la recta $S=1/R_0$ y bajan hasta el eje. En el eje, los puntos a la derecha de la recta son inestables (huecos) y los de la izquierda estables, no atractores (llenos). A la derecha, $I(t)$ para $R_0=1{,}5$, $2$ y $2{,}5$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-2))

El eje $I=0$ cambia de carácter en $S=1/R_0$, el mismo cambio de la transcrítica del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html): el modelo con **reposición** de susceptibles, $I'=\beta I(1-I)-\gamma I$ (**SIS**, *susceptible-infectious-susceptible*; ejercicio 3), es una logística de $r=\beta-\gamma$ y capacidad $1-1/R_0$, que sale del cero justo en $R_0=1$.

> **Laboratorio interactivo: SIR: mueve la tasa de contagio y la de recuperación y mira el umbral de la epidemia**
>
> Mueve $\beta$ y $\gamma$ y mira las curvas de $S$, $I$ y $R$ y el plano $(S,I)$. La lectura da $R_0$, el tamaño final, el pico y el umbral de grupo. Baja $\beta$ hasta que $R_0$ pase de $1$ y mira qué pasa. Después vuelve a $R_0=1{,}5$ y sube los vacunados: ¿a partir de qué fracción desaparece la epidemia? Compara con $1-1/R_0$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-lab-1

El modelo es el esqueleto de otros más ricos: con **expuestos** (*exposed*, SEIR), con edades, con redes de contactos o con nacimientos. Todos suponen **mezcla homogénea** (*homogeneous mixing*: cualquiera puede contagiar a cualquiera) y se simulan con `scipy.integrate.solve_ivp`.

## Ecología: depredadores, competencia y caos en poblaciones

Dos piezas de la galería nacieron en la ecología y aquí vuelven.

**Observación 14.3** (La galería). **La oruga del abeto** (entró en el [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html)): $x'=rx(1-x/k)-\dfrac{x^2}{1+x^2}$, $k=10$. Con $r=0{,}5$ tiene tres equilibrios, $0{,}683375$, $2$ y $7{,}316625$, y sus pliegues están en $r=0{,}383971$ y $0{,}559525$: un brote es una silla-nodo con histéresis, y para volver de «plaga» a «rara» hay que bajar $r$ mucho más de lo que se subió.

**Observación 14.4** (La galería). **Conejos y ovejas** (entró en el [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)): $x'=x(3-x-2y)$, $y'=y(2-x-y)$. Dos especies compiten por el mismo pasto: la silla $(1,1)$ separa las cuencas, y según el punto de partida gana una y la otra se extingue (**exclusión competitiva**, *competitive exclusion*; cuencas en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html)).

Con depredadores, el modelo de Lotka y Volterra, en una versión sin parámetros, es $x'=x(1-y)$, $y'=y(x-1)$, con presas $x$ y depredadores $y$. Su equilibrio $(1,1)$ tiene valores propios $\pm i$ (un centro lineal), y aquí la linealización no miente.

**Proposición 14.5** (Lotka-Volterra conserva una cantidad). $H(x,y)=x-\ln x+y-\ln y$ es constante a lo largo de las órbitas en el primer cuadrante, y tiene un mínimo estricto en $(1,1)$, donde vale $2$. Todas las órbitas con $H>2$ son curvas cerradas alrededor del centro.

**Demostración · [Proposición 14.5](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#sd14-lv).** $\dot H=(1-\tfrac1x)x(1-y)+(1-\tfrac1y)y(x-1)=(x-1)(1-y)+(y-1)(x-1)=0$. El gradiente es $(1-1/x,\,1-1/y)$, nulo solo en $(1,1)$, y el hessiano $\operatorname{diag}(1/x^2,1/y^2)$ es definido positivo: es un mínimo. $H\to\infty$ en el borde y en el infinito, así que cada nivel $H=c>2$ es compacto y sin puntos fijos; es una curva cerrada, recorrida entera como en el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html). $\blacksquare$

∎

Desde $(2,1)$ el período es $6{,}608483$, apenas mayor que $2\pi=6{,}283185$ de las oscilaciones chicas. El modelo es demasiado bueno para ser verdad: es **estructuralmente inestable** (*structurally unstable*), porque cualquier retoque realista lo rompe. Si la presa tiene capacidad de carga $K$ y el depredador se satura (come una cantidad máxima aunque haya presas de sobra), queda el modelo de Rosenzweig y MacArthur:

$$
\begin{aligned}
x'&=x\Big(1-\frac xK\Big)-\frac{xy}{1+x},\\
y'&=y\Big(\frac x{1+x}-m\Big),
\end{aligned}\tag{14.3}
$$

con $0<m<1$ la mortalidad del depredador, ambos reescalados.

**Teorema 14.6** (la paradoja del enriquecimiento). En [(14.3)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-rm) el punto de coexistencia es $x^*=\dfrac m{1-m}$, $y^*=(1-x^*/K)(1+x^*)$, y existe si $K>x^*$. Su traza vale $\dfrac{x^*(K-1-2x^*)}{K(1+x^*)}$ y su determinante es positivo. Luego es estable si $K<K_H=\dfrac{1+m}{1-m}$ e inestable si $K>K_H$: en $K_H$ hay una bifurcación de Hopf.

**Demostración · [Teorema 14.6](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#sd14-rm).** En el equilibrio $x^*/(1+x^*)=m$, de donde $x^*=m/(1-m)$, y $y^*$ sale de anular el primer corchete. El jacobiano es

$$
J=\begin{pmatrix}1-\dfrac{2x^*}K-\dfrac{y^*}{(1+x^*)^2}&-\dfrac{x^*}{1+x^*}\\[2mm]\dfrac{y^*}{(1+x^*)^2}&0\end{pmatrix}.
$$

Como $y^*/(1+x^*)^2=(1-x^*/K)/(1+x^*)$, el elemento superior izquierdo, que es la traza, se simplifica a $x^*(K-1-2x^*)/\big(K(1+x^*)\big)$. El determinante es $\frac{x^*}{1+x^*}\cdot\frac{y^*}{(1+x^*)^2}>0$. Con determinante positivo, la estabilidad la decide el signo de la traza, que cambia en $K-1-2x^*=0$, o sea $K=1+2m/(1-m)=(1+m)/(1-m)$. En ese valor los valores propios son $\pm i\sqrt{\det}$, el cruce transversal de la Hopf del [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html). $\blacksquare$

∎

Con $m=\tfrac12$ resulta $x^*=1$ y $K_H=3$. En $K=2$ la traza es $-0{,}25$ y las órbitas caen en espiral al equilibrio; en $K=3$ los valores propios son $\pm0{,}408248\,i$; en $K=5$ la traza es $+0{,}2$ y aparece un ciclo estable con $x$ entre $0{,}036$ y $4{,}478$ y período $21{,}59$. Es la **paradoja del enriquecimiento** (*paradox of enrichment*, Rosenzweig, 1971): subir $K$ desestabiliza la coexistencia, y en el ciclo la presa roza el cero. La Hopf es supercrítica (*supercritical*, [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html)): simulando con $K=3{,}05$, $3{,}2$ y $3{,}5$, la semiamplitud de $x$ sale $0{,}318$, $0{,}643$ y $1{,}039$, unas $1{,}4\sqrt{K-3}$.

*Diagrama: **Tres planos presa-depredador.** Lotka-Volterra (centro, curvas cerradas), Rosenzweig-MacArthur con $K=2$ (foco estable) y con $K=5$ (ciclo límite estable que casi toca el eje de las presas).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-3))

Los insectos que se reproducen una vez al año se describen mejor con un mapa. El de Ricker, $x_{n+1}=x_ne^{\,r(1-x_n)}$, crece cuando la población es chica y cae por competencia cuando es grande.

**Proposición 14.7** (la primera duplicación del modelo de Ricker). $x^*=1$ es punto fijo para todo $r>0$ y es estable si $0<r<2$. En $r=2$ el multiplicador vale $-1$ y se duplica el período.

**Demostración · [Proposición 14.7](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#sd14-ricker).** $f(1)=1\cdot e^0=1$. La derivada es $f'(x)=e^{r(1-x)}(1-rx)$, y $f'(1)=1-r$. Por el [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html), el punto es estable si $|1-r|<1$, o sea $0<r<2$, y en $r=2$ el multiplicador es $-1$, la firma de una duplicación de período. $\blacksquare$

∎

La segunda duplicación llega en $r=2{,}526468$, y con $r=2{,}8$ el exponente de Lyapunov es $0{,}235>0$: hay caos ([cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)). Con $r=2{,}2$ la población alterna entre $1{,}5029$ y $0{,}4971$. Experimentos con escarabajos de la harina (Costantino y colaboradores, 1997) reportaron caos.

*Diagrama: **El diagrama de bifurcación de Ricker.** Para $r<2$ la población se estabiliza en $1$; en $r=2$ y $r=2{,}526$ se duplica el período, y después aparece el caos. A diferencia del logístico, el caos del Ricker incluye valores casi cero.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-4))

## Economía y dinámica de sistemas (la versión para empresas, en «Teoría de sistemas»)

> **Imagínalo así.** Abres la ducha y sale agua fría. Giras hacia el caliente y no pasa nada, así que giras más. Cuando por fin llega el agua caliente, te quemas, giras hacia el frío con exceso, y empiezas otra vez. No eres torpe: hay una **demora** entre lo que haces y lo que ves, y reaccionas a lo que ya pasó, no a lo que viene.

La misma historia ocurre con el inventario de una tienda. Se pide mercadería según el inventario de hace unas semanas, y mientras tanto ya se pidió más. Una **demora** (*delay*) vuelve el sistema de dimensión infinita: el estado es la historia entera de $I$ en $[t-\tau,t]$.

**Observación 14.8** (La galería). **Inventario con demora** (entra aquí): $I'(t)=P(t)-d$, con demanda constante $d$ y pedido $P(t)=\operatorname{lím}\big(d+(I^*-I(t-\tau))/T\big)$ entre $0$ y $2d$ (aquí $d=100$, $I^*=400$). Se pide según el inventario de hace $\tau$ semanas, con tiempo de ajuste $T$, para llevarlo al nivel deseado $I^*$. Sin el límite, queda la ecuación lineal $I'=-(I(t-\tau)-I^*)/T$; con él, la oscilación inestable se vuelve un ciclo.

El modelo es una **ecuación diferencial con retardo** (*delay differential equation*). Mientras el pedido no toque sus límites, con $u=I-I^*$ queda $u'=-u(t-\tau)/T$, que sin retardo sería $u'=-u/T$, una caída exponencial que nunca oscila. Con retardo, buscamos soluciones $u=e^{\lambda t}$:

$$
\lambda=-\frac1Te^{-\lambda\tau},\qquad\text{o, con } s=\lambda\tau,\ a=\frac\tau T:\qquad s=-a\,e^{-s}.\tag{14.4}
$$

**Teorema 14.9** (los umbrales $1/e$ y $\pi/2$ de la demora). Sea $a=\tau/T$. (a) La ecuación [(14.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-car) tiene raíces reales (negativas) si y solo si $a\le1/e$; para $a<1/e$ la mayor es $s=W_0(-a)$, la raíz dominante (hecho conocido de la función $W$, que no se demuestra aquí). (b) Si $a<\pi/2$, todas las raíces tienen parte real negativa y $u\to0$. (c) Si $a=\pi/2$ hay raíces imaginarias puras $\pm i/T$, de período $2\pi T=4\tau$; si $a>\pi/2$ hay raíces con parte real positiva y la oscilación crece. Así, hay tres comportamientos: sin oscilar ($a<1/e$), oscilación que se apaga ($1/e<a<\pi/2$) y oscilación que crece ($a>\pi/2$).

**Demostración · [Teorema 14.9](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#sd14-demora).** (a) Una raíz real cumple, multiplicando por $e^s$, $s\,e^s=-a$. La función $g(s)=se^s$ tiene $g'(s)=(1+s)e^s$: baja de $0$ a $-1/e$ en $(-\infty,-1)$ y sube de $-1/e$ a $\infty$ en $(-1,\infty)$. Luego $g(s)=-a<0$ tiene solución si y solo si $-a\ge-1/e$, y las soluciones son negativas.

(b) Sea $\lambda=x+iy$ una raíz con $x\ge0$. Tomando módulos en [(14.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-car), $|\lambda|T=e^{-x\tau}\le1$, de donde $|y|\tau\le|\lambda|\tau\le a<\pi/2$ y $\cos(y\tau)>0$. La parte real de [(14.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-car) dice $x=-\frac1Te^{-x\tau}\cos(y\tau)<0$, una contradicción.

(c) Una raíz $\lambda=i\omega$, $\omega>0$, cumple $i\omega T=-\cos\omega\tau+i\operatorname{sen}\omega\tau$. Luego $\cos\omega\tau=0$ y $\omega T=\operatorname{sen}\omega\tau>0$, lo que obliga a $\omega\tau=\pi/2+2n\pi$ y $\omega T=1$. Dividiendo, $a=\omega\tau/(\omega T)=\pi/2+2n\pi$: las raíces cruzan el eje imaginario solo en esos valores de $a$, y con $n=0$ el primero es $a=\pi/2$, con $\omega=1/T$. Para ver que el cruce es hacia la derecha, se deriva $\lambda+\frac1Te^{-\lambda\tau}=0$ respecto de $\tau$; usando $e^{-\lambda\tau}/T=-\lambda$ queda $d\lambda/d\tau=-\lambda^2/(1+\tau\lambda)$, que en $\lambda=i\omega$ vale $\omega^2/(1+i\omega\tau)$, con parte real $\omega^2/(1+\omega^2\tau^2)>0$: **todos** los cruces son hacia la derecha. Las raíces con $\operatorname{Re}\lambda\ge0$ cumplen $|\lambda|\le1/T$ (por el módulo de [(14.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-car)), así que no llegan desde el infinito y solo pueden entrar al semiplano derecho cruzando el eje, y por (b) no había ninguna para $a<\pi/2$. En $a=\pi/2$ entra un par, y como ningún cruce posterior es hacia la izquierda, para todo $a>\pi/2$ queda al menos un par con parte real positiva. $\blacksquare$

∎

Las raíces dominantes se escriben con la **función W de Lambert** (*Lambert W function*, la inversa de $se^s$): $s=W_0(-a)$. Para $a=0{,}25$ vale $-0{,}357403$; para $a=1$, $-0{,}318132\pm1{,}337236\,i$; para $a=2$, $+0{,}172816\pm1{,}673686\,i$. En el cruce, $s=\pm i\pi/2$.

*Diagrama: **Tres respuestas del inventario.** Con $T=4$ semanas, partiendo con un inventario de $240$ y nivel deseado $400$: con $\tau/T=0{,}25$ vuelve sin pasarse; con $\tau/T=1$ oscila y se apaga; con $\tau/T=2$ crece hasta un ciclo, porque el pedido está limitado entre $0$ y $200$ (el doble de la demanda $d=100$).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-5))

*Diagrama: **La raíz dominante en el plano complejo.** Al crecer $a=\tau/T$ la raíz parte de $0$, baja por el eje real hasta $-1$ (en $a=1/e$ choca con otra raíz real y se vuelve compleja), sube y cruza el eje imaginario en $i\pi/2$ cuando $a=\pi/2$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-6))

> **Laboratorio interactivo: Ciclos económicos: mueve los parámetros de un modelo de inventarios y mira la oscilación**
>
> Mueve $\tau$ y $T$ y mira el inventario, los pedidos y dónde cae $\tau/T$ respecto de $1/e$ y $\pi/2$. La lectura da la raíz dominante de [(14.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-car) y el período simulado. Prueba $\tau/T=2$ con y sin el límite al pedido: con el límite, calcula $4\tau$ y compáralo con el período simulado.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-lab-2

Con el límite al pedido, $T=4$ y $\tau=8$, el inventario oscila entre unos $-190$ y $1000$ con período de unas $31$ semanas, cerca de $4\tau=32$. Es una simulación, no un teorema: una Hopf que el límite convierte en ciclo ([cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html)).

En el **juego de la cerveza** (*beer game*) de la cadena de suministro, cada eslabón pide según su inventario y la demora de entrega alimenta el **efecto látigo** (*bullwhip effect*): oscilaciones que se amplifican río arriba. Kalecki (1935) explicó ciclos económicos con el retardo entre decidir y terminar una inversión, y Goodwin (1967) el ciclo entre empleo y salarios con ecuaciones tipo Lotka-Volterra. Con demora y no linealidad, hasta una sola variable puede ser caótica (Mackey y Glass, 1977). La versión para empresas es de [Teoría de sistemas](https://aaramirez.github.io/teoria-de-sistemas/06-demoras-y-oscilacion.html) ([existencias y flujos](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html), [simular](https://aaramirez.github.io/teoria-de-sistemas/08-simular-sistemas.html)); aquí solo se ve la geometría.

## Ingeniería: control, estabilidad y el control del caos

**Controlar** (*control*) es elegir una entrada $u$ en $\mathbf x'=\mathbf f(\mathbf x,u)$ para que el sistema haga lo que se quiere. La idea más simple es la **realimentación** (*feedback*): $u$ depende del estado y así se mueven los valores propios.

Toma el péndulo de la galería de pie, arriba, cuyo equilibrio es una silla (valores propios $0{,}904988$ y $-1{,}104988$ con $b=0{,}2$). Con $\psi=\theta-\pi$ y un par $u$ sobre el eje, queda $\psi'=\omega$, $\omega'=\psi-b\omega+u$. Con la ley $u=-k_1\psi-k_2\omega$,

$$
\psi''+(b+k_2)\psi'+(k_1-1)\psi=0 .\tag{14.5}
$$

La ecuación característica $\lambda^2+(b+k_2)\lambda+(k_1-1)=0$ tiene las dos raíces con parte real negativa si y solo si $b+k_2>0$ y $k_1>1$ (los dos coeficientes son positivos; es Routh-Hurwitz en grado dos). Con $b=0{,}2$, $k_1=2$ y $k_2=1$ salen $\lambda=-0{,}6\pm0{,}8\,i$. Por el [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html), el péndulo no lineal queda localmente estable. Hace falta $k_1>1$: hay que empujar más fuerte que la gravedad. Para estabilidad **global** se diseña una función de Lyapunov ([cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html)).

El caos plantea otra pregunta. Un atractor caótico está lleno de **órbitas periódicas inestables** (*unstable periodic orbits*; el [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html) mostró que con período $3$ hay de todos los períodos) y la órbita real pasa cerca de todas. Es una ventaja: en vez de construir una dinámica nueva, basta **estabilizar una órbita inestable que ya existe**, con empujones minúsculos. La idea es de Ott, Grebogi y Yorke (1990), el método **OGY**: esperar a que la órbita pase cerca del punto fijo y entonces corregir el parámetro $r$ un poco, en cada paso, en proporción a la distancia.

Prueba la idea en el mapa logístico con $r_0=3{,}9$, que es caótico. El **punto fijo inestable** es $x^*=1-1/r_0$. La regla permitida es $r_n=r_0+\delta r_n$, con $\delta r_n=k\,(x_n-x^*)$ y $|\delta r_n|$ limitado a un máximo (si no, se anula). El factor $k$ es la **ganancia** (*gain*), y te toca hallar la que funciona.

> **Laboratorio interactivo: Controlar el caos: aplica pequeños empujones en el momento justo y estabiliza una órbita inestable**
>
> Parte de $x_0=0{,}3$, sin control ($k=0$), y mira la serie caótica. Sube $k$ y mira la banda gris, la ventana donde se permite empujar, y las barras de los empujones. Busca una ganancia con la que la órbita quede clavada en $x^*$ y se pueda dejar de mirar. Después prueba otros valores de $k$, otro empujón máximo, otro $x_0$ y un poco de ruido. ¿Qué rango de $k$ funciona? ¿Y cuál da la captura más limpia?
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-lab-3

Ahora el cálculo. Sea $f(r,x)=rx(1-x)$. Linealizando en $(r_0,x^*)$ con $e_n=x_n-x^*$ y $\delta=r-r_0$,

$$
e_{n+1}\approx f_x\,e_n+f_r\,\delta_n,\qquad f_x=2-r_0,\quad f_r=x^*(1-x^*).\tag{14.6}
$$

**Teorema 14.10** (la ley de control de Ott, Grebogi y Yorke en el logístico). Sea $r_0>2$ y $x^*=1-1/r_0$. Con $\delta_n=k\,e_n$ y $k=-f_x/f_r=\dfrac{r_0-2}{x^*(1-x^*)}$, el error cumple exactamente

$$
e_{n+1}=C_n\,e_n^2,\qquad C_n=k(1-2x^*)-(r_0+\delta_n).\tag{14.7}
$$

Más en general, la linealización $e_{n+1}=(f_x+f_rk)e_n$ contrae si y solo si $|f_x+f_rk|<1$.

**Demostración · [Teorema 14.10](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#sd14-ogy).** Con $x=x^*+e$ y $r=r_0+\delta$, $f(r,x)=(r_0+\delta)\big[x^*(1-x^*)+(1-2x^*)e-e^2\big]$. Como $r_0x^*(1-x^*)=x^*$ y $r_0(1-2x^*)=2-r_0=f_x$, queda

$$
e_{n+1}=\delta f_r+f_xe+\delta(1-2x^*)e-(r_0+\delta)e^2 .
$$

Si $\delta=ke$ y $kf_r=-f_x$, los dos primeros términos se cancelan, y el resto es $e^2\big[k(1-2x^*)-(r_0+\delta)\big]$, que es [(14.7)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-cuadr). Para el caso general, $e_{n+1}=(f_x+f_rk)e_n$ más términos de orden dos, y una recta $e\mapsto\mu e$ contrae si y solo si $|\mu|<1$. $\blacksquare$

∎

Con $r_0=3{,}9$: $x^*=0{,}743590$, $f_x=-1{,}9$, $f_r=0{,}190664$ y $k=9{,}965172$. El error se **eleva al cuadrado** en cada paso, con $C\approx-8{,}75$: con $e=0{,}005$ el siguiente es $-8{,}80\,e^2=-2{,}2\cdot10^{-4}$, y después $-4{,}2\cdot10^{-7}$. Cualquier $k$ con $|{-1{,}9}+0{,}190664\,k|<1$, es decir, $4{,}72<k<15{,}21$, estabiliza el punto, pero más despacio (linealmente) y con una ventana $|x-x^*|\le0{,}1/k$ más angosta cuanto mayor es $k$.

*Diagrama: **El control en dos miradas.** A la izquierda, la serie $x_n$ desde $0{,}3$: caótica hasta que, en $n=17$, entra en la ventana y el empujón la deja clavada en $x^*$. A la derecha, el esquema de un paso: un pequeño cambio de $r$ mueve la curva del mapa justo para que la imagen de $x_n$ caiga sobre $x^*$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-7))

Queda la espera. La órbita libre pasa por la ventana en el $1{,}3\,\%$ de los pasos, y desde $500$ condiciones iniciales al azar la captura tarda una mediana de $104$ pasos; desde $0{,}3$, $n=17$ es un caso afortunado. Con ruido, el control sigue activo.

> **En la práctica.** El método se probó con una cinta magnetoelástica (Ditto y colaboradores, 1990), con láseres y circuitos, y en tejido cardíaco (Garfinkel y colaboradores, 1992); no se volvió una terapia estándar. La variante de Pyragas (1992) usa la señal retrasada y no necesita el modelo.

## Del dato al sistema: el teorema de encaje de Takens

> **Imagínalo así.** Un médico no ve el corazón: ve una señal, el electrocardiograma. Si junta cada valor con el de un instante antes, dibuja un punto en un plano; con dos retardos, en el espacio. Al seguir esos puntos aparece una curva cuya forma depende del corazón y no del aparato: el estado oculto se reconstruye con la historia de la señal.

Muchas veces se mide una sola cantidad $s(t)$ de un sistema con muchas variables. Packard, Crutchfield, Farmer y Shaw (1980) propusieron usar los **retardos** de la serie como coordenadas, y Takens (1981) demostró por qué funciona. Las **coordenadas de retardo** (*delay coordinates*) con retardo $\tau$ y dimensión $m$ son

$$
\Phi(\mathbf x)=\big(s(\mathbf x),\,s(\varphi_{-\tau}\mathbf x),\,\dots,\,s(\varphi_{-(m-1)\tau}\mathbf x)\big)\in\mathbb R^m ,\tag{14.8}
$$

donde $s=h(\mathbf x)$ es la función observada y $\varphi$ el flujo. Un **encaje** (*embedding*) es una aplicación suave, inyectiva y con derivada inyectiva, que identifica el atractor con su imagen. En español se lo llama también, de forma laxa, «teorema de inmersión de Takens».

**Teorema 14.11** (Takens). Sea $M$ una variedad compacta de dimensión $d$, $\varphi$ un flujo suave en $M$ y $h:M\to\mathbb R$ una observación suave. Para un conjunto genérico de pares $(\varphi,h)$ y de retardos $\tau$, la aplicación $\Phi$ de [(14.8)](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#eq:sd14-retardo) es un encaje de $M$ en $\mathbb R^m$ si $m\ge2d+1$.

Se enuncia sin demostración (Takens, 1981; Sauer, Yorke y Casdagli, 1991, lo extienden a atractores con **dimensión de caja** fraccionaria, *box-counting dimension*: basta $m>2d_{\text{caja}}$). El $2d+1$ sale de contar: los pares de puntos de $M$ forman un conjunto de dimensión $2d$, y que las imágenes coincidan impone $m$ ecuaciones, que genéricamente ningún par cumple si $m>2d$. Un encaje conserva lo que no depende de las coordenadas: la forma topológica, la dimensión y los exponentes de Lyapunov.

**Ejemplo 14.12** (una oscilación se reconstruye con un retardo). Sea $s(t)=\cos t$ (un ciclo, $d=1$). El vector $(s(t),s(t-\tau))=(\cos t,\cos(t-\tau))$ recorre una elipse. Si $\operatorname{sen}\tau\ne0$ la curva es cerrada y sin cruces, porque $\operatorname{sen}t=\big(b-a\cos\tau\big)/\operatorname{sen}\tau$ se recupera de $(a,b)=(\cos t,\cos(t-\tau))$. Si $\operatorname{sen}\tau=0$ (por ejemplo, $\tau=\pi$), $b=-a$ y la elipse se aplasta sobre un segmento: $t$ y $-t$ dan el mismo punto.

El ejemplo muestra que $\tau$ importa: con uno chico la figura se aplasta sobre la diagonal; con uno grande, la dinámica caótica ya decorrelacionó las coordenadas y la figura se enreda. El **retardo** se elige en el primer mínimo de la **información mutua** (*mutual information*, cuánto dice $s(t)$ de $s(t+\tau)$) o donde la **autocorrelación** (*autocorrelation*, cuánto se parece la serie a sí misma desplazada) baja a $1/e$. La **dimensión** $m$ se elige contando **falsos vecinos** (*false nearest neighbors*, Kennel, Brown y Abarbanel, 1992): se toma el vecino más cercano de cada punto en dimensión $m$ y se ve si, al agregar una coordenada, se aleja mucho; si sí, era falso: parecía cercano porque la figura estaba proyectada y cruzada. Se sube $m$ hasta que casi no queden.

*Diagrama: **Cuatro vistas del atractor.** El verdadero, y reconstruidos con una sola serie de $x$ y retardos de $0{,}02$ (aplastado sobre la diagonal), $0{,}15$ (parecido al verdadero) y $0{,}6$ (enredado).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-8))

*Diagrama: **Reconstruir un atractor.** Medir la serie, elegir $\tau$, contar los falsos vecinos para $m=1,2,3,\dots$, volver atrás si quedan, armar los vectores y medir la forma y los exponentes.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-9))

Para Lorenz ([cap. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html)) la dimensión es $d\approx2{,}06$, así que el teorema garantiza $m=5$. En la práctica alcanza $m=3$.

> **Laboratorio interactivo: Takens: reconstruye un atractor con una sola serie y sus retardos**
>
> Elige qué coordenada de Lorenz se mide (la única serie) y mueve $\tau$. A la izquierda, el atractor verdadero; a la derecha, lo que se reconstruye con retardos. La lectura da la autocorrelación y la fracción de falsos vecinos para $m=1,2,3,4$. Busca un $\tau$ que dé una figura sin cruces. Después prueba con $z$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-lab-4

La reconstrucción es una imagen **deformada** del atractor, equivalente en lo que importa. La observación $z$ de Lorenz muestra lo que puede salir mal.

**Proposición 14.13** (la serie de $z$ no distingue las dos alas). En Lorenz, $S(x,y,z)=(-x,-y,z)$ es una simetría: si $(x(t),y(t),z(t))$ es solución, también lo es $(-x,-y,z)$, con la misma $z(t)$. Por tanto $\Phi$ con $s=z$ toma el mismo valor en un punto y en su simétrico, y no es inyectiva.

**Demostración · [Proposición 14.13](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#sd14-z).** Se sustituye $(x,y,z)\to(-x,-y,z)$ en el campo: $x'$ y $y'$ cambian de signo con $x$ e $y$, $-\sigma(y-x)\to\sigma(-y+x)$, y $z'=xy-\beta z$ no cambia porque $xy=(-x)(-y)$. Entonces $S$ lleva soluciones en soluciones y $z(t)$ es igual en las dos. $\blacksquare$

∎

Eso no contradice a Takens: la condición es **genérica**, y $z$ la viola por la simetría. Lo reconstruido con $z$ es el atractor pegado por ella (las dos alas encimadas). Pesan además las series cortas y el ruido.

### Práctica (en la terminal): Reconstruir el atractor de Lorenz con una sola coordenada

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a integrar Lorenz, quedarte con la coordenada $x$, elegir el retardo con la información mutua, contar los falsos vecinos y dibujar. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `takens.py` junto a `dinamica.py` y ejecútalo con `python takens.py`. Tarda unos segundos.

```
"""Takens: reconstruir el atractor de Lorenz a partir de una sola coordenada y sus retardos.

Uso: python takens.py   (necesita dinamica.py en la misma carpeta)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial import cKDTree

from dinamica import integrar

sys.stdout.reconfigure(encoding="utf-8")

def lorenz(u):
    x, y, z = u
    return [10 * (y - x), x * (28 - z) - y, x * y - 8 / 3 * z]

# 1. Una sola serie: la coordenada x, cada 0,01, después de 20 unidades de transitorio
t, u = integrar(lorenz, (1, 1, 1), 80, n=8001)
x = u[0][2000:]
dt = t[1] - t[0]
print(f"serie de x: {len(x)} puntos, desviación típica {x.std():.3f}")

# 2. El retardo: autocorrelación e información mutua (histograma de 16 cajas)
def autocorr(x, j):
    y = x - x.mean()
    return float((y[:-j] * y[j:]).sum() / (y * y).sum())

def info_mutua(x, j, cajas=16):
    H, _, _ = np.histogram2d(x[:-j], x[j:], bins=cajas)
    P = H / H.sum()
    px, py = P.sum(1), P.sum(0)
    ok = P > 0
    return float((P[ok] * np.log(P[ok] / np.outer(px, py)[ok])).sum())

lags = np.arange(1, 100)
ami = np.array([info_mutua(x, j) for j in lags])
minimos = [j for j in range(1, len(ami) - 1) if ami[j] < ami[j - 1] and ami[j] < ami[j + 1]]
j = int(lags[minimos[0]])
print(f"primer mínimo de la información mutua: retardo {j * dt:.2f} (autocorrelación {autocorr(x, j):.3f})")

# 3. La dimensión: fracción de falsos vecinos (Kennel, Brown y Abarbanel)
def falsos_vecinos(x, j, m, espera=25, rtol=10.0, atol=2.0):
    n = len(x) - m * j
    V = np.column_stack([x[k * j:k * j + n] for k in range(m)])
    extra = x[m * j:m * j + n]
    _, vec = cKDTree(V).query(V, k=2 * espera)
    falsos = 0
    for i in range(n):
        # vecino más cercano que no sea de la misma pasada por el atractor
        b = next(v for v in vec[i] if abs(v - i) >= espera)
        R = np.linalg.norm(V[i] - V[b])
        D = abs(extra[i] - extra[b])
        if R == 0 or D / R > rtol or np.hypot(R, D) / x.std() > atol:
            falsos += 1
    return falsos / n

print("falsos vecinos por dimensión de encaje:")
fn = []
for m in range(1, 6):
    fn.append(falsos_vecinos(x, j, m))
    print(f"  m = {m}: {100 * fn[-1]:5.1f} %")

# 4. El dibujo: el atractor verdadero y el reconstruido con m = 3
n = 2500
fig = plt.figure(figsize=(12, 4.2))
a = fig.add_subplot(1, 3, 1, projection="3d")
a.plot(u[0][2000:2000 + n], u[1][2000:2000 + n], u[2][2000:2000 + n], lw=0.5)
a.set_title("verdadero: (x, y, z)")
b = fig.add_subplot(1, 3, 2, projection="3d")
b.plot(x[2 * j:2 * j + n], x[j:j + n], x[:n], lw=0.5)
b.set_title(f"reconstruido: (x(t), x(t−{j * dt:.2f}), x(t−{2 * j * dt:.2f}))")
c = fig.add_subplot(1, 3, 3)
c.bar(range(1, 6), 100 * np.array(fn))
c.set_xlabel("dimensión de encaje m")
c.set_ylabel("falsos vecinos (%)")
fig.tight_layout()
plt.savefig("takens.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
serie de x: 6001 puntos, desviación típica 7.775
primer mínimo de la información mutua: retardo 0.18 (autocorrelación 0.640)
falsos vecinos por dimensión de encaje:
  m = 1:  99.1 %
  m = 2:   7.6 %
  m = 3:   0.2 %
  m = 4:   0.0 %
  m = 5:   0.0 %
```

**Qué observar:** con una sola coordenada ($m=1$) casi todo es falso ($99\,\%$); con $m=3$ casi no queda ninguno, mucho antes de los $m=5$ que garantiza el teorema. La figura del medio (se guarda `takens.png`) se parece al atractor, deformado. Cambia `u[0][2000:]` por `u[2][2000:]` en la línea de `x` y compara.

## Aprender la dinámica de los datos: SINDy y redes neuronales

Takens permite dibujar un atractor sin conocer las ecuaciones. ¿Se pueden **aprender** las ecuaciones? La idea de Brunton, Proctor y Kutz (2016) se llama **SINDy** (*sparse identification of nonlinear dynamics*, identificación dispersa de dinámicas no lineales) y parte de que casi todas las leyes de la física tienen pocos términos.

Se mide el estado $\mathbf x(t)$ y se estima su derivada. Se arma una **biblioteca** (*library*) de funciones candidatas $\Theta(\mathbf x)=[1,\,x,\,y,\,z,\,x^2,\,xy,\,xz,\,y^2,\,yz,\,z^2]$ y se busca una matriz de pesos $\Xi$ con

$$
\mathbf x'\approx\Theta(\mathbf x)\,\Xi ,\tag{14.9}
$$

donde cada columna es una ecuación. Los mínimos cuadrados ordinarios usarían todos los términos. La **regresión dispersa** (*sparse regression*) pide que casi todos los pesos sean cero. El algoritmo más simple es el de **mínimos cuadrados con umbral secuencial** (*sequential thresholded least squares*): se resuelven los mínimos cuadrados, se anulan los pesos menores que un umbral $\lambda$, se resuelve de nuevo solo con los términos que quedan, y se repite hasta que no cambie.

*Diagrama: **El flujo de SINDy.** Medir y derivar, armar la biblioteca, mínimos cuadrados, descartar con el umbral y repetir, leer el modelo y validarlo con datos nuevos.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-diagrama-10))

Con datos de Lorenz (derivadas exactas más ruido de desviación $\sigma=0{,}1$, que aquí no es el parámetro de Lorenz; $5000$ puntos con paso $0{,}01$, umbral $0{,}1$), el método recupera los siete términos de Lorenz con error menor que $0{,}002$ en cada coeficiente: $x'=-10{,}000x+10{,}000y$, $y'=28{,}001x-1{,}001y-1{,}000xz$, $z'=-2{,}667z+1{,}000xy$.

> **Laboratorio interactivo: SINDy: sube el ruido y el umbral y mira qué términos sobreviven**
>
> La tabla muestra qué términos sobreviven y la gráfica compara $x(t)$ del modelo con la verdadera. Empieza con el ruido de $0{,}1$ y el umbral de $0{,}1$. Sube el ruido hasta que aparezcan términos de más y después sube el umbral hasta que se pierda alguno verdadero. Cambia a «datos con ruido» y mira cómo el ruido se amplifica al derivar. El ruido tiene semilla $2026$; con «Otra semilla» cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html#14-lab-5

Tres lecciones salen del laboratorio. **Primera**, el umbral es un compromiso: bajo, entran términos falsos; alto, se pierden verdaderos (los de coeficiente $-1$ se caen con $\lambda>1$). **Segunda**, derivar amplifica el ruido: con ruido $\sigma$ en los datos y paso $h$, la derivada por diferencias de cinco puntos tiene ruido de unos $0{,}95\,\sigma/h$, casi cien veces $\sigma$ con $h=0{,}01$. **Tercera**, un buen ajuste no basta: aunque el error de los coeficientes sea de $10^{-3}$, la trayectoria del modelo se separa de la verdadera en unas ocho unidades de tiempo (la diferencia en $x$ pasa de $5$), porque el sistema es caótico ([cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)); lo que se valida es la forma del atractor y las estadísticas. Lo que no está en la biblioteca, SINDy no lo inventa.

SINDy es una de varias familias para aprender dinámica. Las **ecuaciones diferenciales neuronales** (*neural ODEs*, Chen y colaboradores, 2018) ponen una red neuronal en $\mathbf x'=\mathbf f_\theta(\mathbf x)$ y se entrenan con el **método adjunto** (*adjoint method*), la [retropropagación](https://aaramirez.github.io/aprendizaje-profundo/03-retropropagacion.html) (*backpropagation*) en tiempo continuo. La **computación de reservorio** (*reservoir computing*) usa una red recurrente fija y entrena solo la salida, y ha predicho varios **tiempos de Lyapunov** (*Lyapunov times*, el tiempo tras el cual un error crece $e$ veces) de sistemas caóticos. La **descomposición en modos dinámicos** (*dynamic mode decomposition*, DMD) ajusta un modelo lineal a los datos.

> **En la práctica.** Con la biblioteca PySINDy se escribe `model = ps.SINDy(optimizer=ps.STLSQ(threshold=0.1))` y `model.fit(X, t=dt)`. Para continuar equilibrios y ciclos al mover un parámetro, MatCont, XPPAUT o PyDSTool. En pronóstico del tiempo se usan conjuntos de simulaciones con condiciones iniciales perturbadas, justamente por la sensibilidad del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html).

## Ejercicios

**Ejercicio 14.1** ★☆☆. Para $R_0=3$ halla el umbral de grupo y, con casi toda la población susceptible, el tamaño final y el pico de infectados. Si una vacuna protege al $90\,\%$ de quienes la reciben, ¿qué cobertura hace falta?

**Pista.** El tamaño final es la raíz positiva de $z=1-e^{-3z}$ (por iteración desde $z=1$). El pico es $1-(1+\ln R_0)/R_0$.

**Solución.** Umbral $1-\tfrac13\cdot\!1=2/3\approx0{,}6667$. $z=0{,}940480$ (se contagia el $94\,\%$). Pico $1-(1+\ln3)/3=0{,}300463$. Con una vacuna del $90\,\%$ hace falta $0{,}6667/0{,}9=0{,}7407$: el $74\,\%$.

**Ejercicio 14.2** ★★☆. Con $T=5$ y $\tau=3$ la raíz dominante es $s=-0{,}670288\pm0{,}962477\,i$. ¿Cuál es el período de la oscilación que se apaga, y en qué factor se reduce la amplitud en cada ciclo?

**Pista.** $\lambda=s/\tau$. El período es $2\pi/\operatorname{Im}\lambda$ y el factor por ciclo es $e^{\operatorname{Re}\lambda\cdot\text{período}}$.

**Solución.** $\lambda=s/3$: $\operatorname{Im}\lambda=0{,}320826$, período $19{,}58$ semanas. $\operatorname{Re}\lambda=-0{,}223429$ y el factor es $e^{-0{,}223429\cdot19{,}58}=e^{-4{,}376}\approx0{,}0126$: cada ciclo reduce la amplitud unas $80$ veces.

**Ejercicio 14.3** ★★☆. Demuestra que en el SIS, $I'=\beta I(1-I)-\gamma I$, el estado sano $I=0$ es estable si $R_0<1$, y que si $R_0>1$ hay un equilibrio estable en $I^*=1-1/R_0$.

**Pista.** Es la logística $I'=rI(1-I/K)$ del [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), con $r=\beta-\gamma$.

**Solución.** $I'=(\beta-\gamma)I-\beta I^2=rI(1-I/K)$ con $r=\beta-\gamma$ y $K=(\beta-\gamma)/\beta=1-1/R_0$. Si $r<0$, $f'(0)=r<0$ y $I=0$ es estable (el otro equilibrio, negativo, no cuenta). Si $r>0$, $f'(0)>0$ y $f'(K)=-r<0$: $I^*=K$ es estable.

**Ejercicio 14.4** ★★★. Halla la ganancia $k$ de la ley de control para el logístico con $r_0=3{,}7$ y la ventana de captura con $|\delta r|<0{,}1$. ¿Qué intervalo de ganancias estabiliza el punto?

**Pista.** $k=(r_0-2)/\big(x^*(1-x^*)\big)$ y el intervalo sale de $|f_x+f_rk|<1$.

**Solución.** $x^*=1-1/3{,}7=0{,}729730$, $f_x=-1{,}7$, $f_r=0{,}197224$. $k=1{,}7/0{,}197224=8{,}619630$ y la ventana $|x-x^*|<0{,}1/k=0{,}011601$. Estabiliza si $|{-1{,}7}+0{,}197224\,k|<1$, es decir, $3{,}549<k<13{,}690$.

**Ejercicio 14.5** ★★★. Demuestra que $(\cos t,\cos(t-\tau))$ recorre una curva sin cruces si y solo si $\operatorname{sen}\tau\ne0$. ¿Qué dice eso de elegir el retardo?

**Pista.** Si $\operatorname{sen}\tau\ne0$, recupera $\operatorname{sen}t$ de las dos coordenadas; si es $0$, mira qué pasa con $t$ y $-t$.

**Solución.** Con $a=\cos t$ y $b=\cos t\cos\tau+\operatorname{sen}t\operatorname{sen}\tau$, si $\operatorname{sen}\tau\ne0$ se despeja $\operatorname{sen}t=(b-a\cos\tau)/\operatorname{sen}\tau$ y, con $\cos t=a$, queda determinado $t$ módulo $2\pi$: la curva es inyectiva. Si $\operatorname{sen}\tau=0$, $b=\pm a$ y $t$ y $-t$ dan el mismo punto. Un retardo múltiplo de medio período es el peor.

**Ejercicio 14.6** ★★☆. Con datos de Lorenz con ruido $\sigma=0{,}01$ en cada coordenada y paso $h=0{,}01$, calcula el ruido de la derivada por diferencias centrales de tres puntos, $(x_{k+1}-x_{k-1})/(2h)$, y compáralo con el ruido que se agrega a la derivada exacta en la cifra de referencia ($0{,}1$).

**Pista.** La varianza de una suma de variables independientes es la suma de las varianzas.

**Solución.** La desviación es $\sigma\sqrt2/(2h)=0{,}01\cdot1{,}4142/0{,}02=0{,}7071$, unas siete veces el ruido $0{,}1$ de la cifra de referencia. Derivar amplifica por $1/h$: ruido chico en los datos se vuelve grande en la derivada.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿qué modelo uso?

```
Te describiré cinco situaciones (una epidemia con vacunación, dos especies que compiten, un almacén con pedidos que tardan, un reactor que oscila, una serie de un solo sensor). Sin darme la respuesta, dime qué pregunta debo hacerme en cada una (¿hay umbral?, ¿hay demora?, ¿qué se mide?) y corrige mis respuestas.
```

### Prompt para la IA: Revisa mi ajuste de SINDy

```
Te pego mi código. Busca los errores que más cuestan: derivadas sin suavizar, una biblioteca sin el término que sospecho, un umbral que no cambié al cambiar la escala, y validación con los mismos datos. Señálalos sin reescribir mi código.
```

## La idea clave

Los mismos objetos geométricos aparecen en todas las ciencias: el umbral $R_0=1$, el $K_H$ y $\tau/T=\pi/2$ marcan bifurcaciones, un ciclo es un depredador y una oscilación de inventario, y un atractor se puede reconstruir y aprender de una sola serie. **Los mismos objetos geométricos (puntos fijos, ciclos, bifurcaciones y atractores) aparecen en todas las ciencias.**

## Pruébate

### Pruébate

- **¿Qué fija el umbral de una epidemia en el SIR, y por qué sigue después de alcanzarlo?**
  Respuesta: $S>1/R_0$; porque $I>0$ y $S$ sigue bajando hasta $S_\infty<1/R_0$.
- **¿Por qué enriquecer el ambiente puede acabar con la presa en Rosenzweig-MacArthur?**
  Respuesta: Para $K>K_H$ el equilibrio es inestable y aparece un ciclo en que la presa roza cero.
- **¿Cuándo oscila el inventario con demora y cuándo crece la oscilación?**
  Respuesta: Oscila si $\tau/T>1/e$ y crece si $\tau/T>\pi/2$.
- **¿Por qué el control OGY empuja el parámetro y no el estado?**
  Respuesta: Porque es el que se puede tocar de a poco; dentro de la ventana el error se eleva al cuadrado en cada paso.
- **¿Qué garantiza Takens y qué no?**
  Respuesta: Que con $m\ge2d+1$ y $\tau$ y observación genéricos hay un encaje; no dice qué $\tau$ ni qué $m$ usar.
- **¿Por qué un buen ajuste de SINDy puede dar trayectorias distintas de las verdaderas?**
  Respuesta: Porque el sistema es caótico: un error de coeficientes de $10^{-3}$ crece exponencialmente.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la matriz de próxima generación y cómo da $R_0$ en un modelo con varios grupos de población?
   Pista: busca «next-generation matrix basic reproduction number».
2. ¿Qué es el operador de Koopman y cómo se relaciona con la DMD?
   Pista: busca «Koopman operator dynamic mode decomposition».
3. ¿Qué es la «limitación del número impar» del control de Pyragas y por qué se discute?
   Pista: busca «odd number limitation delayed feedback control».
4. ¿Por qué la regularización L1 (*lasso*) produce modelos con pocos términos y en qué se parece al umbral de SINDy?
   Pista: busca «lasso sparse regression» y «sparse regression SINDy».
5. ¿Cómo se estima el exponente máximo de Lyapunov a partir de una sola serie, con los algoritmos de Wolf y de Rosenstein?
   Pista: busca «Rosenstein largest Lyapunov exponent time series».

## Para saber más

### Para saber más

- [Compartmental models in epidemiology](https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology) · SIR, SEIR y variantes, en inglés
- [Lotka-Volterra equations](https://en.wikipedia.org/wiki/Lotka%E2%80%93Volterra_equations) · presas y depredadores, en inglés
- [Paradox of enrichment](https://en.wikipedia.org/wiki/Paradox_of_enrichment) · Rosenzweig, en inglés
- [Lambert W function](https://en.wikipedia.org/wiki/Lambert_W_function) · resuelve se^s=-a, en inglés
- [Control of chaos](https://en.wikipedia.org/wiki/Control_of_chaos) · OGY y Pyragas, en inglés
- [Takens's theorem](https://en.wikipedia.org/wiki/Takens%27s_theorem) · enunciado y referencias, en inglés
- [Discovering governing equations from data](https://arxiv.org/abs/1509.03580) · el artículo de SINDy, en inglés
- [PySINDy](https://pysindy.readthedocs.io) · SINDy en Python, en inglés
