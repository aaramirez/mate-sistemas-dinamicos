---
titulo: "Qué es un sistema dinámico: estado, regla y órbitas"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
