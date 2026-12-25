---
titulo: "Caos: sensibilidad a las condiciones iniciales y exponentes de Lyapunov"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Caos: sensibilidad a las condiciones iniciales y exponentes de Lyapunov

*Una regla sin azar, escrita en una línea, puede volverse imposible de predecir. Este capítulo dice con precisión qué es eso: cómo se mide la separación de dos órbitas vecinas con el exponente de Lyapunov, qué pide Devaney para llamar caótico a un sistema, por qué el mapa logístico con r = 4 es la tienda disfrazada, cómo una sucesión de ceros y unos describe sus órbitas y por qué un ciclo de período 3 obliga a que existan ciclos de todos los períodos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html.

El material de Matemática está en proceso de curado: puede tener errores.

En 1961, el meteorólogo Edward Lorenz repitió una simulación del tiempo partiendo de un valor copiado de una impresión: escribió $0{,}506$ donde la máquina guardaba $0{,}506127$. Al principio la nueva corrida calcaba a la anterior; más adelante era otro [pronóstico, sin ningún parecido](https://en.wikipedia.org/wiki/Butterfly_effect). La máquina no fallaba y la regla no tenía azar. El capítulo trata de ese fenómeno: el **caos determinista** (*deterministic chaos*).

Usaremos el mapa logístico $x_{n+1}=f_r(x_n)=r\,x_n(1-x_n)$ del [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html), que con $r$ entre $0$ y $4$ envía $[0,1]$ en $[0,1]$, y la idea de mapa, órbita y punto periódico del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html).

**Observación 10.1** (La galería). **El logístico** $f_r(x)=r\,x(1-x)$ (presentado en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), estudiado en el [cap. 9](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html)) es el ejemplo de todo el capítulo, sobre todo con $r=4$. Más adelante entra **la tienda** $T(y)$ (vuelve en [Lorenz](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) y en [fractales](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html)), conjugada con el logístico de $r=4$ por $h(y)=\operatorname{sen}^2(\pi y/2)$.

## Determinista e impredecible: la sensibilidad a las condiciones iniciales

> **Imagínalo así.** Una máquina de *pinball* obedece las leyes de la mecánica, sin una pizca de azar. Sin embargo, dos lanzamientos que difieren en una fracción de milímetro terminan, tras unos cuantos rebotes, en agujeros distintos: cada rebote contra un botón redondo agranda la diferencia anterior. No es que la bola decida: es que no sabemos, ni podemos saber, dónde está con la precisión necesaria.

**Determinista** (*deterministic*) significa que el estado actual fija todo el futuro. Laplace lo llevó al extremo en su *Ensayo filosófico sobre las probabilidades* (1814): una inteligencia que conociera todas las fuerzas y posiciones en un instante vería [el futuro como el pasado](https://en.wikipedia.org/wiki/Laplace%27s_demon). La trampa está en «todas las posiciones», porque toda medición tiene un error. La pregunta útil no es si el futuro está fijado, sino cuánto cambia si el dato cambia un poco.

**Definición 10.2** (sensibilidad a las condiciones iniciales). Sea $(X,d)$ un espacio métrico y $f:X\to X$. El mapa tiene **sensibilidad a las condiciones iniciales** (*sensitive dependence on initial conditions*) si existe una constante $\delta>0$ tal que para todo $x\in X$ y todo entorno $N$ de $x$ hay un $y\in N$ y un $n\ge0$ con $d(f^n x,f^n y)>\delta$.

Se lee así: por cerca que estés de $x$, hay vecinos que en algún momento se alejan más que $\delta$, y $\delta$ no depende de lo cerca que estabas. No pide que **todos** los vecinos se alejen, ni que se queden lejos.

*Diagrama: **La definición en un dibujo.** A la izquierda, un punto $x$ rodeado de un entorno tan chico como se quiera, con un vecino $y$ dentro. A la derecha, después de $n$ pasos, las imágenes $f^n x$ y $f^n y$ quedan separadas más que la constante $\delta$, que es la misma para todo $x$ y para todo entorno.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-1))

**Ejemplo 10.3** (sensible y aburrido). Con $f(x)=2x$ en $\mathbb R$, $|f^n x-f^n y|=2^n|x-y|$: basta un $y\ne x$ para superar cualquier $\delta$. Hay sensibilidad, y sin embargo nada se revuelve: toda órbita distinta de $0$ se va al infinito. La sensibilidad sola no es caos; hace falta que las órbitas no puedan escapar y se mezclen.

En el logístico con $r=4$ las órbitas no escapan de $[0,1]$. Toma $x_0=0{,}3$ y una copia movida $10^{-10}$, una diez mil millonésima.

*Diagrama: **Dos órbitas que arrancan casi iguales.** Arriba, $x_n$ desde $0{,}3$ (línea continua) y desde $0{,}3+10^{-10}$ (puntos), con $r=4$: durante unas treinta iteraciones son indistinguibles y desde $n=31$ se separan más de $0{,}1$. Abajo, la diferencia $|x_n-y_n|$, que parece nula un buen rato y de golpe salta.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-2))

> **Laboratorio interactivo: Dos órbitas casi iguales: sepáralas por 10⁻¹⁰ y mira cuándo dejan de parecerse**
>
> La segunda órbita arranca en $x_0+10^{-10}$. Mueve el número de pasos o pulsa «Animar»: la gráfica de arriba superpone las dos órbitas y la de abajo, su diferencia. Con $r=4$ y $x_0=0{,}3$ la diferencia supera $0{,}1$ por primera vez en $n=31$. Cambia $x_0$, y después $r$ a $3{,}5$ o $3{,}2$: ¿también allí terminan separándose?
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-1

Con $r=3{,}5$ o $3{,}2$ las dos órbitas siguen juntas para siempre, porque van al mismo ciclo estable. Con $r=4$ no. La misma ecuación, con otro parámetro, pasa de olvidar los errores a amplificarlos, y para decidir cuál es el caso hace falta un número.

## El exponente de Lyapunov y el horizonte de predicción

Antes de definir nada, mide. El **horizonte de predicción** (*prediction horizon*) es el número de pasos durante los cuales un modelo con dato inicial aproximado sigue a la realidad con error menor que una tolerancia. ¿Cuánto más lejos se ve con un instrumento diez veces mejor? Anota tu respuesta antes de tocar el laboratorio.

> **Laboratorio interactivo: Horizonte de predicción: mejora la precisión de la medición y mira cuánto más lejos se predice**
>
> La «realidad» arranca en un número con muchas cifras; el modelo usa la misma regla pero el dato inicial con error $10^{-k}$. El horizonte es el primer paso con error mayor que $0{,}1$, promediado sobre 200 puntos iniciales. Elige $k$, escribe tu apuesta y pulsa «Medir». Mide varios $k$ seguidos y busca la regla. Se calcula con enteros de 160 bits, así que la realidad no sufre redondeo.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-2

Ahora la explicación. Dos órbitas vecinas, $x_0$ y $x_0+\delta_0$, difieren tras un paso en $f(x_0+\delta_0)-f(x_0)\approx f'(x_0)\,\delta_0$. Tras $n$ pasos, por la regla de la cadena,

$$
(f^n)'(x_0)=\prod_{k=0}^{n-1}f'(x_k),\qquad |\delta_n|\approx|\delta_0|\prod_{k=0}^{n-1}|f'(x_k)| .\tag{10.1}
$$

El error se multiplica por un factor distinto en cada paso. El factor **medio** es la media geométrica, y su logaritmo es la media aritmética de los logaritmos.

**Definición 10.4** (exponente de Lyapunov). Sea $f$ un mapa derivable de la recta. El **exponente de Lyapunov** (*Lyapunov exponent*) de la órbita de $x_0$ es, cuando el límite existe,

$$
\lambda(x_0)=\lim_{n\to\infty}\frac1n\sum_{k=0}^{n-1}\ln|f'(x_k)| .\tag{10.2}
$$

Si $f'(x_k)=0$ para algún $k$, se toma $\lambda=-\infty$.

La lectura es $|\delta_n|\approx|\delta_0|\,e^{\lambda n}$ mientras el error sea pequeño. Con $\lambda<0$ los errores se borran; con $\lambda>0$ crecen de forma **exponencial** (*exponential*). Lleva el nombre de Aleksandr Lyapunov, que estudió la estabilidad de soluciones en 1892 ([cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html)).

**Proposición 10.5** (el exponente de un ciclo). Si $f$ es de clase $C^1$ y $x_0,\dots,x_{p-1}$ es un ciclo de período $p$, todas sus órbitas tienen $\lambda=\frac1p\ln|(f^p)'(x_0)|$, es decir, el logaritmo del módulo del multiplicador repartido en los $p$ pasos.

**Demostración · [Proposición 10.5](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-ciclo).** Si el ciclo pasa por un punto con $f'=0$, el multiplicador es $0$ y los dos lados valen $-\infty$. Si no, sea $S=\sum_{k<p}\ln|f'(x_k)|=\ln|(f^p)'(x_0)|$ y $n=qp+s$ con $0\le s<p$. Por la periodicidad, $\sum_{k<n}\ln|f'(x_k)|=qS+R_s$, donde $R_s$ toma solo $p$ valores. Dividiendo por $n$, $qS/n\to S/p$ y $R_s/n\to0$. $\blacksquare$

∎

Así, un ciclo estable ($|(f^p)'|<1$) tiene exponente negativo. En $r=4$ pasa lo contrario: casi toda órbita tiene $\lambda=\ln2=0{,}6931$, como se demuestra al final de la sección de la tienda.

### De vuelta al horizonte

**Proposición 10.6** (horizonte de predicción en la regla que dobla). Sea $T$ un mapa con $|T(y)-T(z)|=2|y-z|$ mientras $y$ y $z$ estén del mismo lado de un **punto de quiebre** (*breakpoint*, donde el mapa cambia de rama: en la tienda, $\tfrac12$). Si las órbitas de $y$ e $y+\delta$ quedan del mismo lado en los primeros $n$ pasos, entonces $|T^n y-T^n(y+\delta)|=2^n\delta$. En particular, el error no pasa de la tolerancia $\Delta$ mientras $n\le\log_2(\Delta/\delta)$.

**Demostración · [Proposición 10.6](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-horizonte).** Inducción: en cada paso la distancia se multiplica por $2$. Y $2^n\delta\le\Delta$ equivale a $n\le\log_2(\Delta/\delta)$. $\blacksquare$

∎

En general, despejando $n$ de $|\delta_0|e^{\lambda n}=\Delta$ sale la estimación

$$
n^*\approx\frac{\ln(\Delta/\delta_0)}{\lambda}.\tag{10.3}
$$

Es lo que mediste: la precisión entra dentro de un **logaritmo**. Medir diez veces mejor no multiplica el horizonte por diez: le **suma** $\ln10/\lambda$ pasos, unos $3{,}32$ con $r=4$, $4{,}64$ con $r=3{,}9$ y $6{,}49$ con $r=3{,}7$. Con $\delta_0=10^{-10}$ y $\Delta=0{,}1$, la estimación con $\lambda=\ln2$ da $29{,}9$ pasos; la órbita desde $0{,}3$ se separa en $31$. Para una sola órbita varía algunos pasos: los factores $|f'(x_k)|$ no son todos iguales.

> **Laboratorio interactivo: Exponente de Lyapunov: barre el parámetro y mira dónde se vuelve positivo**
>
> La curva de arriba es $\lambda(r)$ y la de abajo, el diagrama de órbitas. Mueve $r$ y compara la lectura, calculada con $1\,000\,000$ de iteraciones, con los valores de referencia: $-0{,}2231$ en $r=2{,}8$, $-0{,}9163$ en $3{,}2$, $-0{,}8725$ en $3{,}5$, $0{,}355$ en $3{,}7$, $-0{,}3697$ en $3{,}83$, $0{,}496$ en $3{,}9$ y $0{,}6931$ en $4$. Los picos hacia abajo son órbitas que pasan cerca de $x=\tfrac12$, donde $f'=0$.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-3

*Diagrama: **El exponente y las órbitas.** Arriba, $\lambda(r)$ del logístico entre $2{,}8$ y $4$, con la línea $\lambda=0$; abajo, el diagrama de órbitas en los mismos valores de $r$. Donde las órbitas forman una nube, $\lambda$ es positivo; donde hay un ciclo (incluida la ventana de período 3, cerca de $3{,}83$), negativo; en cada duplicación, $\lambda$ toca cero.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-3))

*Diagrama: **Cómo medir un exponente.** Iterar primero un **transitorio** (*transient*: los primeros pasos, antes de que la órbita se asiente) que se descarta; sumar $\ln|f'(x_k)|$ durante muchos pasos; dividir por la cantidad de pasos; comprobar la estabilidad de la cifra con más pasos y otro punto inicial; decidir: negativo (ciclo o punto estable), cero (frontera, bifurcación) o positivo (candidato a caos).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-4))

En un flujo, $\lambda$ es una tasa por unidad de tiempo. En [Lorenz](https://aaramirez.github.io/mate-sistemas-dinamicos/11-lorenz.html) vale $0{,}906$ con los parámetros clásicos, y la misma estimación da el horizonte $\ln(\Delta/\delta_0)/\lambda$.

### Práctica (en la terminal): Calcular el exponente de Lyapunov del logístico y ponerlo sobre el diagrama de órbitas

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `lyapunov_logistico.py`. Calcula todas las $r$ a la vez con NumPy.

```
"""Exponente de Lyapunov del mapa logístico x -> r x (1 - x) y diagrama de órbitas.

Uso: python lyapunov_logistico.py
"""
import sys

import numpy as np
import matplotlib.pyplot as plt

sys.stdout.reconfigure(encoding="utf-8")

def exponentes(r, x0=0.3, transitorio=1000, pasos=20000):
    """Exponente de cada r: promedio de ln|r(1 - 2x)| a lo largo de la órbita."""
    x = np.full(r.shape, x0)
    for _ in range(transitorio):
        x = r * x * (1 - x)
    suma = np.zeros_like(r)
    for _ in range(pasos):
        x = r * x * (1 - x)
        suma += np.log(np.abs(r * (1 - 2 * x)) + 1e-300)
    return suma / pasos

referencia = np.array([2.8, 3.2, 3.5, 3.7, 3.83, 3.9, 4.0])
for r, lam in zip(referencia, exponentes(referencia, pasos=200000)):
    print(f"r = {r:<5} λ = {lam:+.4f}")
print(f"ln 2       = {np.log(2):+.4f}")

r = np.linspace(2.8, 4.0, 2000)
lam = exponentes(r, pasos=3000)
print(f"fracción de r con λ > 0 entre 3,57 y 4: {np.mean(lam[r > 3.57] > 0):.3f}")

fig, (a, b) = plt.subplots(2, 1, figsize=(9, 7), sharex=True)
a.plot(r, lam, lw=0.7)
a.axhline(0, color="k", lw=0.6)
a.set_ylim(-2, 1)
a.set_ylabel("λ")

x = np.full(r.shape, 0.3)
for n in range(1200):
    x = r * x * (1 - x)
    if n >= 1000:
        b.plot(r, x, ",k", alpha=0.3)
b.set_xlabel("r")
b.set_ylabel("x")
fig.tight_layout()
plt.savefig("lyapunov_logistico.png", dpi=130)
plt.show()
```

2. Ejecútalo.

```
python lyapunov_logistico.py
```

En esta máquina imprimió esto y guardó `lyapunov_logistico.png`:

```
r = 2.8   λ = -0.2231
r = 3.2   λ = -0.9163
r = 3.5   λ = -0.8725
r = 3.7   λ = +0.3548
r = 3.83  λ = -0.3697
r = 3.9   λ = +0.4953
r = 4.0   λ = +0.6931
ln 2       = +0.6931
fracción de r con λ > 0 entre 3,57 y 4: 0.897
```

3. Acerca la vista a la ventana de período 3: cambia `np.linspace(2.8, 4.0, 2000)` por `np.linspace(3.82, 3.87, 2000)`.

**Qué observar:** las zonas con $\lambda<0$ coinciden con los ciclos del diagrama y las de $\lambda>0$, con las nubes; $\lambda$ toca cero en cada duplicación de período. En la ventana de período 3, el exponente baja de golpe a valores negativos aunque alrededor sea positivo. La última cifra de $\lambda$ cambia un poco con el número de pasos: es un promedio, no una fórmula: con $r=3{,}9$ sale $0{,}4953$ y con un millón de pasos, $0{,}496$.

> **En la práctica.** **Pronosticar con muchas órbitas.** Los centros meteorológicos no corren una sola simulación: lanzan un **pronóstico por conjuntos** (*ensemble forecasting*), muchas corridas con datos iniciales ligeramente distintos, y miran cuánto se abren. El Centro Europeo de Predicción a Plazo Medio (ECMWF, *European Centre for Medium-Range Weather Forecasts*) emite [conjuntos desde 1992](https://www.ecmwf.int/en/newsletter/153/meteorology/25-years-ensemble-forecasting-ecmwf), empezando con 33 miembros. Si las corridas siguen juntas, hay confianza; si se abren, el pronóstico se expresa como probabilidad. Bibliotecas como [DynamicalSystems.jl](https://juliadynamics.github.io/DynamicalSystems.jl/dev/) calculan exponentes de Lyapunov de mapas y flujos.

## La definición de caos de Devaney: transitividad, órbitas periódicas densas y sensibilidad

El exponente mide la separación de vecinos. Para hablar de «caos» hacen falta además mezcla y orden escondido. La definición más usada en los cursos es la que popularizó Robert Devaney en su libro *An Introduction to Chaotic Dynamical Systems* (1986; 2.ª edición, 1989).

**Definición 10.7** (transitividad y periódicos densos). Sea $f:X\to X$ continua en un espacio métrico $X$. Es **topológicamente transitivo** (*topologically transitive*) si, para todo par de abiertos no vacíos $U,V$, existe $n\ge0$ con $f^n(U)\cap V\ne\varnothing$. Tiene **puntos periódicos densos** (*dense periodic points*) si todo abierto no vacío contiene un punto periódico.

**Definición 10.8** (caos según Devaney). $f$ es **caótico** (*chaotic*) en $X$ si (1) es transitivo, (2) sus puntos periódicos son densos y (3) tiene sensibilidad a las condiciones iniciales.

Las tres condiciones dicen cosas distintas. La transitividad es **mezcla**: ningún trozo del espacio queda aislado. Los periódicos densos son **orden**: junto a cualquier punto hay una órbita que se repite. La sensibilidad es la **impredecibilidad**.

**Proposición 10.9** (una órbita densa basta para transitividad). Una **órbita densa** (*dense orbit*) es la que pasa tan cerca como se quiera de cada punto del espacio. Si $X$ no tiene puntos aislados y la órbita de algún $z$ es densa, entonces $f$ es transitivo.

**Demostración · [Proposición 10.9](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-orbitadensa).** Sean $U,V$ abiertos no vacíos. Hay $m$ con $f^m z\in U$. Como no hay puntos aislados, $V$ menos el conjunto finito $\{z,f z,\dots,f^m z\}$ sigue siendo un abierto no vacío, y la órbita lo visita: existe $k>m$ con $f^k z\in V$. Entonces $f^{k-m}(f^m z)=f^k z\in V$, es decir $f^{k-m}(U)\cap V\ne\varnothing$. $\blacksquare$

∎

**Ejemplo 10.10** (transitividad sin caos). La **rotación irracional** del círculo, $\theta\mapsto\theta+\alpha$ con $\alpha/2\pi$ irracional, tiene todas las órbitas densas, así que es transitiva. Pero no hay ningún punto periódico y conserva las distancias: dos puntos a distancia $\eta$ siguen a distancia $\eta$. No es caótica.

La sorpresa de la definición es que la tercera condición sobra.

**Teorema 10.11** (Banks, Brooks, Cairns, Davis y Stacey). Sea $X$ un espacio métrico infinito y $f:X\to X$ continua. Si $f$ es transitivo y sus puntos periódicos son densos, entonces tiene sensibilidad a las condiciones iniciales.

El resultado apareció en *American Mathematical Monthly* en 1992 («On Devaney's definition of chaos», 99, 332-334).

**Demostración · [Teorema 10.11](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-banks).** *Idea:* acercar a $x$ un punto periódico $p$ y un punto $z$ que, más tarde, va a visitar una órbita periódica $q$ que está lejos de $x$. Cuando $z$ llega allí y $p$ ha vuelto a su sitio, están separados.

*Paso 1: hay una distancia universal.* Como $X$ es infinito y los periódicos son densos, hay infinitos puntos periódicos, así que hay al menos dos órbitas periódicas distintas $O_1,O_2$. Como son finitas y disjuntas, $\delta_0=\min\{d(a,b):a\in O_1,b\in O_2\}>0$. Por la desigualdad triangular, ningún $x$ puede estar a menos de $\delta_0/2$ de las dos: para todo $x$ hay una órbita periódica cuya distancia a $x$ es al menos $\delta_0/2$. Sea $\delta=\delta_0/8$.

*Paso 2: los puntos.* Sea $x\in X$, $N$ un entorno de $x$ y $U=N\cap B(x,\delta)$. Toma $p\in U$ periódico, de período $n$, y $q$ periódico con $d(f^i q,x)\ge4\delta$ para todo $i$. El conjunto

$$
V=\bigcap_{i=0}^{n}f^{-i}\big(B(f^i q,\delta)\big)
$$

es abierto (por continuidad) y contiene a $q$: son los puntos que siguen a $q$ con error menor que $\delta$ durante $n$ pasos. Por transitividad hay $z\in U$ y $k\ge0$ con $f^k z\in V$.

*Paso 3: igualar los relojes.* Sea $j=\lfloor k/n\rfloor+1$, de modo que $1\le nj-k\le n$. Entonces $f^{nj}z=f^{nj-k}(f^k z)\in f^{nj-k}(V)\subseteq B(f^{nj-k}q,\delta)$. Además $f^{nj}p=p$.

*Paso 4: separación.* Con $w=f^{nj-k}q$, que está a distancia $\ge4\delta$ de $x$,

$$
d(f^{nj}p,f^{nj}z)=d(p,f^{nj}z)\ge d(x,w)-d(w,f^{nj}z)-d(p,x)>4\delta-\delta-\delta=2\delta.
$$

Por la desigualdad triangular, al menos uno de $d(f^{nj}x,f^{nj}p)$ o $d(f^{nj}x,f^{nj}z)$ es mayor que $\delta$. Tanto $p$ como $z$ están en $N$. Como $\delta$ no depende de $x$ ni de $N$, hay sensibilidad. $\blacksquare$

∎

*Diagrama: **La demostración de Banks y otros.** Cuatro pasos en vertical: dos órbitas periódicas lejanas dan una distancia $8\delta$; en el entorno de $x$ se eligen $p$ periódico y $z$ que visita el entorno de $q$; se espera el instante $nj$ en que $p$ ha vuelto y $z$ está cerca de la órbita de $q$; entonces $f^{nj}p$ y $f^{nj}z$ distan más de $2\delta$, así que uno de los dos está a más de $\delta$ de $f^{nj}x$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-5))

Para **probar** caos basta con las otras dos.

## El mapa de la tienda y la conjugación topológica

El mapa de la tienda es un primo del logístico que se calcula a mano.

**Definición 10.12** (mapa de la tienda). El **mapa de la tienda** (*tent map*) es $T:[0,1]\to[0,1]$ con $T(y)=2y$ si $y\le\tfrac12$ y $T(y)=2-2y$ si $y>\tfrac12$.

Estira el intervalo al doble y lo dobla sobre sí mismo. Con pendiente $\pm2$ en todo punto salvo $\tfrac12$, cada paso duplica los errores.

**Definición 10.13** (conjugación topológica). Dos mapas $f:X\to X$ y $g:Y\to Y$ son **topológicamente conjugados** (*topologically conjugate*) si hay un **homeomorfismo** (*homeomorphism*: biyección continua con inversa continua; [Topología](https://aaramirez.github.io/mate-topologia/04-espacios-topologicos.html)) $h:X\to Y$ con $h\circ f=g\circ h$.

Si se cumple $h\circ f=g\circ h$, entonces $h\circ f^n=g^n\circ h$: $h$ traduce órbitas de $f$ en órbitas de $g$, punto a punto, y los dos mapas son el mismo sistema con otras coordenadas.

**Proposición 10.14** (lo que conserva una conjugación). Si $h$ conjuga $f$ con $g$, entonces (a) $h$ lleva puntos periódicos de período $p$ a puntos de período $p$; (b) $f$ es transitivo si y solo si lo es $g$; (c) los periódicos de $f$ son densos si y solo si lo son los de $g$; (d) si además $X$ e $Y$ son compactos, $f$ es sensible si y solo si lo es $g$. En consecuencia, en compactos, el caos de Devaney es invariante por conjugación.

**Demostración · [Proposición 10.14](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-preserva).** (a) $g^p(hx)=h(f^p x)$, que es $hx$ si y solo si $f^p x=x$ por ser $h$ inyectiva. (b) Si $U,V$ son abiertos no vacíos de $Y$, $h^{-1}U$ y $h^{-1}V$ lo son de $X$; si $f^n(h^{-1}U)$ corta a $h^{-1}V$, aplicando $h$ queda que $g^n(U)$ corta a $V$. (c) $h$ es un homeomorfismo y lleva conjuntos densos a densos, y periódicos a periódicos. El recíproco de (b) y (c) es lo mismo con $h^{-1}$. (d) Sea $g$ sensible con constante $\delta$. Como $h$ es uniformemente continua en el compacto $X$, hay $\eta>0$ tal que $d(a,b)<\eta$ implica $d(ha,hb)<\delta$. Dado $x$ y un entorno $N$, $h(N)$ es entorno de $hx$: hay $y\in N$ y $n$ con $d(g^n hx,g^n hy)>\delta$, es decir $d(h f^n x,h f^n y)>\delta$, así que $d(f^n x,f^n y)\ge\eta$. Luego $f$ es sensible con constante $\eta/2$. $\blacksquare$

∎

**Teorema 10.15** (la tienda es el logístico de r = 4). La función $h(y)=\operatorname{sen}^2(\pi y/2)$ es un homeomorfismo de $[0,1]$ y $f_4\circ h=h\circ T$, con $f_4(x)=4x(1-x)$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-conj).** $h$ es continua, estrictamente creciente en $[0,1]$, con $h(0)=0$ y $h(1)=1$; es una biyección continua de un compacto, así que es un homeomorfismo. Con $s=\operatorname{sen}(\pi y/2)$ y $c=\cos(\pi y/2)$,

$$
f_4(h(y))=4s^2(1-s^2)=(2sc)^2=\operatorname{sen}^2(\pi y).\tag{10.4}
$$

Por otro lado, si $y\le\tfrac12$, $h(T y)=\operatorname{sen}^2(\pi y)$; y si $y>\tfrac12$, $h(Ty)=\operatorname{sen}^2(\pi-\pi y)=\operatorname{sen}^2(\pi y)$. Coinciden en los dos casos. $\blacksquare$

∎

*Diagrama: **La conjugación.** Arriba, un cuadrado conmutativo: ir por $T$ y después por $h$ da lo mismo que ir por $h$ y después por $f_4$. Abajo, las tres gráficas en $[0,1]$: la tienda $T$, la parábola $f_4$ y la curva creciente $h(y)=\operatorname{sen}^2(\pi y/2)$, que traduce un eje en el otro.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-6))

> **Laboratorio interactivo: La tienda y el logístico: mira cómo la conjugación transforma una órbita en la otra**
>
> A la izquierda la telaraña de la tienda, a la derecha la del logístico; abajo, $x_n$ calculado directamente y $h(y_n)$. Mueve $y_0$ y $n$. Con «punto flotante» (*floating point*, la forma en que la computadora guarda un decimal con una cantidad fija de bits) y $y_0=0{,}3$, sube $n$ más allá de 50 y mira qué le pasa a la tienda. Cambia a «fracciones exactas» y a «pendiente 1,9999».
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-4

### Una trampa para la computadora

Con $y_0=0{,}3$ y aritmética de punto flotante, la tienda llega a **cero en el paso 55** y se queda allí. No es un error de redondeo: es lo contrario. Los números de la computadora son fracciones con denominador potencia de $2$ (binarios), y en ellas la tienda hace las cuentas sin redondear.

**Proposición 10.16** (las fracciones binarias mueren en cero). Si $y=k/2^m\in(0,1)$ con $k$ impar y $m\ge1$, entonces $T^{m}(y)=1$ y $T^{m+1}(y)=0$.

**Demostración · [Proposición 10.16](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-diadico).** Inducción en $m$. Si $m=1$, $y=\tfrac12$, $T(y)=1$ y $T^2(y)=0$. Si $m\ge2$, $T(y)$ es $k/2^{m-1}$ o $(2^m-k)/2^{m-1}$, según el lado; en los dos casos el numerador es impar, y $T(y)\in(0,1)$. Se aplica la hipótesis a $T(y)$. $\blacksquare$

∎

Un número de doble precisión cercano a $0{,}3$ tiene $m=54$, así que llega a $0$ en el paso $55$. Cada iteración «corre» un bit y tira uno; cuando no quedan bits, no queda órbita. Lo mismo pasa con la mayoría de los números entre $0$ y $1$. Las salidas son tres: usar pendiente $1{,}9999$, que mezcla los bits; usar fracciones exactas (con [`fractions.Fraction`](https://docs.python.org/3/library/fractions.html), aunque toda fracción acaba en un ciclo: $3/10\to3/5\to4/5\to2/5\to4/5$); o iterar el logístico, que redondea a cada paso, y traducir con $h$. Los tres caminos dan órbitas distintas.

*Diagrama: **El colapso de la tienda.** La órbita de $0{,}3$: con punto flotante (línea continua) se comporta un tiempo y luego cae a cero en el paso $55$; con aritmética exacta se queda oscilando entre $4/5$ y $2/5$; con pendiente $1{,}9999$ sigue moviéndose sin parar.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-7))

Entonces, ¿qué valen las órbitas calculadas? Una órbita caótica calculada no es la verdadera a partir de unas decenas de pasos; pero en la tienda hay un consuelo demostrable.

**Proposición 10.17** (sombreado en la tienda). Sea $(y_k)_{k=0}^{N}$ una **seudo-órbita** (*pseudo-orbit*): $|T(y_k)-y_{k+1}|\le\varepsilon$. Existe una órbita **verdadera** $z_k=T^k z_0$ con $|z_k-y_k|\le\varepsilon$ para todo $k\le N$.

**Demostración · [Proposición 10.17](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-sombra).** $T$ tiene dos inversas, $g_0(u)=u/2$ y $g_1(u)=1-u/2$, que acortan las distancias a la mitad. Sea $g_{(k)}$ la de la mitad donde está $y_k$, de modo que $g_{(k)}(T y_k)=y_k$. Define $z_N=y_N$ y $z_k=g_{(k)}(z_{k+1})$ hacia atrás: entonces $T z_k=z_{k+1}$. Con $e_k=|z_k-y_k|$,

$$
e_k=|g_{(k)}(z_{k+1})-g_{(k)}(Ty_k)|=\tfrac12|z_{k+1}-Ty_k|\le\tfrac12\big(e_{k+1}+\varepsilon\big).
$$

Como $e_N=0$, por inducción hacia atrás $e_k\le\varepsilon$. $\blacksquare$

∎

Es el **sombreado** (*shadowing*): la órbita calculada es «la sombra» de una órbita verdadera con **otro** punto inicial. No predice el futuro de *tu* dato, pero describe bien su comportamiento estadístico. El [lema de sombreado](https://en.wikipedia.org/wiki/Shadowing_lemma) lo extiende a sistemas hiperbólicos.

### La tienda es caótica, y el logístico también

**Teorema 10.18** (caos en la tienda y en el logístico). $T$ es caótico según Devaney en $[0,1]$, y por tanto $f_4$ también.

**Demostración · [Teorema 10.18](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-tiendacaos).** Para cada $n$, $T^n$ lleva cada intervalo **diádico** (*dyadic*, de extremos $j/2^n$) $J=[j/2^n,(j+1)/2^n]$ linealmente sobre todo $[0,1]$ (inducción: $T$ lleva un diádico de nivel $n$ sobre uno de nivel $n-1$). Todo abierto no vacío $U$ contiene un $J$ para $n$ grande. *Transitividad:* $T^n(U)\supseteq T^n(J)=[0,1]$, que corta a cualquier $V$. *Periódicos densos:* la función $T^n(y)-y$ cambia de signo en $J$ (o se anula en un extremo), porque $T^n(J)=[0,1]\supseteq J$; por el [valor intermedio](https://aaramirez.github.io/mate-analisis-real/05-continuidad.html) hay un punto fijo de $T^n$ en $J$. *Sensibilidad:* se sigue del [Teorema 10.11](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-banks), o directamente: $T^n(J)=[0,1]$, así que hay dos puntos de $J$ cuyas imágenes distan $1$. Por el [Teorema 10.15](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-conj) y la [Proposición 10.14](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-preserva), $f_4$ hereda las tres propiedades. $\blacksquare$

∎

**Teorema 10.19** (el exponente del logístico con r = 4). Para casi todo $x_0\in[0,1]$ (salvo un conjunto de medida cero) el exponente de Lyapunov de $f_4$ es $\ln2$.

**Demostración · [Teorema 10.19](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-ln2).** Sea $x_0=h(y_0)$. De $f_4^n\circ h=h\circ T^n$ y la regla de la cadena, si $y_0$ no es un número diádico (un conjunto numerable, de medida cero),

$$
|(f_4^n)'(x_0)|=\frac{h'(y_n)}{h'(y_0)}\,2^n,\qquad h'(y)=\tfrac\pi2\operatorname{sen}(\pi y),
$$

de modo que $\frac1n\ln|(f_4^n)'(x_0)|=\ln2+\frac1n\ln\operatorname{sen}(\pi y_n)-\frac1n\ln\operatorname{sen}(\pi y_0)$. Falta ver que $\frac1n\ln\operatorname{sen}(\pi y_n)\to0$. La tienda conserva la [medida de Lebesgue](https://aaramirez.github.io/medida/04-medida-de-lebesgue.html) (la preimagen de un intervalo son dos intervalos de la mitad de longitud), así que $\{y_0:\operatorname{sen}(\pi y_n)<e^{-\varepsilon n}\}$ mide lo mismo que $\{y:\operatorname{sen}(\pi y)<e^{-\varepsilon n}\}$. Como $\operatorname{sen}(\pi y)\ge2\min(y,1-y)$, ese conjunto mide a lo sumo $e^{-\varepsilon n}$. La suma sobre $n$ converge, y por el lema de Borel-Cantelli casi todo $y_0$ cumple $\operatorname{sen}(\pi y_n)\ge e^{-\varepsilon n}$ desde cierto $n$. Como vale para todo $\varepsilon>0$ (basta $\varepsilon=1/m$), el término tiende a $0$. $\blacksquare$

∎

«Casi todo» importa: el punto fijo $0$ tiene $\lambda=\ln|f_4'(0)|=\ln4$, y una órbita que pase exactamente por $x=\tfrac12$ tiene $\lambda=-\infty$. Los ciclos distintos de $0$ dan exactamente $\ln2$: el de período 2, $(5\pm\sqrt5)/8$, tiene multiplicador $-4$, y $\tfrac12\ln4=\ln2$.

## Dinámica simbólica: el desplazamiento

Para entender una órbita caótica de la tienda basta anotar, en cada paso, en qué mitad está: $0$ si $y\le\tfrac12$ y $1$ si no. Ese registro es el **itinerario** (*itinerary*). La **dinámica simbólica** (*symbolic dynamics*) estudia esas sucesiones.

**Definición 10.20** (el desplazamiento). $\Sigma_2$ es el conjunto de sucesiones $s=(s_0,s_1,s_2,\dots)$ de ceros y unos, con la distancia $d(s,t)=\sum_{i\ge0}|s_i-t_i|/2^i$. El **desplazamiento** (*shift*) $\sigma:\Sigma_2\to\Sigma_2$ borra el primer símbolo: $\sigma(s_0,s_1,s_2,\dots)=(s_1,s_2,\dots)$.

**Lema 10.21** (cerca significa que empiezan igual). Si $s_i=t_i$ para $i\le n$, entonces $d(s,t)\le 2^{-n}$. Si $d(s,t)<2^{-n}$, entonces $s_i=t_i$ para $i\le n$.

**Demostración · [Lema 10.21](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-cerca).** Lo primero es $\sum_{i>n}2^{-i}=2^{-n}$. Para lo segundo, si $s_i\ne t_i$ con $i\le n$, ya ese término vale $2^{-i}\ge2^{-n}$. $\blacksquare$

∎

**Teorema 10.22** (el desplazamiento es caótico según Devaney). $\sigma$ es continuo y caótico en $\Sigma_2$.

**Demostración · [Teorema 10.22](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-shiftcaos).** *Continuo:* si $d(s,t)<2^{-(n+1)}$ coinciden hasta $n+1$, y $\sigma s,\sigma t$ hasta $n$. *Periódicos densos:* dado $s$ y $n$, la sucesión que repite el bloque $s_0\dots s_n$ es periódica y coincide con $s$ hasta $n$, así que dista de $s$ a lo sumo $2^{-n}$. *Transitividad:* sea $w$ la sucesión que escribe todas las palabras finitas una tras otra, $0\,1\,00\,01\,10\,11\,000\,001\dots$ Dado $s$ y $n$, la palabra $s_0\dots s_n$ aparece en $w$ en alguna posición $m$, y $\sigma^m w$ coincide con $s$ hasta $n$: la órbita de $w$ es densa, y $\Sigma_2$ no tiene puntos aislados (se aplica la [Proposición 10.9](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-orbitadensa)). *Sensibilidad:* con $\delta=\tfrac12$. Dado $s$ y $n$, toma $t$ que coincide con $s$ hasta $n$ y difiere en el índice $n+1$; entonces $\sigma^{n+1}s$ y $\sigma^{n+1}t$ difieren en el primer símbolo y distan al menos $1>\delta$. $\blacksquare$

∎

La sensibilidad aquí es transparente: conocer $n$ símbolos no dice nada del $n+1$.

*Diagrama: **El árbol de itinerarios.** Cuatro niveles de la tienda. Los dos colores alternan solo para distinguir intervalos vecinos: no significan nada más. El nivel 1 divide $[0,1]$ en dos mitades, $0$ y $1$; en cada nivel siguiente cada intervalo se parte en dos y la palabra gana una letra, en el orden reflejado: $00$, $01$, $11$, $10$. El intervalo de una palabra de $n$ letras mide $2^{-n}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-8))

**Teorema 10.23** (la tienda es un desplazamiento pegado). Existe una función continua y sobreyectiva $\pi:\Sigma_2\to[0,1]$ con $\pi\circ\sigma=T\circ\pi$, donde $\pi(s)$ es el único punto $y$ con $T^k y\in I_{s_k}$ para todo $k$, con $I_0=[0,\tfrac12]$ e $I_1=[\tfrac12,1]$.

**Demostración · [Teorema 10.23](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-semi).** Sea $J(s_0\dots s_n)=\{y:T^k y\in I_{s_k},\,k\le n\}$. Se cumple $J(s_0\dots s_n)=I_{s_0}\cap T^{-1}\big(J(s_1\dots s_n)\big)$. Como $T$ lleva $I_{s_0}$ linealmente sobre $[0,1]$ con pendiente $\pm2$, por inducción es un intervalo cerrado de longitud $2^{-(n+1)}$. Están encajados, así que su intersección es un único punto: ese es $\pi(s)$. *Continua:* si $s,t$ coinciden hasta $n$, $\pi(s),\pi(t)$ están en el mismo intervalo de longitud $2^{-(n+1)}$. *Sobreyectiva:* dado $y$, elige $s_k$ con $T^k y\in I_{s_k}$; entonces $\pi(s)=y$. *Conmuta:* $T^k(T\pi s)=T^{k+1}\pi s\in I_{s_{k+1}}=I_{(\sigma s)_k}$, así que $T\pi s=\pi\sigma s$. $\blacksquare$

∎

No es una conjugación: $\pi$ no es inyectiva. El punto $\tfrac12$ tiene dos itinerarios, $0\,1\,0\,0\,0\dots$ y $1\,1\,0\,0\,0\dots$, porque $\tfrac12$ es frontera. Una función así se llama **semiconjugación** (*semiconjugacy*). Aun así transfiere la mezcla y el orden: la imagen de una órbita densa es densa, la de un punto periódico es periódica, y la imagen de un conjunto denso es densa (por ser $\pi$ continua y sobreyectiva).

Invertir $\pi$ es útil: dada una palabra, ¿qué punto la produce? Escribiendo $y$ en binario, $y=0{,}b_1b_2b_3\dots$, el primer símbolo es $b_1$ y la regla de la tienda da $s_k=b_{k+1}\oplus b_k$ (la suma módulo 2). Despejando,

$$
b_{k+1}=s_0\oplus s_1\oplus\dots\oplus s_k .\tag{10.5}
$$

Es el **código de Gray** (*Gray code*) leído al revés.

> **Laboratorio interactivo: Escribe un itinerario: una lista de ceros y unos y el punto inicial que la produce**
>
> Escribe o pulsa los símbolos. La figura muestra, nivel por nivel, el intervalo de puntos que cumplen la palabra; la lectura da el punto en la tienda, el punto $h(y)$ en el logístico y comprueba el itinerario con fracciones exactas. Marca «repetir la palabra» y obtendrás un punto periódico. Prueba $100$, $011$ y «al azar».
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-lab-5

El caos mezcla todas las historias posibles: cada sucesión de ceros y unos, como lanzar una moneda, la realiza algún punto. La [entropía](https://aaramirez.github.io/teoria-de-la-informacion/02-entropia.html) de Teoría de la información mide cuánta información produce por paso: aquí, un bit.

## Período tres implica caos: el teorema de Li y Yorke y el de Sharkovskii

En 1975, Tien-Yien Li y James Yorke publicaron en *American Mathematical Monthly* «Period three implies chaos» y con ello dieron nombre al tema. La versión moderna se apoya en tres lemas.

**Lema 10.24** (cubrirse da un punto fijo). Sea $I$ un intervalo cerrado y $f$ continua en $I$ con $f(I)\supseteq I$. Entonces $f$ tiene un punto fijo en $I$.

**Demostración · [Lema 10.24](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l1).** Sea $I=[a,b]$. Hay $c,d\in I$ con $f(c)=a\le c$ y $f(d)=b\ge d$. Entonces $f(x)-x$ es $\le0$ en $c$ y $\ge0$ en $d$, y por el valor intermedio se anula entre ellos. $\blacksquare$

∎

**Lema 10.25** (recortar para cubrir justo). Si $K,L$ son intervalos cerrados y $f(K)\supseteq L$, existe un intervalo cerrado $K'\subseteq K$ con $f(K')=L$.

**Demostración · [Lema 10.25](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l2).** Sea $L=[c,d]$ (si $c=d$, basta un punto). Toma $a',b'\in K$ con $f(a')=c$, $f(b')=d$, y supón $a'<b'$ (el otro caso es simétrico). Sea $u=\sup\{x\in[a',b']:f(x)=c\}$ y $v=\inf\{x\in[u,b']:f(x)=d\}$. Entonces $f(u)=c$, $f(v)=d$, así que por el valor intermedio $f([u,v])\supseteq L$. Si algún $x\in(u,v)$ tuviera $f(x)>d$, habría un punto con valor $d$ antes de $v$; si tuviera $f(x)<c$, habría uno con valor $c$ después de $u$. Ambos contradicen la elección. Luego $f([u,v])=L$. $\blacksquare$

∎

**Lema 10.26** (un lazo de intervalos da un punto periódico). Sean $I_0,\dots,I_{n-1}$ intervalos cerrados con $I_n=I_0$ y $f(I_i)\supseteq I_{i+1}$ para $i<n$. Existe $x\in I_0$ con $f^n x=x$ y $f^i x\in I_i$ para $i<n$.

**Demostración · [Lema 10.26](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l3).** Define hacia atrás $K_n=I_0$ y, para $i=n-1,\dots,0$, un $K_i\subseteq I_i$ con $f(K_i)=K_{i+1}$: existe por el [Lema 10.25](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l2) porque $f(I_i)\supseteq I_{i+1}\supseteq K_{i+1}$. Entonces $f^n(K_0)=I_0\supseteq K_0$, y el [Lema 10.24](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-l1) aplicado a $f^n$ da $x\in K_0$ con $f^n x=x$. Además $f^i x\in K_i\subseteq I_i$. $\blacksquare$

∎

**Teorema 10.27** (período 3 implica todos los períodos). Si $f$ es continua en un intervalo $J$ y tiene una órbita de período $3$, entonces tiene puntos de período $n$ para todo $n\ge1$.

**Demostración · [Teorema 10.27](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-periodo3).** Sean $a<b<c$ los puntos de la órbita. $f$ los permuta cíclicamente: $a\to b\to c\to a$ o $a\to c\to b\to a$. El segundo caso es el primero visto en el espejo $x\mapsto-x$, así que basta $f(a)=b$, $f(b)=c$, $f(c)=a$. Sean $A=[a,b]$ y $B=[b,c]$. Como $f(a)=b$ y $f(b)=c$, $f(A)\supseteq B$. Como $f(b)=c$ y $f(c)=a$, $f(B)\supseteq[a,c]=A\cup B$. Es decir, $A$ cubre a $B$, y $B$ cubre a $A$ y a sí mismo.

**$n=1$:** $B$ cubre a $B$: hay punto fijo. **$n=2$:** el lazo $A\to B\to A$ da $x\in A$ con $f^2x=x$ y $fx\in B$. Si $fx=x$, sería $x\in A\cap B=\{b\}$, que no es fijo; luego el período es $2$. **$n=3$:** es la órbita dada. **$n\ge4$:** el lazo $I_0=\dots=I_{n-2}=B$, $I_{n-1}=A$, $I_n=B$ (usa $B\to B$, $n-2$ veces; $B\to A$ y $A\to B$) da $x$ con $f^n x=x$, $f^i x\in B$ para $i\le n-2$ y $f^{n-1}x\in A$. Falta ver que el período no es menor. Si $x$ tuviera período $m<n$, como $m$ divide a $n$, $m\le n/2\le n-2$, así que $f^{n-1}x=f^j x$ para algún $j\le m-1\le n-2$, y por tanto está en $B$. Entonces $f^{n-1}x\in A\cap B=\{b\}$ y $x=f^n x=f(b)=c$. Pero entonces $fx=a\notin B$, aunque $1\le n-2$. Contradicción. $\blacksquare$

∎

*Diagrama: **El grafo de cubrimiento.** Sobre la recta, los tres puntos $a<b<c$ y los intervalos $A$ y $B$. Debajo, el grafo con dos nodos: una flecha $A\to B$, otra $B\to A$ y un lazo en $B$. Cada camino cerrado del grafo es un punto periódico: el lazo de largo $n$ da período $n$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-9))

El artículo de Li y Yorke prueba más: con hipótesis un poco más débiles que una órbita de período 3 ($f^3a\le a<fa<f^2a$ o al revés) existe además un conjunto **no numerable** $S$ ([numerabilidad](https://aaramirez.github.io/mate-analisis-real/02-numerabilidad.html)) sin puntos periódicos, tal que para $p\ne q$ en $S$ las órbitas se acercan infinitas veces y se separan infinitas veces:

$$
\liminf_{n\to\infty}|f^n p-f^n q|=0,\qquad\limsup_{n\to\infty}|f^n p-f^n q|>0.
$$

Once años antes, en 1964, Oleksandr Sharkovskii había probado algo más fino, que se supo en Occidente después.

**Teorema 10.28** (Sharkovskii). Ordena los naturales así: $3\succ5\succ7\succ\dots\succ2\cdot3\succ2\cdot5\succ\dots\succ4\cdot3\succ4\cdot5\succ\dots\succ2^3\succ2^2\succ2\succ1$. Si $f$ es continua en un intervalo y tiene un punto de período $m$, también tiene puntos de todo período $n$ posterior a $m$ en este orden. Además, para cada «cola» del orden hay un mapa continuo del intervalo con exactamente esos períodos.

La demostración es [más larga](https://arxiv.org/pdf/1702.07964) y combina grafos como el anterior. El período $3$ encabeza el orden: por eso lo implica todo. Y el teorema es del **intervalo**: una rotación del círculo por $120°$ tiene todos sus puntos de período $3$ y ninguno de otro período.

*Diagrama: **El orden de Sharkovskii.** Filas de arriba abajo: los impares $3,5,7,9,\dots$; los dobles $6,10,14,\dots$; los cuádruples $12,20,28,\dots$; y al final las potencias de dos en orden decreciente, hasta $1$. Una flecha descendente: si hay período $m$, hay todo lo que viene después.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#10-diagrama-10))

### Qué no dice «período tres implica caos»

Cuidado con la frase. El logístico tiene una órbita de período $3$ estable desde $r=1+\sqrt8=3{,}828427$ hasta $r\approx3{,}841499$, donde se duplica. En $r=3{,}83$ hay, por el [Teorema 10.27](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-periodo3), ciclos de **todos** los períodos; pero casi todo punto termina en el ciclo estable de 3 ($0{,}156149\to0{,}504666\to0{,}957417$), con exponente $-0{,}3697$. Los demás ciclos son inestables y el conjunto revuelto existe, pero es de medida cero: no lo ve el experimento. El teorema habla de **existencia** de una dinámica complicada, no de que el **atractor** sea caótico. Es un caso distinto de la definición de Devaney, donde el caos es de un conjunto entero.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Calcula el exponente de Lyapunov del punto fijo $x^*=1-1/r$ del logístico con $r=2{,}8$ y el del ciclo de período 2 con $r=3{,}2$ (multiplicador $4+2r-r^2$).

**Pista.** Usa la [Proposición 10.5](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-ciclo): el multiplicador, repartido en los $p$ pasos.

**Solución.** $f'(x^*)=2-r=-0{,}8$, así que $\lambda=\ln0{,}8=-0{,}2231$. Con $r=3{,}2$, el multiplicador es $4+6{,}4-10{,}24=0{,}16$, así que $\lambda=\tfrac12\ln0{,}16=-0{,}9163$.

**Ejercicio 10.2** ★☆☆. Con $\lambda=\ln2$, un dato con error $10^{-16}$ (el redondeo de doble precisión) y tolerancia $0{,}1$, ¿cuántos pasos puedes predecir?

**Pista.** Usa [(10.3)](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#eq:sd10-horizonte).

**Solución.** $n^*\approx\ln(10^{15})/\ln2\approx49{,}8$: unos 50 pasos. Con un instrumento un millón de veces mejor, unos 20 pasos más.

**Ejercicio 10.3** ★★☆. Demuestra que $f(x)=2x$ en $\mathbb R$ es sensible pero no transitivo.

**Pista.** Busca dos abiertos que nunca se conecten.

**Solución.** Sensible: $|f^n x-f^n y|=2^n|x-y|\to\infty$ si $y\ne x$. No transitivo: si $U=(1,2)$ y $V=(-2,-1)$, $f^n(U)=(2^n,2^{n+1})$ es positivo y nunca corta a $V$.

**Ejercicio 10.4** ★★☆. Encuentra el punto de la tienda cuyo itinerario repite $011$ y comprueba su órbita.

**Pista.** Repite la palabra y calcula los bits con la suma módulo 2; luego itera la tienda y cuenta cuántos pasos tarda en volver.

**Solución.** La palabra $011$ tiene un número par de unos, así que los bits $b$ repiten con período 3: $b=0,1,0$, es decir $y=0{,}\overline{010}_2=2/7$. Órbita: $2/7\to4/7\to6/7\to2/7$, con itinerario $0,1,1$. Para $100$, con un número impar de unos, los bits se repiten cada $6$ símbolos ($b=1,1,1,0,0,0$): $y=0{,}\overline{111000}_2=56/63=8/9$. Pero el punto vuelve en $3$ pasos, no en $6$: $8/9\to2/9\to4/9\to8/9$, con itinerario $1,0,0$.

**Ejercicio 10.5** ★★☆. Demuestra que $T^n$ tiene exactamente $2^n$ puntos fijos en $[0,1]$.

**Pista.** $T^n$ es lineal en cada diádico de nivel $n$, con imagen $[0,1]$ y pendiente $\pm2^n$.

**Solución.** En cada uno de los $2^n$ intervalos diádicos, $T^n(y)-y$ es lineal con pendiente $\pm2^n-1\ne0$, y cambia de signo o se anula en un extremo: un punto fijo por intervalo. Dos intervalos vecinos comparten un extremo, que sería fijo solo si $T^n$ valiera allí $y$; en un extremo $j/2^n$ interior $T^n$ vale $0$ o $1$, así que no lo es. Los extremos $0$ (fijo) y $1$ (no fijo) no se cuentan dos veces. Total, $2^n$.

**Ejercicio 10.6** ★★☆. El logístico con $r=4$ tiene $\lambda=\ln4$ en el punto fijo $0$, pero la tienda conjugada tiene $\lambda=\ln2$ en el suyo. ¿Por qué no contradice la conjugación?

**Pista.** Mira $h'(0)$.

**Solución.** La conjugación conserva los multiplicadores de un ciclo si $h$ es derivable con derivada no nula en él: derivando $f\circ h=h\circ T$ queda $f'(h y)h'(y)=h'(Ty)T'(y)$, y en un ciclo los $h'$ se cancelan. Pero $h'(0)=0$. Cerca de $0$, $h(y)\approx(\pi y/2)^2$: duplicar $y$ cuadruplica $x$.

**Ejercicio 10.7** ★★★. Demuestra que si $f:\mathbb R\to\mathbb R$ es continua y tiene un ciclo de período 2, entonces tiene un punto fijo.

**Pista.** Con el ciclo $\{a,b\}$, mira $f(x)-x$ en $a$ y en $b$.

**Solución.** Sea $a<b$ con $f(a)=b$ y $f(b)=a$. Entonces $f(a)-a=b-a>0$ y $f(b)-b=a-b<0$: por el valor intermedio hay $x\in(a,b)$ con $f(x)=x$. Es el caso $2\succ1$ de Sharkovskii.

**Ejercicio 10.8** ★★★. Sea $\mathcal O$ una órbita de período 3 del logístico de $r=4$. Usando el lazo $A\to B\to B\to\dots$ del [Teorema 10.27](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html#sd10-periodo3), explica por qué hay al menos un punto de período 5.

**Pista.** Con $n=5$ el lazo es $B,B,B,B,A$ y el período es 5 porque $m$ tendría que dividir a 5.

**Solución.** El lazo da $x$ con $f^5x=x$. Su período divide a $5$, así que es $1$ o $5$. Si fuera fijo, $x=f^4x\in A\cap B=\{b\}$, pero $b$ no es fijo. Luego el período es $5$.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿es caos?

```
Descríbeme un sistema (una rotación, x → 2x, x → 2x módulo 1, el logístico con distintos r, una mesa de billar) sin decir si es caótico. Yo responderé qué condiciones de Devaney cumple y por qué. Corrige cada condición por separado y señala si confundo sensibilidad con caos.
```

### Prompt para la IA: Revisa mi demostración del «período tres»

```
Voy a escribir con mis palabras cómo un grafo de intervalos A → B, B → A, B → B da puntos de cada período. Señala el primer paso sin justificar, en especial el que asegura que el período es el mínimo, sin darme la demostración completa.
```

## La idea clave

El caos no es azar: la regla es exacta, pero dos estados casi iguales se separan a un ritmo medido por $\lambda$, y la información inicial se agota. Lo que sobrevive es la forma del conjunto y sus estadísticas, y en la tienda, un itinerario que puede ser cualquiera. **Caos es determinismo con sensibilidad: el error inicial crece exponencialmente y acaba con la predicción.**

## Pruébate

### Pruébate

- **¿Qué significa sensibilidad a las condiciones iniciales?**
  Respuesta: Hay una constante $\delta$ tal que, en todo entorno de todo punto, algún vecino termina a más de $\delta$.
- **¿Qué signo tiene $\lambda$ en un ciclo estable y en el logístico con $r=4$?**
  Respuesta: Negativo en el ciclo; $\ln2>0$ para casi todo punto con $r=4$.
- **Si mejoras la precisión diez veces, ¿cuánto crece el horizonte?**
  Respuesta: Se le suman $\ln10/\lambda$ pasos; no se multiplica.
- **¿Por qué la tienda en punto flotante cae a cero?**
  Respuesta: Los números son fracciones binarias y cada paso pierde un bit, sin redondeo que lo reponga.
- **¿Cuál de las tres condiciones de Devaney sobra y bajo qué hipótesis?**
  Respuesta: La sensibilidad, si $X$ es infinito y $f$ continua con transitividad y periódicos densos.
- **¿Por qué hay ciclos de todos los períodos en $r=3{,}83$ y no se ve caos?**
  Respuesta: Porque son inestables y casi todo punto va al ciclo estable de 3.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema ergódico de Birkhoff y por qué justifica calcular $\lambda$ promediando a lo largo de una sola órbita?
   Pista: busca «Birkhoff ergodic theorem» y «invariant density logistic map».
2. ¿Cuál es la densidad invariante del logístico con $r=4$ y qué tiene que ver con $h$?
   Pista: busca «arcsine distribution logistic map».
3. ¿Qué es la derivada schwarziana y qué dice sobre cuántos ciclos estables puede tener el logístico?
   Pista: busca «Schwarzian derivative Singer theorem».
4. ¿Por qué un generador pseudoaleatorio hecho con un mapa caótico no sirve para criptografía?
   Pista: busca «chaos-based cryptography weaknesses» y mira [Criptografía](https://aaramirez.github.io/criptografia/temario.html).
5. ¿Cómo se calcula el espectro de Lyapunov de un sistema de varias dimensiones y qué es el algoritmo de Benettin?
   Pista: busca «Lyapunov spectrum» y «Benettin algorithm».

## Para saber más

### Para saber más

- [Chaos theory](https://en.wikipedia.org/wiki/Chaos_theory) · panorama con historia y definiciones, en inglés
- [Butterfly effect](https://en.wikipedia.org/wiki/Butterfly_effect) · el episodio de Lorenz de 1961 y la charla de 1972, en inglés
- [Lyapunov exponent](https://en.wikipedia.org/wiki/Lyapunov_exponent) · definición en varias dimensiones, en inglés
- [Tent map](https://en.wikipedia.org/wiki/Tent_map) · el mapa de la tienda y sus propiedades, en inglés
- [Dyadic transformation](https://en.wikipedia.org/wiki/Dyadic_transformation) · el mapa que dobla y por qué pierde bits en la computadora, en inglés
- [Symbolic dynamics](https://en.wikipedia.org/wiki/Symbolic_dynamics) · itinerarios y desplazamientos, en inglés
- [Sharkovskii's theorem](https://en.wikipedia.org/wiki/Sharkovskii%27s_theorem) · enunciado, recíproco y ejemplos, en inglés
- [A simple proof of Sharkovsky's theorem](https://arxiv.org/pdf/1702.07964) · una demostración legible, en inglés
- [Ensemble forecasting at ECMWF](https://www.ecmwf.int/en/newsletter/153/meteorology/25-years-ensemble-forecasting-ecmwf) · veinticinco años de pronósticos por conjuntos, en inglés
