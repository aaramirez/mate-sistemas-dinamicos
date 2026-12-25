---
titulo: "El sistema de Lorenz: convección, el atractor extraño y el mapa de Lorenz"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
