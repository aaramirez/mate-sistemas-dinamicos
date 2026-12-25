---
titulo: "Mapas unidimensionales: la telaraña, el mapa logístico y la duplicación de período"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
