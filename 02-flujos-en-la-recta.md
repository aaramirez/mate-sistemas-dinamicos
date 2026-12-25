---
titulo: "Flujos en la recta: puntos fijos, estabilidad y potencial"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
