---
titulo: "Bifurcaciones en el plano: Hopf, homoclínicas y de ciclos"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
