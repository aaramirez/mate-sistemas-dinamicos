---
titulo: "Osciladores acoplados y sincronización: del péndulo de Huygens al modelo de Kuramoto"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/13-sincronizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
