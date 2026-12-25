---
titulo: "Fractales y atractores extraños: dimensión, Hénon y la herradura de Smale"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Fractales y atractores extraños: dimensión, Hénon y la herradura de Smale

*Cuanto más fina es la regla con que se mide una costa, más larga sale, y los atractores caóticos se parecen a la costa. Este capítulo le pone un número a esa estructura (dimensiones de conteo de cajas, de correlación y de Kaplan-Yorke), construye el conjunto de Cantor, explica el estirar y plegar con un modelo exacto, estudia el mapa de Hénon, demuestra que la herradura de Smale es el desplazamiento de dos símbolos y cierra con Rössler y el péndulo forzado, vistos con una sección de Poincaré.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html.

El material de Matemática está en proceso de curado: puede tener errores.

¿Cuánto mide la costa de Gran Bretaña? Lewis Fry Richardson notó que depende de la regla: con una de 100 km sale una cifra, con una de 10 km una mayor, y la longitud no se estabiliza. En 1967 Benoît Mandelbrot lo explicó con una **dimensión fraccionaria** (*fractional dimension*): con los datos de Richardson, la costa oeste se comporta como una curva de dimensión cercana a $1{,}25$. Una curva lisa tiene dimensión $1$ y una superficie $2$; la costa está en medio, porque a cada aumento muestra bahías dentro de bahías.

Los atractores caóticos tienen el mismo problema. El atractor de Lorenz del [cap. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) tiene volumen cero, pero no es una superficie: son láminas apiladas, y entre cada par hay otras. Para decir «cuánto» ocupa hace falta una dimensión que no sea entera. Este capítulo la define, la mide y explica de dónde sale esa estructura: un atractor que **estira** (por eso hay [caos](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)) y **pliega** (por eso es fractal). El atractor se definió en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html); el exponente de Lyapunov y el desplazamiento, en el [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html).

## El conjunto de Cantor y la autosimilitud

> **Imagínalo así.** Toma una regla de un metro, córtala en tres tramos iguales y tira el del medio. Con cada uno de los dos que quedaron haz lo mismo, y sigue. Después de cien pasos la regla casi no existe como regla: es una nube de trocitos, cada vez más finos, que sin embargo siguen estando todos.

**Definición 12.1** (conjunto de Cantor). Sea $C_0=[0,1]$. Para $n\ge0$, $C_{n+1}$ se obtiene quitando de cada intervalo de $C_n$ su tercio central abierto. Así $C_n$ tiene $2^n$ intervalos cerrados de longitud $3^{-n}$. El **conjunto de Cantor** (*Cantor set*) es $C=\bigcap_{n\ge0}C_n$.

*Diagrama: **Los seis primeros niveles de Cantor.** Del nivel 0 al 5: en cada paso se duplica el número de intervalos y se divide por tres su longitud. Los puntos de la parte izquierda tienen primera cifra $0$ en base 3; los de la derecha, $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-1))

**Proposición 12.2** (el conjunto de Cantor mide cero y no está vacío). $C$ es cerrado, contiene a $0$ y a $1$ y tiene longitud (*Lebesgue measure*) igual a $0$.

**Demostración · [Proposición 12.2](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-medida).** Es cerrado por ser intersección de cerrados. Un extremo de un intervalo de $C_n$ nunca se quita después (solo se quitan tercios centrales abiertos), así que está en todos los $C_m$: $C\ne\emptyset$. En el paso $k$ se quitan $2^{k-1}$ intervalos de longitud $3^{-k}$, y

$$
\sum_{k\ge1}\frac{2^{k-1}}{3^{k}}=\frac13\sum_{k\ge0}\Big(\frac23\Big)^{k}=\frac13\cdot3=1 .
$$

La suma parcial hasta $n$ vale $1-(2/3)^n$, así que $C_n$ tiene longitud $1-\sum_{k\le n}2^{k-1}/3^k=(2/3)^n$, y como $C\subset C_n$, la longitud de $C$ es menor o igual que $(2/3)^n$ para todo $n$: es $0$. $\blacksquare$

∎

**Proposición 12.3** (el conjunto de Cantor no es numerable). Un número está en $C$ si y solo si se puede escribir en base 3 con cifras $0$ y $2$: $x=\sum_{k\ge1}a_k3^{-k}$, $a_k\in\{0,2\}$. Además, la aplicación $s\mapsto x_s=\sum_{k\ge0}2s_k3^{-(k+1)}$ es una biyección de $\Sigma_2$ (las sucesiones de ceros y unos del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)) sobre $C$, y $C$ **no es numerable** (*uncountable*).

**Demostración · [Proposición 12.3](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-ternario).** Por inducción, el intervalo de $C_n$ de cifras $a_1\dots a_n$ es $[\alpha,\alpha+3^{-n}]$ con $\alpha=\sum_{k\le n}a_k3^{-k}$: sus tercios izquierdo y derecho son $[\alpha,\alpha+3^{-(n+1)}]$ (cifra $0$) y $[\alpha+2\cdot3^{-(n+1)},\alpha+3^{-n}]$ (cifra $2$), y el central, que se quita, es el de cifra $1$. Un punto está en $C$ si está en un intervalo de cada nivel; los intervalos encajados fijan una sucesión de cifras $a_k\in\{0,2\}$ y el punto es la suma de la serie. La imagen de cada $s$ está en $C$ por lo mismo.

*Inyectiva.* Si $s\ne t$ y el primer índice distinto es $n$, con $s_n=0$ y $t_n=1$, entonces $x_t-x_s\ge 2\cdot3^{-(n+1)}-\sum_{k>n}2\cdot3^{-(k+1)}=3^{-(n+1)}>0$. *No numerable.* Dada una lista $s^{(1)},s^{(2)},\dots$ de elementos de $\Sigma_2$, la sucesión $t_{j-1}=1-s^{(j)}_{j-1}$ difiere de la $j$-ésima en el lugar $j-1$, así que no está en la lista (argumento diagonal de Cantor). Como $s\mapsto x_s$ es biyección, $C$ tampoco es numerable. $\blacksquare$

∎

Conviven longitud nula y una cantidad no numerable de puntos (la [numerabilidad](https://aaramirez.github.io/mate-analisis-real/02-numerabilidad.html) y la [medida de Lebesgue](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html) tienen su propio curso). Además, ningún intervalo $[a,b]$ con $a<b$ cabe en $C$: si $3^{-n}<b-a$, el intervalo, que es conexo (*connected*, de una sola pieza), no cabe en ninguno de los trozos de longitud $3^{-n}$ de $C_n$.

Ahora la propiedad que da nombre a este mundo. Con $f_0(x)=x/3$ y $f_1(x)=x/3+2/3$,

$$
C=f_0(C)\cup f_1(C) .\tag{12.1}
$$

El conjunto está hecho de **dos copias de sí mismo reducidas a un tercio**: es **autosemejante** (*self-similar*), y el trozo de $C$ dentro de cada intervalo de $C_n$ es una copia de $C$ reducida $3^{-n}$ veces. Es el primer **fractal** (igual en inglés; del latín *fractus*, «quebrado»).

> **Laboratorio interactivo: Cantor: construye el conjunto nivel por nivel y mira cómo cambian la longitud y la dimensión**
>
> Sube el nivel $n$: la longitud total baja como $(2/3)^n$ pero el número de piezas se duplica. Escribe un número entre 0 y 1 y mira si está en $C$ (prueba $1/4$, $1/2$ y $9/10$). Con la lupa, el entorno del número se ve parecido a cualquier escala.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-1

El conjunto de Cantor ya estaba escondido en los sistemas dinámicos. La tienda de pendiente $3$ (la de la galería tiene pendiente $2$) lleva $[0,\frac13]$ y $[\frac23,1]$ sobre $[0,1]$ y manda el tercio central fuera, de modo que los puntos que **nunca** salen forman exactamente $C$. Otra cosa es la **sierra** $x\mapsto3x\bmod1$, que no es la tienda: no dobla, solo corta y reinicia. Si $x_s$ es el punto de [Proposición 12.3](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-ternario), la sierra cumple $3x_s\bmod1=x_{\sigma s}$, con $\sigma$ el desplazamiento del cap. 10, salvo en $s=0111\dots$ y $s=1111\dots$ (los puntos $\tfrac13$ y $1$, que tienen dos escrituras en base 3 y la sierra manda a $0$). Dentro de $C$, entonces, la dinámica es el desplazamiento, que ya sabemos caótico.

## Dimensiones fractales: conteo de cajas y correlación

> **Imagínalo así.** Para saber cuánto «llena» un objeto, cúbrelo con baldosas de lado $\varepsilon$ y cuenta cuántas necesitas. Para un hilo el número crece como $1/\varepsilon$ (al achicar la baldosa a la mitad, el doble); para una mancha, como $1/\varepsilon^2$ (el cuádruple). Para una nube de polvo puede crecer menos que $1/\varepsilon$ y más que una cantidad fija: eso es una dimensión fraccionaria.

**Definición 12.4** (dimensión de conteo de cajas). Sea $A\subset\mathbb R^m$ acotado y $N(\varepsilon)$ el menor número de cubos de lado $\varepsilon$ que lo cubren. La **dimensión de conteo de cajas** (*box-counting dimension*, también dimensión de caja) es

$$
D_0=\lim_{\varepsilon\to0}\frac{\ln N(\varepsilon)}{\ln(1/\varepsilon)},\tag{12.2}
$$

si el límite existe (si no, se usan el límite inferior y el superior). Dicho de otro modo, $N(\varepsilon)\approx\varepsilon^{-D_0}$.

Un segmento tiene $N=1/\varepsilon$ y $D_0=1$; un cuadrado, $D_0=2$; un conjunto finito, $D_0=0$. Contar las celdas de una cuadrícula de lado $\varepsilon$ que tocan al conjunto, en vez del mínimo, cambia $N$ por un factor acotado y no cambia el exponente.

**Proposición 12.5** (la dimensión del conjunto de Cantor). $D_0(C)=\dfrac{\ln2}{\ln3}=0{,}630930$.

**Demostración · [Proposición 12.5](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-dim-cantor).** Entre dos intervalos vecinos de $C_n$ hay un hueco de longitud al menos $3^{-n}$. Sea $3^{-(n+1)}\le\varepsilon<3^{-n}$. *Cota superior:* los $2^{n+1}$ intervalos de $C_{n+1}$ tienen longitud $3^{-(n+1)}\le\varepsilon$ y cubren $C$, así que $N(\varepsilon)\le2^{n+1}$. *Cota inferior:* un intervalo de longitud $\varepsilon<3^{-n}$ no puede tocar a dos trozos de $C_n$ (contendría un hueco entero), y cada uno de los $2^n$ trozos contiene puntos de $C$: $N(\varepsilon)\ge2^n$. Entonces

$$
\frac{n\ln2}{(n+1)\ln3}\le\frac{\ln N(\varepsilon)}{\ln(1/\varepsilon)}\le\frac{(n+1)\ln2}{n\ln3},
$$

y las dos cotas tienden a $\ln2/\ln3$ cuando $\varepsilon\to0$ (es decir, $n\to\infty$). $\blacksquare$

∎

El mismo razonamiento da la regla general: si un conjunto es unión de $N$ copias de sí mismo reducidas por la razón $r$, y las copias apenas se tocan (la **condición del conjunto abierto**, de Moran y de Hutchinson), entonces $D_0=\ln N/\ln(1/r)$. Con ella:

*Diagrama: **Tres fractales autosemejantes.** Cantor ($N=2$, $r=\tfrac13$, $D=0{,}630930$), Koch ($N=4$, $r=\tfrac13$, $D=1{,}261860$) y Sierpiński ($N=3$, $r=\tfrac12$, $D=1{,}584963$), con la recta ($D=1$) y el cuadrado ($D=2$) como referencia.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-2))

La curva de Koch tiene longitud infinita (el nivel $n$ mide $(4/3)^n$), área cero y dimensión $1{,}26$: una costa matemática. La **dimensión de Hausdorff** (*Hausdorff dimension*), que usa coberturas de tamaños distintos, coincide aquí con $D_0$, pero en general no.

**La dimensión de correlación.** Contar cajas pide una cuadrícula y muchísimos puntos. La **dimensión de correlación** (*correlation dimension*), que propusieron Grassberger y Procaccia en 1983, cuenta pares: si $x_1,\dots,x_M$ son puntos de la órbita sobre el atractor, sea

$$
C(\varepsilon)=\lim_{M\to\infty}\frac{\#\{(i,j):i\ne j,\ \lvert x_i-x_j\rvert<\varepsilon\}}{M(M-1)} ,\qquad C(\varepsilon)\approx\varepsilon^{D_2}.\tag{12.3}
$$

$C(\varepsilon)$ es la probabilidad de que dos puntos elegidos al azar de la órbita estén a menos de $\varepsilon$. No necesita cuadrícula, solo distancias.

**Proposición 12.6** (D₂ ≤ D₀). Sea $\mu$ la distribución de los puntos de la órbita y $A$ el conjunto donde viven. Entonces $D_2\le D_0$.

**Demostración · [Proposición 12.6](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-d2d0).** Se cubre $A\subset\mathbb R^m$ con una cuadrícula de celdas de lado $\varepsilon/\sqrt m$, de diámetro $\varepsilon$. Sean $M(\varepsilon)$ las celdas ocupadas y $p_i$ su probabilidad, con $\sum p_i=1$. Dos puntos de la misma celda están a menos de $\varepsilon$, así que

$$
C(\varepsilon)\ge\sum_ip_i^2\ge\frac{(\sum_ip_i)^2}{M(\varepsilon)}=\frac1{M(\varepsilon)},
$$

por la desigualdad de Cauchy-Schwarz. Tomando logaritmos, $\ln C\ge-\ln M$, y al dividir por $\ln\varepsilon<0$ se invierte la desigualdad: $\ln C/\ln\varepsilon\le\ln M/\ln(1/\varepsilon)$. Pasando al límite, $D_2\le D_0$. $\blacksquare$

∎

La igualdad vale si los puntos se reparten parejo; si la órbita pasa mucho más tiempo en unas regiones que en otras, $D_2<D_0$. Hay una familia $D_0\ge D_1\ge D_2\ge\dots$ (la **dimensión de información**, *information dimension*, es $D_1$).

**Medir una dimensión.** Se cuentan cajas de lado $2^{-k}$ para varios $k$, se grafica $\ln N$ contra $\ln(1/\varepsilon)$ y se lee la pendiente de un tramo recto. Con $M$ puntos, $N(\varepsilon)\le M$, así que cuando $\varepsilon$ es tan fino que cada caja tiene un solo punto la curva se aplana y la pendiente medida **baja**.

> **Laboratorio interactivo: Conteo de cajas: cubre una figura con cajas cada vez más pequeñas y lee la dimensión en la pendiente**
>
> Elige una figura y mueve «Cajas de lado $2^{-j}$» para ver las cajas ocupadas. En la gráfica, los puntos son $N$ contra $1/\varepsilon$; la recta verde es el ajuste en el tramo que eliges con «desde» y «hasta». Baja el número de puntos y mira cómo se aplana el final. Con Koch y $C\times C$ la pendiente oscila unas décimas, porque las cajas de lado $2^{-j}$ no encajan con las piezas de $3^{-n}$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-2

Con el atractor de Hénon y cajas de lado $2^{-3}$ a $2^{-10}$, la pendiente sale $1{,}236$ con cuatro millones de puntos y apenas $1{,}02$ con diez mil.

*Diagrama: **El conteo de cajas de Hénon.** $\log_2N$ contra $k$ para cajas de lado $2^{-k}$, con $10^4$, $10^5$ y $4\cdot10^6$ puntos. Los tres coinciden al principio; con pocos puntos la curva se aplana antes. Con cuatro millones la pendiente es $1{,}236$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-3))

*Diagrama: **Estimar la dimensión de un atractor.** Descartar el transitorio, reunir puntos, contar cajas, graficar $\ln N$ contra $\ln(1/\varepsilon)$ y buscar un tramo recto: si no hay, más puntos o menos escalas finas; si hay, su pendiente es $D$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-4))

## Estirar y plegar: el mecanismo del atractor extraño

> **Imagínalo así.** Un pastelero estira la masa al doble de largo, la corta por la mitad y apila una mitad sobre la otra. Si repite el gesto, una gota de colorante termina repartida en capas finísimas, y dos granitos que estaban pegados quedan en capas muy distintas. Así se mezcla la harina, y así se mezcla un atractor caótico.

Un atractor extraño necesita tres cosas. (a) Es **disipativo** (*dissipative*): el volumen se contrae (en Lorenz por $e^{-13{,}67\,t}$), así que el atractor mide cero. (b) Es **sensible**: en alguna dirección dos puntos vecinos se separan, $\lambda_1>0$. (c) Es **acotado**. Una región que se estira pero no puede salirse de su caja tiene que **plegarse** sobre sí misma; repetido, el pliegue da capas dentro de capas, y en la dirección transversal un conjunto de Cantor.

**Definición 12.7** (atractor extraño). Un atractor ([cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html)) es **extraño** (*strange*) si es caótico (su exponente mayor es positivo) y tiene estructura fractal (en general, una dimensión no entera).

**Observación 12.8** (caótico y fractal son cosas distintas). Son independientes. En el espacio de estados $[0,1]$, el atractor de la tienda es todo el intervalo: caótico y nada fractal. Y existen atractores extraños **no caóticos**, con exponentes no positivos (Grebogi, Ott, Pelikan y Yorke, 1984). En los ejemplos de este capítulo van juntas por el estirar y plegar: estirar da la sensibilidad, plegar da las capas.

El modelo más simple de estirar y plegar se resuelve a mano. Es una versión con contracción de la **aplicación del panadero** (*baker's map*).

**Definición 12.9** (el panadero disipativo). Sea $0<a<\tfrac12$. En $[0,1]^2$,

$$
B(x,y)=\begin{cases}(2x,\;a\,y)& x<\tfrac12,\\ (2x-1,\;a\,y+\tfrac12)& x\ge\tfrac12.\end{cases}\tag{12.4}
$$

Estira el cuadrado al doble en $x$, lo achata a $a$ en $y$, lo corta por la mitad y apila la mitad derecha sobre la izquierda, dejando un hueco de altura $\tfrac12-a$.

*Diagrama: **Estirar, cortar y apilar.** Un paso del panadero con $a=0{,}3$ y el resultado tras $1$, $2$ y $3$ pasos: $2$, $4$ y $8$ capas con huecos cada vez más finos.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-5))

**Teorema 12.10** (un atractor con dimensión y exponentes exactos). Con $0<a<\tfrac12$ y $S=[0,1]^2$, se cumple $B^n(S)=[0,1]\times K_n$ con $K_n$ unión de $2^n$ intervalos de longitud $a^n$, y el atractor es $\Lambda=[0,1]\times K$, donde $K=\bigcap K_n$ es un conjunto de Cantor autosemejante. Su dimensión es

$$
D_0=1+\frac{\ln2}{\ln(1/a)},\tag{12.5}
$$

los exponentes de Lyapunov son $\lambda_1=\ln2>0$ y $\lambda_2=\ln a<0$, y vale $D_0=1+\lambda_1/\lvert\lambda_2\rvert$.

**Demostración · [Teorema 12.10](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-baker-dim).** La imagen del cuadrado es $[0,1]\times\big([0,a]\cup[\tfrac12,\tfrac12+a]\big)$, porque cada mitad en $x$ se estira a $[0,1]$ y la altura pasa a $a$. Si $B^n(S)=[0,1]\times K_n$, entonces $B^{n+1}(S)=B(B^n(S))=[0,1]\times(aK_n\cup(aK_n+\tfrac12))$, que es de la misma forma con $2^{n+1}$ intervalos de longitud $a^{n+1}$; son disjuntos porque $K_n\subset[0,1]$ da $aK_n\subset[0,a]$ y $aK_n+\tfrac12\subset[\tfrac12,\tfrac12+a]$, y $a<\tfrac12$. La intersección $\Lambda=\bigcap B^n(S)$ es $[0,1]\times K$ con $K=aK\cup(aK+\tfrac12)$: dos copias de razón $a$ separadas, y por la regla de autosemejanza $D_0(K)=\ln2/\ln(1/a)$. Para el producto con un intervalo, $N_\Lambda(\varepsilon)\approx\varepsilon^{-1}N_K(\varepsilon)$ (hay $1/\varepsilon$ cajas a lo largo de $x$ por cada caja de $K$), de donde [(12.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#eq:sd12-baker-d). El jacobiano es diagonal y constante, $\operatorname{diag}(2,a)$, y los exponentes son los logaritmos de sus entradas. $\blacksquare$

∎

Con $a=0{,}3$ sale $D_0=1+\ln2/\ln(10/3)=1{,}5757$; con $a\to\tfrac12$ las capas se tocan y $D_0\to2$.

**Observación 12.11** (no lo simules con x → 2x mod 1). Con $2x\bmod1$ en punto flotante binario cada paso corre los bits de $x$ y a los $53$ pasos solo queda cero, igual que en la tienda del [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html). Para dibujar el atractor genera $x$ al azar y las alturas $y=\sum_{k\ge0}\epsilon_k\,a^{k}/2$ con $\epsilon_k$ bits al azar.

**La dimensión de Kaplan-Yorke.** Para un atractor cualquiera no hay una fórmula como [(12.5)](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#eq:sd12-baker-d), pero los exponentes sugieren una. Se ordenan $\lambda_1\ge\lambda_2\ge\dots\ge\lambda_n$ y se toma el mayor $j$ con $\lambda_1+\dots+\lambda_j\ge0$. La **dimensión de Kaplan-Yorke** (*Kaplan-Yorke dimension*, abreviada $D_{KY}$) es

$$
D_{KY}=j+\frac{\lambda_1+\dots+\lambda_j}{\lvert\lambda_{j+1}\rvert}.\tag{12.6}
$$

Para el panadero es exacta. Kaplan y Yorke la propusieron en 1979 como conjetura para la dimensión de información $D_1$; se ha demostrado para atractores de superficies (Young, 1982). Para Lorenz, con $0{,}904$, $0$ y $-14{,}571$, da $2+0{,}904/14{,}571=2{,}062$: **el volumen es cero (se contrae) y aun así la dimensión pasa de $2$**: no son lo mismo, porque las láminas del atractor no llenan ninguna región.

## El mapa de Hénon

En 1976 Michel Hénon, astrónomo de Niza, buscó el mapa plano más simple con el mecanismo de la sección del atractor de Lorenz.

**Definición 12.12** (el mapa de Hénon)

$$
H(x,y)=\big(1-a\,x^2+y,\;b\,x\big),\qquad x_{n+1}=1-a\,x_n^2+y_n,\quad y_{n+1}=b\,x_n .\tag{12.7}
$$

**Observación 12.13** (La galería). **El mapa de Hénon** (entra aquí): $x_{n+1}=1-ax_n^2+y_n$, $y_{n+1}=bx_n$, con $a=1{,}4$ y $b=0{,}3$.

Se descompone en tres gestos, uno por cada ingrediente del panadero. Sean $\Phi(x,y)=(x,\;y+1-ax^2)$, $R_b(x,y)=(bx,\;y)$ y $T(x,y)=(y,x)$. Entonces $H=T\circ R_b\circ\Phi$: primero un **pliegue** que dobla el plano como una parábola, después una **contracción** horizontal por $b$ y al final un **intercambio** de ejes.

*Diagrama: **Un paso de Hénon.** Un rectángulo con rejilla, tras el pliegue $\Phi$, la contracción $R_b$ y el intercambio $T$. Cada gesto cambia el área por $1$, $b$ y $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-6))

**Proposición 12.14** (Hénon es invertible y contrae el área). Si $b\ne0$, $H$ es un difeomorfismo (*diffeomorphism*: biyección suave con inversa suave) de $\mathbb R^2$, con inversa $H^{-1}(x',y')=\big(y'/b,\;x'-1+a\,y'^2/b^2\big)$, y $\det DH=-b$ en todo punto. Si $0<b<1$, $H$ multiplica las áreas por $b$ en cada paso. Los exponentes cumplen $\lambda_1+\lambda_2=\ln b$.

**Demostración · [Proposición 12.14](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-henon-inv).** De $y'=bx$ sale $x=y'/b$, y de $x'=1-ax^2+y$ sale $y=x'-1+ax^2$: así queda definida $H^{-1}$, suave si $b\ne0$. El jacobiano es $\begin{pmatrix}-2ax&1\\b&0\end{pmatrix}$, de determinante $-b$ para todo $(x,y)$. El área de la imagen de una región es la integral de $\lvert\det DH\rvert=b$ sobre ella (cambio de variables), es decir, $b$ veces la anterior. Si $\mathbf u_n$ es un vector tangente, el área de un paralelogramo de lados $\mathbf u,\mathbf v$ crece por $\lvert\det DH\rvert$ en cada paso, y su tasa de crecimiento media es $\lambda_1+\lambda_2$; luego $\lambda_1+\lambda_2=\ln\lvert\det DH\rvert=\ln b$. $\blacksquare$

∎

Con $b=0{,}3$, tras diez pasos el área queda multiplicada por $0{,}3^{10}=5{,}9\cdot10^{-6}$: de esa contracción nace un atractor de área cero.

**Proposición 12.15** (los puntos fijos de Hénon). Los puntos fijos cumplen $ax^2+(1-b)x-1=0$ e $y=bx$, y existen si $(1-b)^2+4a>0$. En ellos, los multiplicadores son $\lambda=-ax\pm\sqrt{a^2x^2+b}$.

**Demostración · [Proposición 12.15](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-henon-fijos).** $x=1-ax^2+y$ con $y=bx$ da $ax^2+(1-b)x-1=0$. El polinomio característico de $\begin{pmatrix}-2ax&1\\b&0\end{pmatrix}$ es $\lambda^2+2ax\,\lambda-b=0$. $\blacksquare$

∎

Con $a=1{,}4$ y $b=0{,}3$: $x=0{,}631354$ y $-1{,}131354$. El primero, $(0{,}631354;\,0{,}189406)$, tiene multiplicadores $-1{,}923739$ y $0{,}155946$; el segundo, $(-1{,}131354;\,-0{,}339406)$, $3{,}259822$ y $-0{,}092030$. Los dos son **sillas**: uno de módulo mayor que $1$ y otro menor. El multiplicador negativo $-1{,}92$ significa que la variedad inestable se refleja en cada paso (hay un pliegue), y el producto de los dos multiplicadores es $-b$, como debe.

*Diagrama: **Hénon visto de cerca.** El atractor completo y dos ampliaciones sucesivas; en cada una, cada banda se descompone en otras.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-7))

El atractor numérico es una curva con capas: lisa a lo largo de la banda y Cantor a lo ancho. Se parece a la clausura de la variedad inestable de la silla $(0{,}631;\,0{,}189)$, que se pliega una y otra vez sobre sí misma. Sus números:

- Exponentes $\lambda_1=0{,}419$ y $\lambda_2=-1{,}623$ (suman $\ln0{,}3=-1{,}204$, como dice [Proposición 12.14](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-henon-inv)), así que hay caos.
- Kaplan-Yorke: $D_{KY}=1+0{,}419/1{,}623=1{,}258$.
- Conteo de cajas: la pendiente con cuatro millones de puntos es $1{,}236$ y baja con menos puntos; las estimaciones cuidadosas dan $1{,}261\pm0{,}003$. La de correlación sale cerca de $1{,}2$ ($1{,}21\pm0{,}01$ en el artículo de 1983), un poco menor, como dice [Proposición 12.6](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-d2d0).

> **Laboratorio interactivo: Hénon: itera el mapa y haz zoom en el atractor para ver la estructura que se repite**
>
> Toca o arrastra en el atractor completo para elegir una zona, y sube la ampliación. La órbita sigue iterando y llena la zona de puntos. Prueba $a$ más chico: el atractor se vuelve un ciclo. La lectura da los exponentes y la dimensión de Kaplan-Yorke con los valores de la galería.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-3

Una advertencia de rigor: Benedicks y Carleson **demostraron** (1991) que el atractor es caótico para $b$ chico y un conjunto de valores de $a$ de medida positiva cerca de $2$. Para $a=1{,}4$, $b=0{,}3$ hay evidencia numérica, no demostración.

### Práctica (en la terminal): Estimar la dimensión del atractor de Hénon

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a contar cajas y pares de puntos del atractor de Hénon y compararlos con los exponentes. Si cerraste la terminal, actívalo otra vez:

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `henon.py` y ejecútalo con `python henon.py`. Tarda menos de un minuto.

```
"""Dimensión de conteo de cajas y de correlación del atractor de Hénon, y su exponente de Lyapunov.

Uso: python henon.py   (tarda menos de un minuto)
"""
import sys

import numpy as np
import matplotlib.pyplot as plt
from scipy.spatial import cKDTree

sys.stdout.reconfigure(encoding="utf-8")

a, b = 1.4, 0.3

# 1. Puntos fijos y multiplicadores: x = 1 - a x² + b x  →  a x² + (1 - b) x - 1 = 0
for signo in (1, -1):
    x = (-(1 - b) + signo * np.sqrt((1 - b) ** 2 + 4 * a)) / (2 * a)
    mult = np.linalg.eigvals([[-2 * a * x, 1], [b, 0]]).real
    print(f"punto fijo ({x:.6f}, {b * x:.6f}), multiplicadores {mult[0]:.6f} y {mult[1]:.6f}")

# 2. Cuatro millones de puntos: 4000 órbitas en paralelo, 1000 pasos cada una (se descartan 100).
#    A la vez se sigue un vector tangente en cada una para estimar el exponente mayor.
rng = np.random.default_rng(2026)
X = rng.random(4000) * 0.1
Y = rng.random(4000) * 0.1
u = np.tile([[1.0], [0.0]], (1, 4000))
suma = np.zeros(4000)
nube = []
for i in range(1100):
    j1 = -2 * a * X * u[0] + u[1]
    j2 = b * u[0]
    X, Y = 1 - a * X * X + Y, b * X
    n = np.hypot(j1, j2)
    u = np.array([j1, j2]) / n
    if i >= 100:
        suma += np.log(n)
        nube.append(np.array([X, Y]))
P = np.concatenate(nube, axis=1)
l1 = suma.mean() / 1000
l2 = np.log(b) - l1  # la suma de los exponentes es ln|det| = ln b
print(f"exponentes {l1:.3f} y {l2:.3f}; suma = ln b = {np.log(b):.3f}; Kaplan-Yorke {1 + l1 / abs(l2):.3f}")

# 3. Conteo de cajas de lado 2^-k
def cuenta(P, ks):
    N = []
    for k in ks:
        e = 2.0 ** -k
        ix = np.floor((P[0] + 2) / e).astype(np.int64)
        iy = np.floor((P[1] + 2) / e).astype(np.int64)
        N.append(len(np.unique(ix * 10**7 + iy)))
    return np.array(N)

ks = np.arange(3, 11)
for etiqueta, Q in (("4 millones de puntos", P), ("10 mil puntos", P[:, :10_000])):
    N = cuenta(Q, ks)
    pendiente = np.polyfit(ks * np.log(2), np.log(N), 1)[0]
    print(f"{etiqueta}: N = {N.tolist()}; pendiente {pendiente:.3f}")
N = cuenta(P, ks)

# 4. Dimensión de correlación: fracción de pares de puntos a distancia menor que r
Q = P[:, :40_000].T
arbol = cKDTree(Q)
r = 2.0 ** -np.arange(3, 11)
C = (arbol.count_neighbors(arbol, r) - len(Q)) / (len(Q) * (len(Q) - 1))
sel = (r >= 2.0**-9) & (r <= 2.0**-4)
d2 = np.polyfit(np.log(r[sel]), np.log(C[sel]), 1)[0]
print(f"dimensión de correlación (r entre 2^-9 y 2^-4, 40 mil puntos): {d2:.3f}")

fig, (izq, der) = plt.subplots(1, 2, figsize=(11, 4.2))
izq.plot(P[0, :200_000], P[1, :200_000], ",", color="tab:blue")
izq.set_title("El atractor de Hénon (a = 1,4; b = 0,3)")
izq.set_xlabel("x")
izq.set_ylabel("y")
der.plot(ks * np.log(2), np.log(N), "o-", label="cajas: ln N")
der.plot(np.log(1 / r), np.log(C), "s--", label="correlación: ln C")
der.set_xlabel("ln(1/ε)")
der.legend()
der.set_title("La pendiente es la dimensión")
fig.tight_layout()
plt.savefig("henon.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
punto fijo (0.631354, 0.189406), multiplicadores -1.923739 y 0.155946
punto fijo (-1.131354, -0.339406), multiplicadores 3.259822 y -0.092030
exponentes 0.419 y -1.623; suma = ln b = -1.204; Kaplan-Yorke 1.258
4 millones de puntos: N = [63, 148, 349, 833, 1931, 4558, 10600, 25723]; pendiente 1.236
10 mil puntos: N = [63, 148, 343, 792, 1741, 3432, 5554, 7480]; pendiente 1.018
dimensión de correlación (r entre 2^-9 y 2^-4, 40 mil puntos): 1.202
```

**Qué observar:** con cuatro millones de puntos la pendiente de las cajas es $1{,}236$, un poco menos que $D_{KY}=1{,}258$, y con diez mil cae a $1{,}02$. La dimensión de correlación sale cerca de $1{,}2$, menor que la de cajas, como pide $D_2\le D_0$. El programa guarda `henon.png`.

> **En la práctica.** Con una serie medida (un voltaje, una presión) la dimensión de correlación se estima igual, tras reconstruir el espacio de estados con retardos (Takens, [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)). `nolds` en Python y DynamicalSystems.jl en Julia ya traen estas medidas y los exponentes.

## La herradura de Smale

En 1960, en Río de Janeiro, Stephen Smale estudió una carta de Norman Levinson sobre el oscilador de van der Pol forzado. De ahí sacó un mapa del cuadrado que **estira, pliega y vuelve a colocar** la figura, que publicó en 1967: la **herradura** (*horseshoe*). Es el esqueleto matemático del caos, y se puede demostrar mucho sobre ella.

Para tener cuentas exactas se usa una versión lineal. Sea $S=[0,1]^2$, con $V_0=[0,\tfrac13]\times[0,1]$ y $V_1=[\tfrac23,1]\times[0,1]$ (franjas verticales), y $H_0=[0,1]\times[0,\tfrac13]$ y $H_1=[0,1]\times[\tfrac23,1]$ (franjas horizontales). La **herradura lineal** $f$ está definida solo sobre $V_0\cup V_1$:

$$
f(x,y)=\Big(3x,\ \tfrac y3\Big)\ \text{en }V_0,\qquad f(x,y)=\Big(3-3x,\ 1-\tfrac y3\Big)\ \text{en }V_1 .\tag{12.8}
$$

En $V_0$ estira por $3$ en horizontal y achata por $3$ en vertical; en $V_1$ lo hace con un giro de $180°$. La imagen del cuadrado entero (con el tercio central estirado fuera de $S$) es una U que cruza $S$ en $H_0$ y $H_1$: $f(V_0)=H_0$ y $f(V_1)=H_1$. Los puntos del tercio central **escapan** de $S$.

*Diagrama: **Una herradura.** Izquierda: el cuadrado con $V_0$ y $V_1$. Centro: su imagen, estirada y doblada en U, cuyas patas son $H_0$ y $H_1$. Derecha: los $16$ rectángulos de los puntos que no escapan en dos pasos hacia cada lado.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-8))

> **Laboratorio interactivo: La herradura: estira y pliega un cuadrado varias veces y mira qué puntos no escapan nunca**
>
> Sube los pasos hacia delante y hacia atrás para ver las franjas que sobreviven. Arrastra el punto para leer su itinerario, o escríbelo. Lanza $2000$ puntos y cuenta cuántos sobreviven. Los iterados hacia delante se marcan con números positivos y los de hacia atrás con negativos.
>
> Arrastra el punto de color. Los números marcan sus iterados: positivos hacia delante, negativos hacia atrás. Si escribes un itinerario, el punto se coloca solo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-4

Quedan por definir los puntos que no escapan **nunca**, ni al futuro ni al pasado: $\Lambda=\{p\in S:\ f^k(p)\text{ está definido y en }V_0\cup V_1\text{ para todo }k\in\mathbb Z\}$. Cada $p\in\Lambda$ tiene un **itinerario** (*itinerary*) $s_k\in\{0,1\}$, con $f^k(p)\in V_{s_k}$. Sea $\Sigma_2^{\mathbb Z}$ el conjunto de sucesiones bi-infinitas de ceros y unos, con la distancia $d(s,t)=\sum_{k\in\mathbb Z}\lvert s_k-t_k\rvert/2^{\lvert k\rvert}$, y $\sigma$ el desplazamiento $(\sigma s)_k=s_{k+1}$, que ahora se puede deshacer.

**Lema 12.16** (las franjas del itinerario). Para cada palabra $s_0\dots s_n$, el conjunto $VS(s_0\dots s_n)=\{p:f^k(p)\in V_{s_k},\ 0\le k\le n\}$ es una franja vertical $[\alpha,\alpha+3^{-(n+1)}]\times[0,1]$. Para $s_{-1}\dots s_{-n}$, el conjunto $HS=\{p:\ f^{-k}(p)\text{ existe y está en }V_{s_{-k}},\ 1\le k\le n\}$ es una franja horizontal $[0,1]\times[\beta,\beta+3^{-n}]$. La unión de las franjas verticales de nivel $n$ es $C_{n+1}\times[0,1]$, con $C_{n+1}$ el nivel $n+1$ del [Definición 12.1](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-cantor).

**Demostración · [Lema 12.16](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-franjas).** Por inducción en $n$. Para $n=0$, $VS(s_0)=V_{s_0}$. Supón que $VS(s_1\dots s_n)=[\alpha,\alpha+w]\times[0,1]$ con $w=3^{-n}$. Entonces $VS(s_0\dots s_n)=V_{s_0}\cap f^{-1}\big(VS(s_1\dots s_n)\big)$, y como $f$ lleva $V_{s_0}$ linealmente sobre $H_{s_0}$, que cruza todo el ancho de $S$, la preimagen de la franja vertical es una franja vertical de ancho $w/3$ que sigue cubriendo toda la altura (el giro de $180°$ solo la refleja). Las horizontales son análogas con $f^{-1}$, con los papeles de $x$ e $y$ cambiados. Sea $U_n$ la unión de los anchos de las franjas de nivel $n$. Las ramas inversas de $f$ son $x\mapsto x/3$ y $x\mapsto1-x/3$, así que $U_n=\tfrac13U_{n-1}\cup\big(1-\tfrac13U_{n-1}\big)$, con $U_0=C_1$. Como $C_n$ es simétrico ($1-C_n=C_n$), $1-\tfrac13C_n=\tfrac23+\tfrac13C_n$ y por tanto $U_n=\tfrac13C_n\cup(\tfrac23+\tfrac13C_n)=C_{n+1}$. $\blacksquare$

∎

**Teorema 12.17** (la herradura lineal es el desplazamiento de dos símbolos). La aplicación $\varphi:\Lambda\to\Sigma_2^{\mathbb Z}$ que a cada punto le da su itinerario es un homeomorfismo (*homeomorphism*) y $\varphi\circ f=\sigma\circ\varphi$ sobre $\Lambda$. Además $\Lambda=C\times C$.

**Demostración · [Teorema 12.17](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#sd12-conjugacion).** *Conmuta:* $f^k(f(p))=f^{k+1}(p)$ da $s_k(f(p))=s_{k+1}(p)$. *Inyectiva:* si $p,q$ tienen el mismo itinerario, para cada $n$ están en el rectángulo $VS(s_0\dots s_n)\cap HS(s_{-1}\dots s_{-n})$, de lados $3^{-(n+1)}$ y $3^{-n}$; como los lados tienden a cero, $p=q$. *Sobreyectiva:* dada $s$, los rectángulos $R_n=VS(s_0\dots s_n)\cap HS(s_{-1}\dots s_{-n})$ son no vacíos (una franja vertical y una horizontal de $S$ siempre se cortan), compactos y encajados, y su intersección es un punto $p$ que cumple $f^k(p)\in V_{s_k}$ para todo $k$: $\varphi(p)=s$. *Continua y con inversa continua:* $V_0$ y $V_1$ están a distancia $\tfrac13$. Si $p,q\in\Lambda$ cumplen $\lvert x_p-x_q\rvert<3^{-(n+1)}$ y $\lvert y_p-y_q\rvert<3^{-(n+1)}$, ambos están en la misma $V_i$; $f$ multiplica la diferencia en $x$ por $3$ y la en $y$ la divide por $3$, así que la hipótesis persiste hasta el paso $n$ hacia delante y, con $f^{-1}$, hacia atrás: los itinerarios coinciden en $\lvert k\rvert\le n$, y $d(\varphi p,\varphi q)\le2^{-n+1}$. A la inversa, si $s,t$ coinciden en $\lvert k\rvert\le n$, los puntos están en el mismo rectángulo de lados $3^{-n}$ y $3^{-(n+1)}$. Para $\Lambda=C\times C$: por el lema, los puntos con $f^k(p)\in V_0\cup V_1$ para $0\le k\le n$ son $C_{n+1}\times[0,1]$, y los que lo cumplen hacia atrás son $[0,1]\times C_n$; la intersección sobre todos los $n$ es $C\times C$. $\blacksquare$

∎

Como el desplazamiento de dos símbolos bi-infinito es caótico según Devaney (se prueba como en el [cap. 10](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html)), $f$ restringida a $\Lambda$ también: los puntos periódicos son densos, hay una órbita densa y hay sensibilidad. La conjugación cuenta los puntos periódicos sin buscarlos: hay $2^n$ puntos fijos de $f^n$, uno por cada palabra de $n$ símbolos que se repite. Y como $\Lambda=C\times C$, tiene área cero y dimensión $2\ln2/\ln3=1{,}2619$.

**La herradura no es un atractor:** es un **repulsor** (*repeller*). Sobreviven $n$ pasos hacia delante los puntos de $C_n\times[0,1]$, una fracción $(2/3)^n$ que decae a razón $\ln(3/2)=0{,}405$ por paso. Casi todo punto escapa y el caos de $\Lambda$ es **transitorio** (como en Lorenz entre $\rho=13{,}93$ y $24{,}06$, [cap. 11](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html)). Y es **robusta**: una perturbación pequeña conserva un conjunto invariante conjugado con el desplazamiento. Por el teorema de Smale-Birkhoff (sin demostración), un mapa del plano tiene una herradura (para alguna iterada) cerca de cada punto homoclínico transversal, es decir, donde la variedad estable y la inestable de una silla se cruzan de lado. Con $a=1{,}4$ el atractor no es una herradura (la herradura es un repulsor); lo que conserva de ella es el mecanismo.

## El atractor de Rössler y el péndulo forzado

### El atractor de Rössler

Otto Rössler buscó en 1976 el flujo caótico más simple, con una sola no linealidad.

**Observación 12.18** (La galería). **El atractor de Rössler** (entra aquí): $x'=-y-z$, $y'=x+ay$, $z'=b+z(x-c)$, con $a=b=0{,}2$ y $c=5{,}7$.

La geometría se lee de las ecuaciones. En el plano $(x,y)$ hay un foco inestable (*unstable focus*): la órbita **espirala hacia fuera** (estira). Mientras $x<c$, la ecuación $z'=b+z(x-c)$ mantiene $z$ casi en cero; cuando $x$ pasa de $c$, $z$ crece y levanta la órbita, que cae después sobre el centro del plano (pliega y reinyecta). Sus puntos fijos cumplen $z=-y$, $x=-ay$ y $ay^2+cy+b=0$: el interior es $(0{,}007;\,-0{,}035;\,0{,}035)$, con valores propios $0{,}097\pm0{,}995\,i$ y $-5{,}687$ (un foco inestable en el plano), y el exterior $(5{,}69;\,-28{,}46;\,28{,}46)$, con $\pm5{,}43\,i$ y $0{,}193$.

El divergente del campo es $a+x-c$, casi siempre negativo. Los exponentes son $0{,}071$; $0$; $-5{,}39$. Suman $-5{,}32$, que coincide con la media de $a+x-c$ a lo largo de la órbita ($\langle x\rangle=0{,}18$). Con $j=2$, $D_{KY}=2+0{,}071/5{,}39=2{,}013$: casi una superficie, pero no del todo. El exponente $-5{,}39$ aplasta tanto que, visto de lado, el atractor parece una **hoja con muchos pliegues** y su dinámica se reduce a un mapa unidimensional.

### La sección de Poincaré

Para ver ese mapa se mira la órbita solo cuando cruza una superficie.

**Definición 12.19** (sección de Poincaré y mapa de primer retorno). Sea un flujo en $\mathbb R^n$ y $\Sigma$ una hipersuperficie de dimensión $n-1$ que las órbitas cruzan **transversalmente** (nunca tangentes). La **sección de Poincaré** (*Poincaré section*) es el conjunto de cortes de una órbita con $\Sigma$ en un sentido fijado. El **mapa de primer retorno** (*first-return map*) $P$ lleva cada punto de $\Sigma$ en el siguiente corte de su órbita.

Sirve porque convierte un flujo de dimensión $n$ en un **mapa** de dimensión $n-1$, y conserva lo esencial: un punto fijo de $P$ es una órbita periódica del flujo y su multiplicador es el del ciclo, y un atractor del flujo se corta en un atractor de $P$ con una dimensión menos (si el flujo tiene $D$, la sección tiene $D-1$). En Rössler con $\Sigma=\{y=0,\ x>0\}$, cruzada con $y$ creciente, se corta una vez por vuelta, cada $5{,}9$ unidades de tiempo.

*Diagrama: **Rössler y su retorno.** A la izquierda, la órbita proyectada en el plano $(x,y)$ y la sección $y=0$, $x>0$. A la derecha, el mapa de primer retorno $x_n\mapsto x_{n+1}$: es casi una curva, no monótona, que estira donde sube y pliega donde baja.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-9))

Cuando $c$ crece, la sección pasa de un punto fijo ($c=2{,}5$) a dos ($c=3{,}5$) y a cuatro ($c=4$) por duplicación de período, y con $c=4{,}3$ el corte ya no se repite: es la ruta de Feigenbaum del [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html) dentro de un flujo.

### El péndulo forzado

**Observación 12.20** (La galería). **El péndulo forzado** (entró en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html) como péndulo y aquí se fuerza): $\theta''+0{,}5\,\theta'+\operatorname{sen}\theta=1{,}5\cos(\tfrac23t)$. Su rozamiento ($0{,}5$) es mayor que el del péndulo del cap. 1 ($0{,}2$).

Un péndulo con rozamiento y un impulso periódico de amplitud $F$ no es un sistema autónomo. Con $\varphi=\tfrac23t$, el sistema $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-0{,}5\,\omega+F\cos\varphi$, $\varphi'=\tfrac23$ es un flujo en el espacio $S^1\times\mathbb R\times S^1$. La sección natural es **estroboscópica** (*stroboscopic*): se mira $(\theta\bmod2\pi,\ \omega)$ una vez por período del forzamiento, $T=2\pi/\Omega=3\pi\approx9{,}42$. El mapa de retorno es entonces un mapa del plano (un cilindro), y la sección es la fotografía de un estroboscopio.

El divergente del campo $(\omega,\ -\operatorname{sen}\theta-0{,}5\,\omega+F\cos\varphi,\ \tfrac23)$ es $-0{,}5$, constante: la suma de los tres exponentes es exactamente $-0{,}5$. Con $F=1{,}5$ el exponente mayor es $0{,}112\pm0{,}003$; el segundo es $0$ (la dirección de la órbita) y el tercero $-0{,}612$. Así $D_{KY}=2+0{,}112/0{,}612=2{,}183$, y la sección tiene dimensión $1{,}18$.

> **Laboratorio interactivo: El péndulo forzado y su sección de Poincaré: mueve la amplitud $F$ y mira qué forma toma la nube de puntos de la sección**
>
> Con $F=1{,}5$ la sección es una nube con pliegues y el exponente es $\approx0{,}112$. Mueve $F$ despacio. La lectura cuenta cuántos puntos distintos hay entre los últimos $60$ y estima el exponente. ¿Para qué valores de $F$ la nube se reduce a unos pocos puntos? Cuenta cuántos puntos hay justo antes de que reaparezca la nube.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-lab-5

*Diagrama: **La sección del péndulo y la ruta a su caos.** Izquierda: la sección con $F=1{,}5$, con sus pliegues. Derecha: la velocidad $\omega$ de la sección contra $F$: ramas periódicas, duplicaciones de período, zonas llenas de puntos (caos) y ventanas periódicas dentro de ellas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html#12-diagrama-10))

En el diagrama de la derecha se ve la ruta que ya conocemos: ramas de un punto, que se duplican a $2$ y $4$ antes de caer en la zona caótica, y ventanas periódicas dentro del caos.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Cantor: ¿cuántos intervalos tiene $C_6$, cuánto mide cada uno, cuánta longitud queda y cuánta se ha quitado?

**Pista.** Son $2^n$ intervalos de longitud $3^{-n}$.

**Solución.** $64$ intervalos de longitud $1/729$; quedan $64/729=(2/3)^6=0{,}087791$ y se han quitado $665/729=0{,}912209$.

**Ejercicio 12.2** ★☆☆. Demuestra que $\tfrac14\in C$ escribiéndolo en base 3, y que $\tfrac12\notin C$.

**Pista.** Suma una serie geométrica de cifras $2$ en lugares alternados.

**Solución.** $\sum_{k\ge1}2\cdot9^{-k}=2\cdot\tfrac18=\tfrac14$, es decir, $\tfrac14=0{,}0202\dots_3$: solo cifras $0$ y $2$, y está en $C$. En cambio $\sum_{k\ge1}3^{-k}=\tfrac12$, es decir, $\tfrac12=0{,}111\dots_3$, que está en el tercio central $(\tfrac13,\tfrac23)$ y se quitó en el primer paso.

**Ejercicio 12.3** ★★☆. Se construye un «Cantor» quitando en cada paso el tramo central de longitud $\tfrac12$ del intervalo (quedan dos de razón $\tfrac14$). ¿Qué dimensión tiene? ¿Qué razón $r$ da dimensión $0{,}756471$?

**Pista.** Dos copias de razón $r$: $D=\ln2/\ln(1/r)$.

**Solución.** $D=\ln2/\ln4=\tfrac12$. Para $D=0{,}756471$ hace falta $\ln(1/r)=\ln2/0{,}756471=0{,}916291=\ln2{,}5$, es decir $r=0{,}4$: se quita el quinto central.

**Ejercicio 12.4** ★★☆. Demuestra que $C$ es **perfecto** (*perfect set*): es cerrado y no tiene puntos aislados.

**Pista.** Los extremos de los intervalos de $C_n$ están en $C$.

**Solución.** Es cerrado por la proposición de la medida. Sea $x\in C$ y $n\ge0$: $x$ está en un intervalo de $C_n$ de longitud $3^{-n}$, cuyos dos extremos están en $C$. Alguno de los dos es distinto de $x$ y está a distancia a lo sumo $3^{-n}$. Entonces hay puntos de $C$, distintos de $x$, arbitrariamente cerca: $x$ no es aislado.

**Ejercicio 12.5** ★★☆. Con los exponentes de Rössler $0{,}071$; $0$ y $-5{,}39$, calcula $D_{KY}$ y, sabiendo que la divergencia es $a+x-c$, la media de $x$ en el atractor.

**Pista.** La suma de los exponentes es la media de la divergencia.

**Solución.** $D_{KY}=2+0{,}071/5{,}39=2{,}0132$. Como $\sum\lambda_i=-5{,}319=0{,}2+\langle x\rangle-5{,}7$, sale $\langle x\rangle=0{,}181$.

**Ejercicio 12.6** ★★☆. En el panadero disipativo, halla $a$ para que $D_0=1{,}5$ y explica qué pasa cuando $a\to\tfrac12$ y cuando $a\to0$.

**Pista.** Resuelve $1+\ln2/\ln(1/a)=1{,}5$.

**Solución.** $\ln(1/a)=2\ln2$, así que $a=\tfrac14$. Si $a\to\tfrac12$, las capas se tocan, $K\to[0,1]$ y $D_0\to2$: el atractor llena el cuadrado. Si $a\to0$, $D_0\to1$: las capas se aplastan y el atractor es casi un segmento.

**Ejercicio 12.7** ★★☆. En la herradura lineal, halla los puntos fijos de $f$ y la órbita de período $2$ con itinerario $0101\dots$; cuenta los puntos de período mínimo $3$.

**Pista.** Todo itinerario periódico de período $n$ da un punto fijo de $f^n$. La coordenada $x$ sale del futuro y la $y$ del pasado.

**Solución.** Itinerario $000\dots$: $(0,0)$. Itinerario $111\dots$: $x=1-x/3$ da $x=\tfrac34$ y lo mismo en $y$: $(\tfrac34,\tfrac34)$. Para $0101\dots$ (futuro $s_0=0,s_1=1,\dots$; pasado $s_{-1}=1,s_{-2}=0,\dots$): $x=\tfrac13\big(1-\tfrac x3\big)$, $x=\tfrac3{10}$, e $y=1-\tfrac13\cdot\tfrac y3$, $y=\tfrac9{10}$. Así $f(0{,}3;\,0{,}9)=(0{,}9;\,0{,}3)$ y $f(0{,}9;\,0{,}3)=(0{,}3;\,0{,}9)$. Hay $2^3=8$ puntos fijos de $f^3$, de los cuales $2$ son fijos de $f$: quedan $6$ de período mínimo $3$ (dos órbitas).

**Ejercicio 12.8** ★★★. Un punto al azar de $S$, con distribución uniforme, ¿cuántos pasos hacia delante sobrevive en promedio? Relaciónalo con $\ln(3/2)$.

**Pista.** La probabilidad de sobrevivir al menos $n$ pasos es el área de $C_n\times[0,1]$.

**Solución.** $P(\text{sobrevivir}\ge n)=(2/3)^n$. El número medio de pasos que sobrevive es $\sum_{n\ge1}(2/3)^n=2$. La probabilidad decae como $e^{-\gamma n}$ con $\gamma=\ln(3/2)=0{,}405$: la **tasa de escape**. En el laboratorio, de $2000$ puntos sobreviven aproximadamente $2000\cdot(2/3)^n$ ($395$ con $n=4$), con fluctuaciones de unos $\pm18$.

**Ejercicio 12.9** ★★★. Demuestra que los exponentes del péndulo forzado suman $-0{,}5$, y con $\lambda_1=0{,}112$ halla los otros dos y $D_{KY}$.

**Pista.** La suma de los exponentes es la media de la divergencia del campo. Un exponente de una órbita no fija es $0$.

**Solución.** La divergencia es $0-0{,}5+0=-0{,}5$, constante: $\sum\lambda_i=-0{,}5$. Uno es $0$ (la dirección del flujo), así que $\lambda_3=-0{,}5-0{,}112=-0{,}612$ y $D_{KY}=2+0{,}112/0{,}612=2{,}183$.

## Con la IA

### Prompt para la IA: Ponme a prueba con dimensiones fractales

```
Dame los datos de un conteo de cajas y yo calcularé la dimensión. Después dime dónde hay sesgos: pocos puntos, escalas demasiado finas o cajas mal alineadas.
```

### Prompt para la IA: Revisa mi demostración con la herradura

```
Te paso mi argumento de que un conjunto invariante de un mapa plano es conjugado con el desplazamiento de dos símbolos. Comprueba las franjas, el reparto de expansión y contracción y la continuidad. Señala el primer paso débil.
```

## La idea clave

Un atractor extraño es lo que queda cuando un sistema acotado y disipativo **estira** en una dirección (exponente positivo) y **pliega** para volver a caber (capas dentro de capas, estructura de Cantor). Esa estructura se mide con una dimensión no entera: de conteo de cajas, de correlación o, con los exponentes, de Kaplan-Yorke. La herradura de Smale es el modelo exacto: estirar y plegar equivale al desplazamiento de dos símbolos. **Un atractor extraño estira y pliega: por eso es fractal y por eso es caótico.**

## Pruébate

### Pruébate

- **¿Por qué el conjunto de Cantor mide cero y no es numerable?**
  Respuesta: Se quitan longitudes que suman $1$, pero sus puntos corresponden a las sucesiones de cifras $0$ y $2$, que no son numerables.
- **¿Cuál es la dimensión del conjunto de Cantor y cómo sale?**
  Respuesta: $\ln2/\ln3=0{,}6309$: dos copias a razón $\tfrac13$, o $2^n$ cajas de lado $3^{-n}$.
- **¿Por qué la pendiente del conteo baja con pocos puntos?**
  Respuesta: Con un solo punto por caja, $N$ deja de crecer y la curva se aplana.
- **¿Por qué se cumple $D_2\le D_0$?**
  Respuesta: Los pares dentro de la misma celda dan $C(\varepsilon)\ge1/M(\varepsilon)$ por Cauchy-Schwarz.
- **¿Qué dice $\lambda_1+\lambda_2=\ln b$ de Hénon?**
  Respuesta: Que el área se contrae por $b$ en cada paso: es $\ln\lvert\det DH\rvert$.
- **¿Por qué la herradura no es un atractor?**
  Respuesta: Solo sobrevive una fracción $(2/3)^n$ a $n$ pasos: casi todo punto escapa, y el caos es transitorio.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué conjunto numerable tiene dimensión de caja $1$ y dimensión de Hausdorff $0$?
   Pista: busca «countable set box-counting dimension Hausdorff dimension rationals».
2. ¿Qué es una medida de Sinai-Ruelle-Bowen (SRB) y por qué es la «natural» de un atractor?
   Pista: busca «SRB measure physical measure attractor».
3. ¿Qué es el espectro multifractal $D_q$ y qué dice de cómo se reparte la medida sobre un atractor?
   Pista: busca «multifractal spectrum generalized dimensions D_q».
4. ¿Qué es la entropía topológica y cuánto vale la de la herradura?
   Pista: busca «topological entropy of the Smale horseshoe».
5. ¿Qué es el mapa de Lozi y por qué se ha demostrado que su atractor extraño es caótico, a diferencia del de Hénon?
   Pista: busca «Lozi map strange attractor Misiurewicz proof».

## Para saber más

### Para saber más

- [Hénon, «A two-dimensional mapping with a strange attractor» (1976)](https://projecteuclid.org/journals/communications-in-mathematical-physics/volume-50/issue-1/A-two-dimensional-mapping-with-a-strange-attractor/cmp/1103900150.full) · el artículo original, en inglés
- [Horseshoe map](https://en.wikipedia.org/wiki/Horseshoe_map) · la herradura de Smale, en inglés
- [nolds](https://nolds.readthedocs.io/en/latest/) · medidas de dimensión y exponentes de series de tiempo en Python, en inglés
- [DynamicalSystems.jl](https://juliadynamics.github.io/DynamicalSystems.jl/stable/) · sistemas dinámicos y caos en Julia, en inglés
