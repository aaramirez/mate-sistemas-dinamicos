---
titulo: "Funciones de Lyapunov, conjuntos límite y atractores"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones de Lyapunov, conjuntos límite y atractores

*Una canica suelta en un tazón con aceite termina en el fondo, y para saberlo no hace falta resolver ninguna ecuación: basta ver que su altura nunca sube. Este capítulo convierte esa idea en el método más general para probar estabilidad: las funciones de Lyapunov. Demuestra el teorema de Lyapunov, el principio de invariancia de LaSalle y que el conjunto al que tiende una órbita acotada es no vacío, compacto, conexo e invariante. Con ellos define atractor y cuenca de atracción, y enseña a estimar hasta dónde llega una prueba de estabilidad comparándola con la cuenca real.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html.

El material de Matemática está en proceso de curado: puede tener errores.

Suelta una canica de acero en un tazón lleno de aceite. Sin saber nada de la viscosidad ni de la forma exacta del tazón sabes dónde acabará: en el fondo. El argumento no resuelve nada. Dice solo que la **altura** de la canica baja mientras se mueve y que la única posición donde deja de bajar es el fondo. Si el tazón tiene dos hoyos, la canica acabará en uno de los dos, y cuál depende del punto de partida: la cresta que los separa es la divisoria de aguas.

En 1892 Aleksandr Lyapunov convirtió esa idea en teoría (su tesis, *El problema general de la estabilidad del movimiento*). La «altura» es una función $V$ del estado, y si baja a lo largo de las órbitas, el equilibrio es estable. Las **funciones de Lyapunov** funcionan donde la linealización del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html) se queda muda, y dan además una medida de hasta dónde llega la estabilidad. Los retratos usan la leyenda del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): punto estable lleno, inestable hueco, silla hueca con cruz, ciclo estable verde y grueso, variedad estable naranja con guiones. El color nunca va solo. Aquí, $V$ es la función de Lyapunov; en el [cap. 2](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), $V$ era el potencial con $f=-V'$, que es un caso particular.

## Funciones de Lyapunov: estabilidad sin resolver (repaso y continuación de «Ecuaciones diferenciales»)

> **Imagínalo así.** Un termómetro no te dice cuánto vale cada variable de una máquina, pero si la temperatura nunca sube y solo se detiene cuando la máquina está apagada, sabes que la máquina se apagará. Una función de Lyapunov es un termómetro del sistema: un solo número que resume el estado y que solo baja.

Sea $\mathbf x'=\mathbf f(\mathbf x)$ en un abierto $U\subseteq\mathbb R^n$, con $\mathbf f$ de clase $C^1$ y un punto fijo $\mathbf x^*=0$ (se puede trasladar). Se recuerdan dos definiciones de los capítulos 2 y 4. El origen es **estable** (*stable*, en el sentido de Lyapunov) si para todo $\varepsilon>0$ hay $\delta>0$ tal que $|\mathbf x(0)|<\delta$ implica $|\mathbf x(t)|<\varepsilon$ para todo $t\ge0$. Es **asintóticamente estable** (*asymptotically stable*) si además hay un entorno cuyas órbitas tienden a $0$.

**Definición 8.1** (derivada de V a lo largo del flujo). Sea $V:U\to\mathbb R$ de clase $C^1$. Su **derivada a lo largo del flujo** (*orbital derivative*) es

$$
\dot V(\mathbf x)=\nabla V(\mathbf x)\cdot\mathbf f(\mathbf x),\tag{8.1}
$$

y por la regla de la cadena ([cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html)) es la derivada de $V(\mathbf x(t))$ en $t=0$ para la solución que sale de $\mathbf x$. Se calcula **sin resolver la ecuación**. Una función $V$ es **definida positiva** (*positive definite*) si $V(0)=0$ y $V(\mathbf x)>0$ para $\mathbf x\ne0$.

**Teorema 8.2** (de Lyapunov). Sea $V$ de clase $C^1$ y definida positiva en un entorno $U$ del origen. (a) Si $\dot V\le0$ en $U$, el origen es estable. (b) Si $\dot V<0$ en $U\setminus\{0\}$, es asintóticamente estable. (c) Si en (b) $U=\mathbb R^n$ y además $V(\mathbf x)\to\infty$ cuando $|\mathbf x|\to\infty$ (**radialmente no acotada**, *radially unbounded*), toda órbita tiende al origen: es **globalmente** asintóticamente estable.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-lyapunov).** (a) Se fija $\varepsilon>0$ con la bola cerrada $\bar B_\varepsilon\subset U$. La esfera $|\mathbf x|=\varepsilon$ es **compacta** (*compact*: cerrada y acotada, de modo que una función continua alcanza en ella su mínimo) y $V>0$ en ella, así que $m=\min_{|\mathbf x|=\varepsilon}V>0$. Como $V$ es continua y $V(0)=0$, hay $\delta\in(0,\varepsilon)$ con $V<m$ en $B_\delta$. Una órbita que sale de $B_\delta$ cumple $V(\mathbf x(t))\le V(\mathbf x(0))<m$ mientras permanezca en $\bar B_\varepsilon$, porque $V$ no sube. Para llegar a la esfera tendría que tener $V\ge m$. Luego nunca la toca, se queda en $B_\varepsilon$ y existe para todo $t\ge0$.

(b) Con $\varepsilon,\delta$ como antes, sea una órbita que sale de $B_\delta$. $V(\mathbf x(t))$ es decreciente y positiva, así que tiende a un límite $L\ge0$. Si $L>0$, la órbita queda en $K=\{\mathbf x\in\bar B_\varepsilon: L\le V(\mathbf x)\le V(\mathbf x(0))\}$, compacto y sin el origen. Allí $\dot V$ es continua y negativa, luego $\dot V\le-\gamma<0$ para algún $\gamma$, y $V(\mathbf x(t))\le V(\mathbf x(0))-\gamma t\to-\infty$, absurdo. Entonces $L=0$. Dado $\eta>0$, $m_\eta=\min\{V(\mathbf x):\eta\le|\mathbf x|\le\varepsilon\}>0$, y cuando $V(\mathbf x(t))<m_\eta$ se tiene $|\mathbf x(t)|<\eta$. Así $\mathbf x(t)\to0$.

(c) Dado $\mathbf x_0$, el conjunto $\{V\le V(\mathbf x_0)\}$ es cerrado y acotado (por la hipótesis de crecimiento), luego compacto, y contiene a la órbita. Se repite (b) con ese compacto en lugar de $\bar B_\varepsilon$. $\blacksquare$

∎

*Diagrama: **El esquema de la prueba.** Una bola de radio $\varepsilon$, el mínimo $m$ de $V$ en su borde, la región $\{V<m\}$ dentro de ella y una bola más chica de radio $\delta$: lo que arranca en $B_\delta$ no sale de $\{V<m\}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-1))

Un ejemplo donde la linealización no decide. En $x'=y-x^3$, $y'=-x-y^3$ el jacobiano en el origen es $\begin{pmatrix}0&1\\-1&0\end{pmatrix}$, un centro lineal. Con $V=x^2+y^2$,

$$
\dot V=2x(y-x^3)+2y(-x-y^3)=-2x^4-2y^4<0\tag{8.2}
$$

fuera del origen y $V\to\infty$: el origen es globalmente asintóticamente estable. Lo que la linealización llamaba centro, los términos cúbicos lo vuelven sumidero.

*Diagrama: **La órbita solo cruza los anillos hacia dentro.** A la izquierda, las curvas $V=\text{cte}$ del ejemplo y una órbita que parte de $(1{,}2;\,0)$. A la derecha, $V$ contra el tiempo a lo largo de esa órbita: baja siempre.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-2))

Lo que $V$ dice depende solo del signo de $\dot V$, y conviene tenerlo a la vista.

*Diagrama: **Qué se concluye según el signo de $\dot V$.** Estrictamente negativa, estable asintóticamente. Menor o igual que cero, estable (y LaSalle puede dar más). De signo variable, nada con esa $V$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-3))

Dos advertencias. Que una candidata falle no prueba que el equilibrio sea inestable: solo que hay que probar otra (para probar inestabilidad existe el teorema de Chetaev, que se cita en «Para investigar»). Y el recíproco es cierto: si el origen es asintóticamente estable existe una función de Lyapunov (teoremas inversos de Massera y Kurzweil, sin demostración aquí); el difícil de la práctica es **encontrarla**.

## Construir una función de Lyapunov: energía, formas cuadráticas y ensayo

No hay receta general, pero hay tres fuentes de candidatas que cubren casi todo lo que se encuentra.

**La energía o el potencial.** En un sistema mecánico $V$ es la energía total (el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html) la usó como cantidad conservada). En un sistema gradiente $\mathbf x'=-\nabla U(\mathbf x)$, $V=U$ cumple $\dot V=-|\nabla U|^2\le0$, que anula la posibilidad de órbitas cerradas ([cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)). Con rozamiento, la energía deja de ser constante y pasa a ser candidata; lo que dice de ella se verá en la sección siguiente.

**Las formas cuadráticas** (*quadratic forms*: polinomios de segundo grado sin término lineal ni constante, como $x^2+cy^2$ o $1{,}5x^2-xy+y^2$). Si la linealización $\mathbf x'=A\mathbf x$ tiene todos los valores propios con parte real negativa, hay una $V$ cuadrática perfecta.

**Teorema 8.3** (la ecuación de Lyapunov). Si todos los valores propios de $A$ tienen parte real negativa, para toda matriz simétrica definida positiva $Q$ existe una única matriz simétrica definida positiva $P$ con

$$
A^{\mathsf T}P+PA=-Q .\tag{8.3}
$$

Con $V(\mathbf x)=\mathbf x^{\mathsf T}P\mathbf x$ se tiene $\dot V=-\mathbf x^{\mathsf T}Q\mathbf x<0$ para $\mathbf x\ne0$.

**Demostración · [Teorema 8.3](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-lineal).** Como $\operatorname{Re}\lambda<0$, $\lVert e^{At}\rVert\le Ce^{-\alpha t}$ con $\alpha>0$, y la integral $P=\int_0^\infty e^{A^{\mathsf T}t}Q\,e^{At}\,dt$ converge. Es simétrica. Es definida positiva: $\mathbf x^{\mathsf T}P\mathbf x=\int_0^\infty|Q^{1/2}e^{At}\mathbf x|^2dt$ es positiva si $\mathbf x\ne0$, pues $e^{At}\mathbf x\ne0$ y $Q^{1/2}$ es invertible. Además

$$
A^{\mathsf T}P+PA=\int_0^\infty\frac{d}{dt}\big(e^{A^{\mathsf T}t}Qe^{At}\big)dt=\lim_{T\to\infty}e^{A^{\mathsf T}T}Qe^{AT}-Q=-Q.
$$

Si $\mathbf x'=A\mathbf x$, $\dot V=\mathbf x'^{\mathsf T}P\mathbf x+\mathbf x^{\mathsf T}P\mathbf x'=\mathbf x^{\mathsf T}(A^{\mathsf T}P+PA)\mathbf x=-\mathbf x^{\mathsf T}Q\mathbf x$. La unicidad: si $P_1,P_2$ resuelven la ecuación, $D=P_1-P_2$ cumple $A^{\mathsf T}D+DA=0$, es decir $\frac d{dt}(e^{A^{\mathsf T}t}De^{At})=0$, y al hacer $t\to\infty$ queda $D=0$. $\blacksquare$

∎

Un ejemplo con $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$ (valores propios $-1$ y $-2$) y $Q=I$ da $P=\begin{pmatrix}1{,}25&0{,}25\\0{,}25&0{,}25\end{pmatrix}$, que se comprueba multiplicando. En la práctica $P$ se calcula con un solucionador lineal (`scipy.linalg.solve_continuous_lyapunov`). Y vale **también para el sistema no lineal**: si $\mathbf x'=A\mathbf x+\mathbf g(\mathbf x)$ con $\mathbf g=O(|\mathbf x|^2)$, la misma $V$ cumple $\dot V=-|\mathbf x|^2+2\mathbf x^{\mathsf T}P\mathbf g(\mathbf x)$, y el segundo término es de orden $|\mathbf x|^3$: cerca del origen $\dot V<0$. Es una demostración más corta de que la linealización decide cuando los valores propios tienen parte real negativa, y además da el tamaño de la región (sección 6).

**El ensayo.** Cuando la linealización es dudosa, se propone una $V$ con coeficientes libres, por ejemplo $V=x^2+cy^2$, y se eligen para que los términos mixtos de $\dot V$ no estropeen el signo. Con $x'=-x+y^2$, $y'=-y$ y $V=x^2+y^2$:

$$
\dot V=-2x^2-2y^2(1-x),\tag{8.4}
$$

que es negativa mientras $x<1$. No sirve en todo el plano, pero sí en el disco $\{V<1\}\subset\{|x|<1\}$, la cota fácil. Y se puede afinar: para $x>1$, $\dot V=0$ solo si $y^2=x^2/(x-1)$, es decir $V=x^3/(x-1)$, cuyo mínimo es $27/4$ en $(3/2,\pm3/\sqrt2)$; luego $\dot V<0$ en todo el disco $\{V<27/4\}$ (radio $\approx2{,}598$). La prueba es **local** y dice hasta dónde. El procedimiento completo cabe en un diagrama.

*Diagrama: **Construir una función de Lyapunov.** Linealizar y, si hace falta, resolver la ecuación de Lyapunov; si el sistema es mecánico o gradiente, usar su energía; si no, ensayar con coeficientes libres; calcular $\dot V$ y leer su signo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-4))

> **Laboratorio interactivo: Superficie de Lyapunov: mira la función como un cuenco y las órbitas bajando por él**
>
> Elige un sistema y mueve el peso $c$ de $V=x^2+c\,y^2$. El cuenco es $V$; la línea sobre él es la órbita, y las cruces del suelo marcan donde $\dot V>0$. La lectura dice si la candidata sirve. Con el sistema «cúbico» ya conoces el resultado; en «ensayo» y en «lineal», busca los pesos $c$ que funcionan.
>
> El cuenco es V; la línea sobre él, la órbita. En el suelo, las cruces marcan dónde V̇ > 0: ahí el flujo sube por el cuenco.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-1

> **En la práctica.** Las funciones de Lyapunov son la herramienta con la que se diseñan leyes de control (**funciones de Lyapunov de control**, *control Lyapunov functions*), por ejemplo para que un robot o un dron lleguen a su destino sin resolver su dinámica. La ecuación de Lyapunov es una instrucción de las bibliotecas de control y de álgebra lineal, como `scipy.linalg.solve_continuous_lyapunov`. Y la búsqueda automática de funciones de Lyapunov polinomiales se plantea como un problema de **suma de cuadrados** (*sum of squares*), que resuelven programas como SOSTOOLS.

## El principio de invariancia de LaSalle

> **Imagínalo así.** Una canica con aceite solo pierde energía mientras se mueve. Si en algún punto la energía deja de bajar, la canica no se detiene por eso: sigue su camino, y vuelve a perder energía un instante después, a menos que el camino se quede para siempre en el sitio donde no se pierde. Hay que preguntar no «dónde deja de bajar $V$» sino «dónde puede **quedarse** el sistema sin que $V$ baje».

El teorema de Lyapunov pide $\dot V<0$ en todo punto, y casi nunca se cumple con las energías que aparecen de forma natural: el rozamiento, además, rara vez actúa en todas las direcciones a la vez. El principio de LaSalle (1960; antes, Barbashin y Krasovskii, 1952) rescata esos casos. El laboratorio va primero: **predice antes de mirar**. Hay tres sistemas, cada uno con una $V$; para cada uno, elige dónde se anula $\dot V$ y adónde van las órbitas, y comprueba. Las respuestas aparecen solo después de comprobar.

> **Laboratorio interactivo: LaSalle: encuentra el conjunto donde la derivada se anula y mira a qué converge el sistema**
>
> Mueve la sonda para ver los valores de $V$ y $\dot V$; cada vez que $\dot V\approx0$ queda una marca. Con las marcas, elige tus dos predicciones y pulsa «Comprobar». Después suelta órbitas desde la sonda. El primer sistema es el péndulo con rozamiento $b=0{,}2$: pon la sonda en $(2;0)$ para comparar con el valor de referencia.
>
> Arrastra la sonda (o usa los deslizadores): donde V̇ ≈ 0 deja una marca. Con las marcas, haz tus dos predicciones y compruébalas. Las órbitas se sueltan después.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-2

Un conjunto $M$ es **invariante** (*invariant*) si toda órbita que pasa por él se queda en él, hacia adelante y hacia atrás, y **positivamente invariante** (*positively invariant*) si se queda hacia adelante.

**Teorema 8.4** (principio de invariancia de LaSalle). Sea $\Omega\subset U$ compacto y positivamente invariante, y $V:U\to\mathbb R$ de clase $C^1$ con $\dot V\le0$ en $\Omega$. Sea $E=\{\mathbf x\in\Omega:\dot V(\mathbf x)=0\}$ y $M$ el mayor conjunto invariante contenido en $E$. Entonces toda órbita que sale de $\Omega$ tiende a $M$ cuando $t\to\infty$.

La demostración necesita los conjuntos ω-límite de la sección siguiente y se hace allí. De él sale el criterio que se usa:

**Corolario 8.5** (de Barbashin y Krasovskii). Si $V$ es definida positiva, $\dot V\le0$ en un entorno del origen y el único conjunto invariante contenido en $\{\dot V=0\}$ es $\{0\}$, el origen es asintóticamente estable. Si además $\dot V\le0$ **en todo $\mathbb R^n$** y $V$ es radialmente no acotada, es globalmente asintóticamente estable.

Ahora sí el péndulo.

**Observación 8.6** (La galería). **El péndulo** (entró en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con la energía del [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html)): $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-b\,\omega$, con $b=0{,}2$ y $V=\tfrac12\omega^2+1-\cos\theta$ (se le suma $1$ para que valga $0$ abajo).

Se tiene $\dot V=\omega(-\operatorname{sen}\theta-b\omega)+\operatorname{sen}\theta\,\omega=-b\,\omega^2\le0$. **No es negativa estricta**: se anula en todo el eje $\omega=0$. Pero una órbita que esté en ese eje tiene $\omega'=-\operatorname{sen}\theta$, que solo es cero si $\theta=0$ o $\pm\pi$: salvo en esos puntos sale del eje enseguida. Para $c<2$ el conjunto $\Omega=\{V\le c\}$ (la componente que contiene al origen, dentro de $|\theta|<\pi$) es compacto y positivamente invariante, y el mayor invariante dentro del eje es $M=\{(0,0)\}$. Por LaSalle, **todo lo que arranca con $V<2$ en esa componente cae al origen**. Los otros puntos del eje, $(\pm\pi,0)$, son las sillas y tienen $V=2$: están fuera.

*Diagrama: **LaSalle en el péndulo.** La región $V\le1{,}6$, el eje donde $\dot V=0$ con guiones, y la órbita desde $(2;0)$: cruza el eje sin quedarse y termina en el origen. Desde $(2;0)$ se tiene $V=1{,}416147<2$; en $t=10$ el estado es $(-0{,}523522;\,-0{,}359901)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-5))

Otros dos casos del laboratorio. En $x'=y+x(1-x^2-y^2)$, $y'=-x+y(1-x^2-y^2)$, con $V=(x^2+y^2-1)^2$, se tiene $\dot V=-4(x^2+y^2)(x^2+y^2-1)^2$, que se anula en el origen y en la circunferencia unidad; ambos son invariantes (sobre la circunferencia el estado gira), así que LaSalle solo da $M=\{0\}\cup\{x^2+y^2=1\}$. Falta descartar el origen: el jacobiano ahí tiene valores propios $1\pm i$, de parte real positiva, así que es repulsor y ninguna órbita no nula tiende a él. Y como el ω-límite es **conexo** (*connected*: de una sola pieza; se prueba en la sección siguiente) y $M$ tiene dos piezas separadas, el ω-límite de una órbita no nula es la circunferencia entera. En $x'=-xy^2$, $y'=-yx^2$, con $V=x^2+y^2$, $\dot V=-4x^2y^2$ se anula en los dos ejes, y **cada punto de los ejes es un equilibrio**: $M$ son los ejes enteros y cada órbita termina en un punto distinto (como $x^2-y^2$ es constante, desde $(1{,}3;0{,}8)$ se llega a $(1{,}0247;\,0)$). El principio da el **conjunto**, no el punto.

## Conjuntos ω-límite y α-límite

La demostración de LaSalle pide saber **adónde va** una órbita. Eso es su conjunto límite. El [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html) ya lo definió y probó sus propiedades en el plano; aquí se repite la definición, se agrega el α-límite y se comprueba que nada de aquella prueba dependía de $n=2$.

**Definición 8.7** (conjuntos ω-límite y α-límite). El **conjunto ω-límite** (*ω-limit set*) de $\mathbf x$ es

$$
\omega(\mathbf x)=\{\mathbf y:\ \exists\,t_n\to+\infty\ \text{con}\ \varphi_{t_n}(\mathbf x)\to\mathbf y\}.\tag{8.5}
$$

El **α-límite** (*α-limit set*), $\alpha(\mathbf x)$, es lo mismo con $t_n\to-\infty$: es el ω-límite del sistema con el tiempo invertido.

El ω-límite de un punto que cae a un sumidero es el sumidero; el de una órbita que se enrolla sobre un ciclo es el ciclo. En van der Pol, el origen es repulsor y es el α-límite de todo punto distinto de él que esté dentro del ciclo. Este es el resultado básico.

**Teorema 8.8** (el ω-límite de una órbita acotada). Si $\varphi_t(\mathbf x)$, con $\mathbf x\in\mathbb R^n$, está definida para $t\ge0$ y es acotada, entonces $\omega(\mathbf x)$ es no vacío, compacto, conexo e invariante, y $\operatorname{dist}(\varphi_t(\mathbf x),\omega(\mathbf x))\to0$.

**Demostración · [Teorema 8.8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-omega-lema).** Es la prueba del [lema del cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html): usa solo que la semiórbita está en un compacto (aquí, la clausura de una órbita acotada de $\mathbb R^n$) y la continuidad del flujo, nunca que $n=2$; sus pasos (subsucesión convergente, intersección de cerrados, $\varphi_{t_n+s}\mathbf x\to\varphi_s\mathbf p$, valor intermedio) se repiten tal cual. Lo nuevo es el **α-límite**: es el ω-límite del sistema con el tiempo invertido, $\mathbf x'=-\mathbf f(\mathbf x)$, así que tiene las mismas propiedades si la órbita hacia atrás es acotada. $\blacksquare$

∎

Con él se demuestra el principio de la sección anterior.

**Demostración · [Teorema 8.4](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-lasalle).** Sea $\mathbf x\in\Omega$. La órbita queda en $\Omega$ (positivamente invariante y compacto), luego es acotada. $V(\varphi_t(\mathbf x))$ no crece y está acotada inferiormente en el compacto $\Omega$: tiende a un límite $L$. Si $\mathbf y\in\omega(\mathbf x)$, hay $t_n\to\infty$ con $\varphi_{t_n}(\mathbf x)\to\mathbf y$, así que $V(\mathbf y)=L$: **$V\equiv L$ en $\omega(\mathbf x)$**. Como $\omega(\mathbf x)$ es invariante, para $\mathbf y\in\omega(\mathbf x)$ la órbita $\varphi_s(\mathbf y)$ está en $\omega(\mathbf x)$ y $V(\varphi_s(\mathbf y))=L$ para todo $s$; derivando en $s=0$, $\dot V(\mathbf y)=0$. Entonces $\omega(\mathbf x)\subset E$, es invariante, y por tanto $\omega(\mathbf x)\subset M$. Como la órbita se acerca a $\omega(\mathbf x)$, se acerca a $M$. $\blacksquare$

∎

**Demostración · [Corolario 8.5](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-barbashin).** *Local.* Por la parte (a) del teorema de Lyapunov, con $\varepsilon$, $m=\min_{|\mathbf x|=\varepsilon}V$ y $\delta$ de aquella prueba, el origen es estable. Se toma $c<m$ y $\delta'>0$ con $V<c$ en $B_{\delta'}$. El conjunto $\Omega=\{\mathbf x\in\bar B_\varepsilon:V(\mathbf x)\le c\}$ es compacto y positivamente invariante (una órbita no puede llegar a la esfera, donde $V\ge m>c$) y contiene a $B_{\delta'}$. Por LaSalle, toda órbita de $B_{\delta'}$ tiende al mayor invariante dentro de $\{\dot V=0\}$, que es $\{0\}$. *Global.* Dado $\mathbf x_0$, $\Omega=\{V\le V(\mathbf x_0)\}$ es compacto, pues $V$ es radialmente no acotada, y es positivamente invariante **porque $\dot V\le0$ en todo $\mathbb R^n$**: sin esa hipótesis la órbita podría salir de $\Omega$ por una zona donde $V$ sube. LaSalle da otra vez $\mathbf x(t)\to0$. $\blacksquare$

∎

El laboratorio muestra un conjunto límite como la **cola** de una órbita.

**Observación 8.9** (La galería). **Van der Pol** (entró en el [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)): $x'=y$, $y'=\mu(1-x^2)y-x$, con $\mu=1$; el ciclo tiene amplitud $2{,}0086$ y período $6{,}663287$.

**Observación 8.10** (La galería). **Conejos y ovejas** (entraron en el [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)): $x'=x(3-x-2y)$, $y'=y(2-x-y)$.

Para que haya un ejemplo con un conjunto límite que no sea un punto ni un ciclo, se usa un doble pozo con un rozamiento que depende de la energía (no es una pieza de la galería, es de este capítulo): $x'=y$, $y'=x-x^3-yE$, con $E=\tfrac12y^2-\tfrac12x^2+\tfrac14x^4$. En $E=0$ están las dos órbitas homoclínicas $x=\pm\sqrt2\operatorname{sech}t$ de la silla del origen (cap. 5), que forman una figura de ocho. A lo largo del flujo, $E'=-y^2E$: **la energía se acerca a cero por ambos lados**. Una órbita que parte fuera del ocho ($E>0$) tiene $E\downarrow L\ge0$; si fuera $L>0$, el ω-límite estaría en $\{y\equiv0\}$ con $E=L$ y sería invariante, es decir, un equilibrio, pero los equilibrios tienen $E\in\{0,-\tfrac14\}$. Así que $L=0$ y su ω-límite está en el ocho. Como $E=0$ es invariante, una órbita con $E>0$ nunca entra en las lazadas (donde $E<0$) ni toca el ocho; además no tiende a la silla, porque la variedad estable de la silla está contenida en el propio ocho. Cruza $x=0$ con $y=\pm\sqrt{2E}\ne0$, hacia la derecha si $y>0$ y hacia la izquierda si $y<0$, y para volver a cruzar da la vuelta por fuera de una lazada: rodea las dos. Por eso su ω-límite no es una sola lazada y resulta **la figura de ocho completa**, con la silla incluida. Desde dentro de una lazada ($E<0$) la energía sube a cero, la órbita no sale de ella y el ω-límite es **solo esa lazada** (más la silla). En $t=400$ la cola de la órbita desde $(1{,}6;0)$ cubre $x\in[-1{,}4142;1{,}4142]$ y $E<10^{-8}$, cero salvo el error numérico del paso.

*Diagrama: **Tres conjuntos ω-límite.** Un sumidero, un ciclo y la figura de ocho con su silla.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-6))

> **Laboratorio interactivo: El ω-límite: sigue una órbita mucho tiempo y mira qué conjunto termina dibujando**
>
> Elige un sistema, toca el plano para poner el punto inicial y sube el tiempo $T$. El trazo grueso es el último cuarto del recorrido: su «cola», que se parece cada vez más al ω-límite. Prueba el sentido «atrás», que muestra el α-límite o te avisa si la órbita se escapa. Con «figura de ocho», compara una órbita de afuera con una de adentro de la lazada.
>
> Trazo fino: todo el recorrido. Trazo grueso: solo el último cuarto (la «cola»). Sube T y mira qué dibuja la cola. Toca el plano para elegir el punto inicial.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-3

Para una órbita **no acotada** el teorema no promete nada, y el ω-límite puede ser vacío: en $x'=x$ la solución $x=e^t$ se va a infinito sin acumularse. En el plano, el teorema de Poincaré-Bendixson del [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html) dice que un ω-límite compacto sin equilibrios es un ciclo, y que si los tiene es un equilibrio o una cadena de conexiones entre equilibrios, como el ocho. En $\mathbb R^3$ puede ser algo mucho más complejo, el atractor extraño de los [caps. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) y [12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html).

## Atractores y cuencas de atracción

Los ω-límites dicen adónde va **una** órbita. Un **atractor** es un conjunto al que van **todas** las de un entorno.

**Definición 8.11** (atractor). Un conjunto cerrado $A$ es un **atractor** (*attractor*) si cumple: (1) es **invariante**; (2) es **atrayente** (*attracting*): hay un abierto $U\supset A$ tal que $\operatorname{dist}(\varphi_t(\mathbf x),A)\to0$ para todo $\mathbf x\in U$; (3) es **minimal**: ningún subconjunto propio cerrado cumple (1) y (2). La **cuenca de atracción** (*basin of attraction*) de $A$ es

$$
B(A)=\{\mathbf x:\ \operatorname{dist}(\varphi_t(\mathbf x),A)\to0\ \text{cuando}\ t\to\infty\}.\tag{8.6}
$$

(La condición de minimalidad evita que un atractor «arrastre» conjuntos de más. Existen otras definiciones, como la de Milnor de 1985, que piden menos; quedan para «Para investigar».)

Un atractor puede ser de varios tipos, con la dimensión que sube: un punto, un ciclo, un toro (cap. 13) o un conjunto de dimensión fraccionaria (caps. 11 y 12). La palabra «atractor» abarca todos.

*Diagrama: **Cuatro tipos de atractor.** Punto fijo, ciclo límite, toro y atractor extraño (el de Lorenz, proyectado).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-7))

Una condición inicial puede estar en la cuenca de uno de **varios** atractores. Ahí aparece una **frontera** (*boundary*: los puntos pegados a la cuenca y a la vez a su exterior, de modo que cerca de ellos hay órbitas con destinos distintos), que no es un atractor ni un detalle: es lo que decide el destino.

**Teorema 8.12** (la cuenca de un equilibrio asintóticamente estable). La cuenca $B$ de un equilibrio asintóticamente estable es abierta, invariante, conexa, y su frontera es invariante.

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-cuenca).** Sea $B_r$ una bola abierta alrededor del equilibrio contenida en $B$ (existe por definición de asintóticamente estable). *Invariante:* el flujo manda órbitas en órbitas y $\operatorname{dist}\to0$ no cambia al correr el tiempo. *Abierta:* si $\mathbf x\in B$, hay $T$ con $\varphi_T(\mathbf x)\in B_r$; por continuidad de $\varphi_T$ hay un entorno $N$ de $\mathbf x$ con $\varphi_T(N)\subset B_r\subset B$, y por la invariancia $N\subset B$. *Conexa:* cada $\mathbf x\in B$ está unido a $B_r$ por el arco $\{\varphi_t(\mathbf x):0\le t\le T\}$, así que $B$ es la unión de $B_r$ (conexa) con arcos que la tocan. *Frontera:* cada $\varphi_t$ es un homeomorfismo (donde está definido) que manda $B$ en $B$, así que manda también su frontera $\partial B$ en sí misma. $\blacksquare$

∎

**La competencia entre especies.** Con los conejos y las ovejas, el cuadrante tiene dos atractores, $(3,0)$ y $(0,2)$. La silla $(1,1)$ tiene valores propios $-1\pm\sqrt2$ y su variedad estable (el vector $(1;1/\sqrt2)$) es la frontera: a un lado ganan los conejos y al otro las ovejas, y **no hay coexistencia estable**. Desde $(0{,}5;0{,}5)$, $(1{,}5;1)$ y $(0{,}5;0{,}3)$ ganan los conejos; desde $(1;1{,}5)$ y $(0{,}3;0{,}5)$, las ovejas. En la ventana $[0;3{,}5]\times[0;3]$, los conejos ganan desde el $47{,}65\,\%$ de las condiciones iniciales.

*Diagrama: **Las dos cuencas de conejos y ovejas.** Los puntos azules terminan en $(3,0)$ y los naranjas en $(0,2)$; la frontera, con guiones, es la variedad estable de la silla.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-8))

**Observación 8.13** (La galería). **El doble pozo** (entró en el [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html), sin rozamiento): $x'=y$, $y'=x-x^3-by$, con $b=0{,}25$. Con rozamiento deja de tener centros y tiene **dos atractores**.

Con $b=0{,}25$ los puntos $(\pm1,0)$ son focos estables, con valores propios $-0{,}125\pm1{,}408678\,i$, y el origen es una silla con $0{,}882782$ y $-1{,}132782$. Por simetría, cada atractor tiene la mitad de las condiciones iniciales. Pero la frontera no es una recta: es la variedad estable de la silla, y como el rozamiento es débil, esa curva da muchas vueltas antes de salir. Las dos cuencas se enrollan **una dentro de la otra** en espiral. Un punto cerca de la frontera, un poco a un lado o al otro, termina en atractores distintos: el destino es **sensible** a la condición inicial, y esa sensibilidad sin caos es una advertencia.

*Diagrama: **Las cuencas del doble pozo con rozamiento.** Los atractores $A=(-1,0)$ y $B=(1,0)$, la silla del origen y su variedad estable, que forma la frontera.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-9))

> **Laboratorio interactivo: Cuencas de atracción: colorea cada condición inicial según el atractor al que llega**
>
> Elige el sistema y toca el plano para soltar una órbita desde ese punto. Cada color es el destino de los puntos de esa zona, con la letra del atractor. En el doble pozo y en el péndulo, mueve el rozamiento $b$ y suelta el deslizador: el dibujo se recalcula. ¿Qué pasa con la frontera al bajar $b$?
>
> Cada color es un destino; la letra del círculo lo identifica. Toca el plano para soltar una órbita. Al mover b, el dibujo se recalcula cuando sueltas el deslizador.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-4

Con la sensibilidad cerca de la frontera, un cálculo numérico de una cuenca tiene sentido solo con paso y tolerancia pequeños. Si hay forzamiento periódico (péndulo forzado, cap. 12), las fronteras pueden volverse **fractales**: entonces ningún aumento de precisión resuelve de qué lado queda un punto.

### Práctica (en la terminal): Colorear la cuenca de atracción de un sistema con dos atractores

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a integrar una malla de condiciones iniciales y colorear cada una según el atractor al que llega. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `cuencas.py` junto a `dinamica.py` y ejecútalo con `python cuencas.py`. Tarda unos segundos: integra 40 000 condiciones iniciales por sistema con Runge-Kutta de cuarto orden, todas a la vez.

```
"""Cuencas de atracción: se integra una malla de condiciones iniciales y se colorea según el atractor al que llega cada una.

Uso: python cuencas.py   (necesita dinamica.py en la misma carpeta)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt

from dinamica import punto_fijo

sys.stdout.reconfigure(encoding="utf-8")

def doble_pozo(z, b=0.25):
    """Doble pozo con rozamiento; z[0] = x, z[1] = y. Sirve para toda una malla a la vez."""
    return np.array([z[1], z[0] - z[0] ** 3 - b * z[1]])

def conejos_ovejas(z):
    return np.array([z[0] * (3 - z[0] - 2 * z[1]), z[1] * (2 - z[0] - z[1])])

def cuenca(f, xlim, ylim, n, atractores, h=0.1, T=60):
    """Malla n x n de condiciones iniciales, RK4 de todas a la vez; devuelve el índice del atractor más cercano al final."""
    gx, gy = np.meshgrid(np.linspace(*xlim, n), np.linspace(*ylim, n))
    z = np.array([gx.ravel(), gy.ravel()])
    for _ in range(int(T / h)):
        k1 = f(z)
        k2 = f(z + h / 2 * k1)
        k3 = f(z + h / 2 * k2)
        k4 = f(z + h * k3)
        z = z + h / 6 * (k1 + 2 * k2 + 2 * k3 + k4)
    d = np.array([np.hypot(z[0] - a[0], z[1] - a[1]) for a in atractores])
    return d.argmin(axis=0).reshape(n, n), d.min(axis=0).reshape(n, n)

fig, ejes = plt.subplots(1, 2, figsize=(11, 4.6))

# 1. Doble pozo con rozamiento b = 0,25: los dos atractores son (-1, 0) y (1, 0)
for x0 in ([-1.0, 0.0], [1.0, 0.0]):
    p, val = punto_fijo(doble_pozo, [x0[0] + 0.2, 0.1])
    print(f"atractor ({p[0]:.4f}, {p[1]:.4f}), valores propios {val[0]:.4f} y {val[1]:.4f}")
atr = [(-1, 0), (1, 0)]
k, lejos = cuenca(doble_pozo, (-2.5, 2.5), (-2.5, 2.5), 200, atr)
print("doble pozo: llega a A =", f"{100 * (k == 0).mean():.2f} %", "y a B =", f"{100 * (k == 1).mean():.2f} %", "(todos llegaron:", bool((lejos < 0.05).all()), ")")
ejes[0].imshow(k, origin="lower", extent=(-2.5, 2.5, -2.5, 2.5), cmap="coolwarm", alpha=0.6)
for a, nombre in zip(atr, "AB"):
    ejes[0].plot(*a, "ko")
    ejes[0].annotate(nombre, a, textcoords="offset points", xytext=(6, 6))
ejes[0].plot(0, 0, "kx")
ejes[0].set_title("doble pozo, b = 0,25")

# 2. Conejos y ovejas: ganan los conejos en (3, 0) o las ovejas en (0, 2)
atr2 = [(3, 0), (0, 2)]
k2, lejos2 = cuenca(conejos_ovejas, (0, 3.5), (0, 3), 200, atr2)
print("conejos y ovejas: ganan los conejos en", f"{100 * (k2 == 0).mean():.2f} %", "y las ovejas en", f"{100 * (k2 == 1).mean():.2f} %", "(ventana [0; 3,5] x [0; 3])")
for p in ((0.5, 0.5), (1.5, 1.0), (1.0, 1.5)):
    i = int(round(p[1] / 3 * 199)); j = int(round(p[0] / 3.5 * 199))
    print(f"  desde {p}: gana", ["conejos", "ovejas"][k2[i, j]])
ejes[1].imshow(k2, origin="lower", extent=(0, 3.5, 0, 3), cmap="coolwarm", alpha=0.6, aspect="auto")
for a in atr2:
    ejes[1].plot(*a, "ko")
ejes[1].plot(1, 1, "kx")
ejes[1].set_title("conejos y ovejas")
for e in ejes:
    e.set_xlabel("x")
    e.set_ylabel("y")
fig.tight_layout()
plt.savefig("cuencas.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
atractor (-1.0000, -0.0000), valores propios -0.1250+1.4087j y -0.1250-1.4087j
atractor (1.0000, -0.0000), valores propios -0.1250+1.4087j y -0.1250-1.4087j
doble pozo: llega a A = 50.00 % y a B = 50.00 % (todos llegaron: True )
conejos y ovejas: ganan los conejos en 47.65 % y las ovejas en 52.35 % (ventana [0; 3,5] x [0; 3])
  desde (0.5, 0.5): gana conejos
  desde (1.5, 1.0): gana conejos
  desde (1.0, 1.5): gana ovejas
```

**Qué observar:** los valores propios coinciden con los de la teoría ($-0{,}125\pm1{,}4087\,i$) y el reparto del doble pozo es exactamente $50\,\%$ por simetría. En la figura, las franjas del doble pozo se enroscan una dentro de la otra, y la de conejos y ovejas tiene una frontera casi recta que pasa por la silla $(1,1)$. Cambia `b=0.25` por `b=0.1` y compara cuántas veces se enrolla la frontera. Con un rozamiento tan débil la energía tarda más en gastarse: con `T=60` casi ninguna condición inicial llega aún al atractor (el programa lo avisa con `todos llegaron: False`), así que sube también `T=150` en `cuenca`. Tarda unos 15 segundos en esta máquina; con `n=400`, más de un minuto. El programa guarda `cuencas.png`.

## Estimar la cuenca: hasta dónde llega la estabilidad

Saber que un equilibrio es asintóticamente estable no dice **desde dónde** se llega a él. Una función de Lyapunov da una respuesta por dentro.

**Teorema 8.14** (una cuenca probada). Sea $V$ de clase $C^1$, definida positiva, y $c>0$ tal que el conjunto $\Omega_c=\{V\le c\}$ (su componente conexa que contiene al origen) es compacto, está en el dominio de $V$ y $\dot V<0$ en $\Omega_c\setminus\{0\}$. Entonces $\Omega_c$ está contenido en la cuenca del origen.

**Demostración · [Teorema 8.14](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#sd08-estimar).** $\Omega_c$ es positivamente invariante: en el borde, $V=c$ y $V$ no sube, así que una órbita que sale de él no puede pasar a $V>c$. Para $\mathbf x\in\Omega_c$, $V(\varphi_t(\mathbf x))$ decrece a un límite $L$. Si $L>0$, la órbita queda en el compacto $\{L\le V\le c\}\cap\Omega_c$, que no contiene al origen, donde $\dot V\le-\gamma<0$; el argumento de la parte (b) del teorema de Lyapunov lleva a una contradicción. Entonces $L=0$ y $\varphi_t(\mathbf x)\to0$. $\blacksquare$

∎

El mejor nivel es el mayor $c$ para el que se cumple: el **primero** que toca la curva $\{\dot V=0\}$. Se prueba con el sistema de este capítulo que más duele.

**Observación 8.15** (La galería). **Van der Pol invertido en el tiempo** (van der Pol con $\mu=1$, [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html)): $x'=-y$, $y'=x-(1-x^2)y$. Al invertir el tiempo, el origen pasa de repulsor a **foco estable**, y el ciclo límite, de estable a **inestable**.

Con $A=\begin{pmatrix}0&-1\\1&-1\end{pmatrix}$ y $Q=I$, la ecuación de Lyapunov da $P=\begin{pmatrix}1{,}5&-0{,}5\\-0{,}5&1\end{pmatrix}$, es decir $V=1{,}5x^2-xy+y^2$, y a lo largo del flujo no lineal

$$
\dot V=-x^2-y^2-x^3y+2x^2y^2 .\tag{8.7}
$$

Cerca del origen domina $-x^2-y^2$, pero lejos pesan los términos de grado cuatro. El laboratorio dibuja la elipse $V=c$ y marca los puntos de su interior con $\dot V\ge0$. **Sube $c$ hasta que la elipse deje de servir**; la respuesta aparece en la lectura.

> **Laboratorio interactivo: Agranda la cuenca probada: sube el nivel c de V hasta que V̇ deja de ser negativa y compara con la cuenca real**
>
> Mueve $c$ y mira la elipse $V=c$ crecer. Los puntos naranjas son los de su interior donde $\dot V\ge0$. La lectura dice si el teorema permite concluir algo. Toca el plano para probar órbitas: algunas escapan, otras llegan al origen incluso desde fuera de la elipse. Al final, pulsa «Mostrar la cuenca real».
>
> Sube c. La elipse V = c sirve como prueba solo mientras V̇ < 0 en todo su interior (salvo el origen). ¿Hasta dónde llega? Toca el plano para probar órbitas.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-lab-5

El mayor nivel está en $c^*=2{,}304478$. Para hallarlo, sobre el rayo $(x,y)=\rho(\cos a,\operatorname{sen}a)$,

$$
\dot V=-\rho^2+\rho^4\cos^2a\,\operatorname{sen}a\,(2\operatorname{sen}a-\cos a),
$$

que se anula en $\rho^2=1/\big(\cos^2a\operatorname{sen}a(2\operatorname{sen}a-\cos a)\big)$ si el denominador es positivo; en ese punto $V=\rho^2\,V(\cos a,\operatorname{sen}a)$, y $c^*$ es el **mínimo** de ese valor sobre los ángulos. Se alcanza en $a=2{,}421736$, en los puntos $\pm(-0{,}855920;\,0{,}750483)$. Con $c<c^*$ la prueba funciona; con $c$ apenas mayor (lo comprueba el laboratorio entre $2{,}30$ y $2{,}31$) hay puntos con $\dot V>0$ dentro. Y el botón del laboratorio revela quién pone el límite real: el ciclo inestable de van der Pol, que marca el borde de la cuenca del origen.

La cuenca real es **el interior del ciclo límite** (van der Pol, amplitud $2{,}0086$, $|y|\le2{,}6784$), de área $13{,}7222$. La elipse $V<c^*$ tiene área $\pi c^*/\sqrt{\det P}=6{,}4754$: el $47{,}2\,\%$. Es un resultado honesto. La prueba es correcta, pero conservadora, porque $V$ es la mejor cuadrática para el sistema **linealizado**, no la mejor para el no lineal. Una $V$ de grado mayor (se busca con suma de cuadrados, ver «En la práctica») llega más lejos, y nunca más allá del ciclo, que es el borde real.

*Diagrama: **Cuenca probada contra cuenca real.** La elipse $V=2{,}3045$ toca la curva $\dot V=0$ en dos puntos opuestos; el ciclo inestable de guiones es la frontera real.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html#08-diagrama-10))

Un caso extremo es el de $x'=-x+y^2$, $y'=-y$ de la sección 2: la prueba con $V=x^2+y^2$ cubre a lo sumo el disco $\{V<27/4\}$ (radio $\approx2{,}6$), pero ese sistema se resuelve a mano y su cuenca real es el plano entero (ejercicio 7). La estimación puede ser mala; lo que **no** puede ser es falsa.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Para $x'=-x(x^2+y^2)$, $y'=-y(x^2+y^2)$, ¿qué dice la linealización del origen? Prueba con $V=x^2+y^2$ que es asintóticamente estable.

**Pista.** El jacobiano en el origen es la matriz nula. Calcula $\dot V$.

**Solución.** La linealización es $\mathbf x'=0$: todos los valores propios son cero y no decide. Con $V=x^2+y^2$, $\dot V=2x\,x'+2y\,y'=-2(x^2+y^2)^2<0$ fuera del origen, y $V\to\infty$: es globalmente asintóticamente estable (teorema de Lyapunov, parte c).

**Ejercicio 8.2** ★☆☆. Comprueba que $P=\begin{pmatrix}1{,}25&0{,}25\\0{,}25&0{,}25\end{pmatrix}$ resuelve $A^{\mathsf T}P+PA=-I$ para $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$ y que es definida positiva.

**Pista.** Multiplica $A^{\mathsf T}P$ y suma su traspuesta. Para ser definida positiva, mira el $1{,}25$ y el determinante.

**Solución.** $A^{\mathsf T}P=\begin{pmatrix}-0{,}5&-0{,}5\\0{,}5&-0{,}5\end{pmatrix}$ y $PA=(A^{\mathsf T}P)^{\mathsf T}$, así que la suma es $\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$. Es definida positiva porque $1{,}25>0$ y $\det P=1{,}25\cdot0{,}25-0{,}0625=0{,}25>0$.

**Ejercicio 8.3** ★★☆. Para $x'=-x+4y$, $y'=-y$ y $V=x^2+c\,y^2$, demuestra que $V$ es función de Lyapunov estricta si y solo si $c>4$.

**Pista.** Calcula $\dot V$ como forma cuadrática $(x,y)M(x,y)^{\mathsf T}$ y usa el criterio de las formas cuadráticas definidas ([álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html)).

**Solución.** $\dot V=2x(-x+4y)+2cy(-y)=-2x^2+8xy-2cy^2$, con matriz $M=\begin{pmatrix}-2&4\\4&-2c\end{pmatrix}$. Es definida negativa si y solo si $-2<0$ y $\det M=4c-16>0$, es decir, $c>4$. Si $0<c<4$, $\det M<0$ y $\dot V$ toma valores positivos en alguna dirección. Si $c=4$, $\dot V=-2(x-2y)^2\le0$ se anula en toda la recta $x=2y$: $V$ sirve para estabilidad, pero no es estricta.

**Ejercicio 8.4** ★★☆. Para $x'=-2y-x^3$, $y'=x-y^3$ y $V=x^2+c\,y^2$, halla $c$ para que $\dot V$ sea definida negativa y concluye.

**Pista.** Calcula $\dot V$ y elige $c$ para que se cancele el término en $xy$.

**Solución.** $\dot V=2x(-2y-x^3)+2cy(x-y^3)=-2x^4-2c\,y^4+(2c-4)xy$. Con $c=2$ el término mixto desaparece: $\dot V=-2x^4-4y^4<0$ fuera del origen. $V\to\infty$, así que el origen es globalmente asintóticamente estable. Con otro $c$, el término $(2c-4)xy$ domina cerca del origen y cambia de signo.

**Ejercicio 8.5** ★★☆. Para $x'=y$, $y'=-x-y^3$, usa $V=x^2+y^2$ y el principio de LaSalle para probar que el origen es globalmente asintóticamente estable.

**Pista.** $\dot V$ no es negativa estricta. Halla $\{\dot V=0\}$ y el mayor invariante dentro.

**Solución.** $\dot V=2xy+2y(-x-y^3)=-2y^4\le0$, que se anula en el eje $y=0$. Una órbita que se queda en $y=0$ para siempre tiene $y'\equiv0$, pero $y'=-x$, luego $x\equiv0$. El único invariante en $\{\dot V=0\}$ es el origen. Como $V$ es radialmente no acotada, el corolario de Barbashin y Krasovskii da estabilidad asintótica global.

**Ejercicio 8.6** ★☆☆. Da un ejemplo de órbita con $\omega(\mathbf x)=\varnothing$ y explica qué hipótesis del teorema del ω-límite falla.

**Pista.** Una ecuación en la recta, $x'=x$.

**Solución.** En $x'=x$ la solución $x=e^t$ crece sin cota; ninguna subsucesión $e^{t_n}$ converge, así que $\omega=\varnothing$. Falla que la órbita sea **acotada**, hipótesis de la no vacuidad.

**Ejercicio 8.7** ★★★. Resuelve $x'=-x+y^2$, $y'=-y$ y deduce que la cuenca de su origen es todo $\mathbb R^2$. Compara con la región probada con $V=x^2+y^2$ (el disco $\{V<1\}$ de la cota fácil, y la mejor, $\{V<27/4\}$).

**Pista.** Resuelve primero $y$, y luego la ecuación lineal de $x$ con ese $y$.

**Solución.** $y=y_0e^{-t}$. Entonces $x'+x=y_0^2e^{-2t}$, con solución $x=(x_0+y_0^2)e^{-t}-y_0^2e^{-2t}$. Ambas tienden a $0$ para todo dato inicial: la cuenca es $\mathbb R^2$. La prueba con $V=x^2+y^2$ solo garantiza el disco $\{V<27/4\}$, de radio $\approx2{,}598$ (el mínimo de $x^3/(x-1)$, donde $\dot V$ se anula por primera vez, está en $(3/2,\pm3/\sqrt2)$). Una estimación correcta, pero lejos de lo real; el disco unidad $\{V<1\}$ es solo la cota fácil.

**Ejercicio 8.8** ★★☆. Comprueba que el punto $(-0{,}855920;\,0{,}750483)$ cumple $\dot V\approx0$ en el van der Pol invertido y calcula $V$ ahí.

**Pista.** Usa $\dot V=-x^2-y^2-x^3y+2x^2y^2$ y $V=1{,}5x^2-xy+y^2$.

**Solución.** Con $x^2=0{,}732599$, $y^2=0{,}563225$, $x^3y=-0{,}470587$, $2x^2y^2=0{,}825238$: $\dot V=-0{,}732599-0{,}563225+0{,}470587+0{,}825238\approx-5\cdot10^{-7}\approx0$ (redondeo del punto). Y con $-xy=0{,}642353$, $V=1{,}5\cdot0{,}732599+0{,}642353+0{,}563225=2{,}304477$, que es $c^*$ salvo el redondeo.

## Con la IA

### Prompt para la IA: Ponme a prueba con funciones de Lyapunov

```
Dame un sistema plano con un equilibrio dudoso y una candidata $V$. Yo calculo $\dot V$ y digo si prueba estabilidad, estabilidad asintótica o nada, y si hace falta LaSalle. Corrígeme y, si la candidata falla, sugiere cómo cambiarla sin darme la respuesta de golpe.
```

### Prompt para la IA: Revisa mi estimación de la cuenca

```
Te paso un sistema, una función $V$ y un nivel $c$ con el que dije que $\{V\le c\}$ está en la cuenca. Comprueba si $\dot V<0$ en todo el conjunto (no solo en el borde), si el conjunto es compacto y si olvidé el origen. Si hay un error, muéstrame un punto concreto donde falla.
```

## La idea clave

Una función $V$ que no sube a lo largo de las órbitas funciona como una altura: si baja siempre, el equilibrio es estable y atrae; si se queda quieta en una curva, LaSalle pregunta qué puede quedarse allí para siempre. Todo lo que una órbita acotada deja ver en el infinito es su ω-límite, y el conjunto que atrae a todo un entorno es un atractor, con su cuenca. **Una función de Lyapunov prueba la estabilidad sin conocer las soluciones.**

## Pruébate

### Pruébate

- **¿Qué debe cumplir $V$ para el teorema de Lyapunov?**
  Respuesta: Ser $C^1$, definida positiva en un entorno del equilibrio y tener $\dot V\le0$ (estable) o $\dot V<0$ fuera del equilibrio (asintóticamente estable).
- **¿Cómo se calcula $\dot V$ sin resolver la ecuación?**
  Respuesta: Como $\nabla V\cdot\mathbf f$, por la regla de la cadena.
- **¿Qué aporta LaSalle cuando $\dot V$ solo es $\le0$?**
  Respuesta: Que las órbitas tienden al mayor conjunto invariante dentro de $\{\dot V=0\}$.
- **¿Qué propiedades tiene el ω-límite de una órbita acotada?**
  Respuesta: No vacío, compacto, conexo e invariante, y la órbita se le acerca.
- **¿Qué es la cuenca de atracción y qué forma su frontera?**
  Respuesta: Los puntos que terminan en el atractor; si hay sillas, su frontera es la variedad estable de la silla.
- **Si una elipse $V\le c$ prueba estabilidad, ¿es la cuenca real?**
  Respuesta: No: es una parte; la cuenca real puede ser mucho mayor (aquí el $47\,\%$).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Chetaev para probar que un equilibrio es inestable?
   Pista: busca «Chetaev instability theorem».
2. ¿Cómo se construye la función de Lyapunov que garantizan los teoremas inversos (Massera, Kurzweil) a partir de las soluciones, y qué tan regular resulta?
   Pista: busca «converse Lyapunov theorem construction».
3. ¿En qué se diferencian el atractor de Milnor y un conjunto atrayente minimal?
   Pista: busca «Milnor attractor definition».
4. ¿Cómo se buscan funciones de Lyapunov con programación de sumas de cuadrados?
   Pista: busca «sum of squares Lyapunov function region of attraction».
5. ¿Cómo se mide la dimensión de una frontera de cuenca (el exponente de incertidumbre) y qué son las cuencas de Wada, con tres o más atractores?
   Pista: busca «basin boundary uncertainty exponent» y «Wada basins».

## Para saber más

### Para saber más

- [Lyapunov function](https://en.wikipedia.org/wiki/Lyapunov_function) · la definición y los teoremas, en inglés
- [LaSalle's invariance principle](https://en.wikipedia.org/wiki/LaSalle%27s_invariance_principle) · el enunciado y sus consecuencias, en inglés
- [Limit set](https://en.wikipedia.org/wiki/Limit_set) · conjuntos ω-límite y α-límite, en inglés
- [Attractor](https://en.wikipedia.org/wiki/Attractor) · tipos de atractores, en inglés
- [Basin of attraction (Scholarpedia)](http://www.scholarpedia.org/article/Basin_of_attraction) · las cuencas y sus fronteras, en inglés
- [Control-Lyapunov function](https://en.wikipedia.org/wiki/Control-Lyapunov_function) · cómo se usan en control, en inglés
- [SOSTOOLS](https://github.com/oxfordcontrol/SOSTOOLS) · programa para buscar funciones de Lyapunov con sumas de cuadrados
