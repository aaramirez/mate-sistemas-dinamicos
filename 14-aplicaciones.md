---
titulo: "Aplicaciones: epidemias, ecología, economía, ingeniería y datos"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
