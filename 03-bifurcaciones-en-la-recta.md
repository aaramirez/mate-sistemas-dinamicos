---
titulo: "Bifurcaciones en una dimensión: silla-nodo, transcrítica y horquilla"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
