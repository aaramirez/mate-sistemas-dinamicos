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
