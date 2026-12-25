---
titulo: "Ciclos límite: Poincaré-Bendixson, Liénard y la exclusión de órbitas cerradas"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
