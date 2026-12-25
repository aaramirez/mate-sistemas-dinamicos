---
titulo: "Sistemas conservativos y reversibles: energía, centros y el péndulo"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sistemas conservativos y reversibles: energía, centros y el péndulo

*Un péndulo sin rozamiento repite su vaivén para siempre, y con un empujón más fuerte da vueltas sin parar. No hace falta resolver la ecuación para saberlo: hay una cantidad, la energía, que no cambia, y las órbitas están obligadas a seguir sus curvas de nivel. Este capítulo convierte esa idea en teoremas: cuándo un mínimo de la energía garantiza un centro, por qué un sistema conservativo no tiene atractores, por qué un flujo hamiltoniano no cambia las áreas, cómo la simetría por inversión del tiempo produce centros y cómo son las órbitas que van de una silla a otra. El ejemplo que manda es el péndulo, con su período como integral elíptica y su separatriz escrita con una fórmula.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Empuja suave un péndulo sin rozamiento y va y viene. Empújalo más y sube casi hasta arriba, se detiene un momento y baja. Más aún, y gira sin parar. Entre el vaivén y la vuelta completa hay un empujón exacto con el que el péndulo se acerca a la posición vertical y **nunca llega**. Con $\theta$ el ángulo y $\omega=\theta'$ la velocidad (con las unidades elegidas para que la constante sea $1$), el sistema es

$$
\theta'=\omega,\qquad \omega'=-\operatorname{sen}\theta .\tag{5.1}
$$

No hay fórmula elemental para sus soluciones, pero sí una **cantidad** que no cambia: la energía $E=\tfrac12\omega^2-\cos\theta$. Con ella se dibuja todo el comportamiento sin integrar nada. Los retratos de fase siguen la convención del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): círculo lleno, punto estable; hueco, repulsor (*repeller*); hueco con cruz, silla (*saddle*); hueco con punto, centro.

**Observación 5.1** (La galería). **El péndulo** (entró en el [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html); vuelve en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) con LaSalle y en el [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html) forzado): $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-b\,\omega$, con $E=\tfrac12\omega^2-\cos\theta$ y separatriz $E=1$. Sin rozamiento $b=0$; con rozamiento el curso usa $b=0{,}2$.

## Cantidades conservadas y curvas de nivel

> **Imagínalo así.** En un mapa de montaña las curvas de nivel unen los puntos de igual altura. Un excursionista que nunca sube ni baja solo puede caminar sobre una de ellas. Si un sistema tiene una cantidad que no cambia con el tiempo, el estado es ese excursionista: se mueve, pero siempre a la misma «altura».

**Definición 5.2** (cantidad conservada). Sea $\mathbf x'=\mathbf f(\mathbf x)$ en un abierto $U\subseteq\mathbb R^n$, con $\mathbf f$ de clase $C^1$. Una **cantidad conservada** o **integral primera** (*conserved quantity*, *first integral*) es una función $E:U\to\mathbb R$ de clase $C^1$, constante a lo largo de cada solución y que **no es constante en ningún abierto** de $U$. Un sistema que admite una se llama **conservativo** (*conservative system*).

La última condición es imprescindible: sin ella, $E\equiv0$ haría conservativo a cualquier sistema. Para comprobar que $E$ se conserva no hace falta conocer las soluciones.

**Proposición 5.3** (el criterio de la derivada). $E$ es constante a lo largo de las soluciones si y solo si $\nabla E(\mathbf x)\cdot\mathbf f(\mathbf x)=0$ en todo $U$. En ese caso cada órbita está contenida en un **conjunto de nivel** (*level set*) $\{E=c\}$.

**Demostración · [Proposición 5.3](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-derivada).** Por la regla de la cadena ([cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html)), si $\mathbf x(t)$ es solución, $\frac d{dt}E(\mathbf x(t))=\nabla E(\mathbf x(t))\cdot\mathbf f(\mathbf x(t))$. Si el producto es cero en todo $U$, la derivada es cero y $E(\mathbf x(t))$ es constante. Recíprocamente, si $E(\mathbf x(t))$ es constante, la derivada en $t=0$ de la solución que sale de $\mathbf x$ da $\nabla E(\mathbf x)\cdot\mathbf f(\mathbf x)=0$. $\blacksquare$

∎

En el péndulo, $\nabla E\cdot\mathbf f=\operatorname{sen}\theta\cdot\omega+\omega\cdot(-\operatorname{sen}\theta)=0$. El mismo cálculo vale para toda ecuación $x''=-V'(x)$: escrita como $x'=y$, $y'=-V'(x)$, conserva $E=\tfrac12y^2+V(x)$, energía cinética más **potencial** (*potential*). Las órbitas salen dibujando el potencial: $y=\pm\sqrt{2(c-V(x))}$, que existe solo donde $V(x)\le c$. Un mínimo de $V$ se ve como un centro y un máximo, como una silla.

*Diagrama: **Del potencial al retrato.** Arriba, $V(x)=\tfrac{x^2}2-\tfrac{x^3}3$ con tres niveles de energía. Abajo, con el mismo eje horizontal, las órbitas: cerradas alrededor del mínimo $x=0$, un lazo que sale de la silla en $x=1$ sobre el nivel $E=\tfrac16=V(1)$, y órbitas que escapan.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-1))

No toda cantidad conservada es una energía mecánica. Para el sistema de **Lotka-Volterra** de presas y depredadores $x'=x(1-y)$, $y'=y(x-1)$ (cuadrante $x,y>0$; lo estudia a fondo el [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)) la cantidad

$$
H(x,y)=x-\ln x+y-\ln y\tag{5.2}
$$

se conserva: $\nabla H\cdot\mathbf f=(1-\tfrac1x)\,x(1-y)+(1-\tfrac1y)\,y(x-1)=(x-1)(1-y)+(y-1)(x-1)=0$. Tiene un mínimo en $(1,1)$, así que sus curvas de nivel son óvalos: las poblaciones oscilan sin apagarse. Desde $(2,1)$, el período es $6{,}608483$.

> **Laboratorio interactivo: Curvas de nivel: dibuja la energía y mira cómo las órbitas siguen sus curvas**
>
> Elige la cantidad conservada y toca el plano (o usa los deslizadores) para poner la condición inicial. En gris aparecen las curvas de nivel; en azul, la órbita integrada con Runge-Kutta. La lectura compara la energía en la condición inicial con la del estado que avanza y muestra la mayor diferencia en toda la órbita. Arranca en el péndulo desde $(1,0)$, con $E=-\cos1=-0{,}540302$.
>
> Toca o arrastra en el plano (o usa los deslizadores). En gris, las curvas de nivel; en azul, la órbita que sale del punto, integrada con Runge-Kutta: cae sobre su curva.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-1

*Diagrama: **Presas y depredadores.** Las curvas de nivel de $H$ son óvalos alrededor del centro $(1,1)$; el origen es una silla. Cada órbita vuelve exactamente a su punto de partida.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-2))

Un sistema conservativo tiene una limitación estricta, que la analogía del mapa anticipa: no tiene **atractores** (*attractors*), es decir, puntos u órbitas hacia los que se encaminen todas las órbitas vecinas: no puede «olvidar» de dónde salió.

**Teorema 5.4** (no hay atractores). Sea $E$ una cantidad conservada de $\mathbf x'=\mathbf f(\mathbf x)$ y sea $\Gamma$ un punto fijo o una órbita periódica. No existe un abierto de condiciones iniciales cuyas órbitas tiendan todas a $\Gamma$ cuando $t\to\infty$. En particular, un sistema conservativo no tiene puntos fijos asintóticamente estables.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-sin-atractores).** Supón que $W$ es un abierto y que $\operatorname{dist}(\varphi_t(\mathbf x),\Gamma)\to0$ para todo $\mathbf x\in W$. $E$ es constante en $\Gamma$ (es un punto o una sola órbita), con valor $c$, y $\Gamma$ es compacto, así que $E$ es uniformemente continua en un entorno compacto de $\Gamma$. Por lo tanto $E(\varphi_t\mathbf x)\to c$. Como $E(\varphi_t\mathbf x)=E(\mathbf x)$ para todo $t$, resulta $E(\mathbf x)=c$ en todo $W$: $E$ sería constante en un abierto, contra la definición. Si $\mathbf x^*$ fuera asintóticamente estable, un entorno suyo sería ese abierto. $\blacksquare$

∎

Con la misma cuenta hacia $t\to-\infty$ se ve que tampoco hay repulsores de ese tipo. Las definiciones oficiales de atractor y cuenca son del [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html).

## Centros no lineales: cuando la conservación los garantiza

La linealización del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html) da, en el origen del péndulo, valores propios $\pm i$: un **centro lineal**. El punto no es hiperbólico y Hartman-Grobman no dice nada; los términos no lineales podrían convertirlo en un foco que se cierra o se abre muy despacio. La energía descarta esa posibilidad.

**Definición 5.5** (centro). Un punto fijo $\mathbf x^*$ del plano es un **centro** (*center*) si tiene un entorno en el que todas las órbitas distintas de $\mathbf x^*$ son periódicas.

**Teorema 5.6** (un extremo de la cantidad conservada da un centro). Sea $\mathbf x'=\mathbf f(\mathbf x)$ en el plano, con $\mathbf f$ de clase $C^1$, y $E$ una cantidad conservada de clase $C^1$. Sea $\mathbf x^*$ un punto fijo aislado y un punto crítico aislado de $E$ donde $E$ tiene un mínimo (o un máximo) estricto. Entonces $\mathbf x^*$ es un centro y es estable.

La idea: cerca del mínimo, las curvas de nivel son curvas cerradas sin puntos fijos, y una órbita que no puede salir de su curva ni detenerse tiene que recorrerla entera y volver.

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia).** Se toma el caso del mínimo (para el máximo, usa $-E$). Sea $B$ un disco cerrado de centro $\mathbf x^*$ en el que no hay otros puntos fijos ni otros puntos críticos de $E$ y donde $E(\mathbf x)>E(\mathbf x^*)$ si $\mathbf x\ne\mathbf x^*$. Sea $m$ el mínimo de $E$ en el borde de $B$; $m>E(\mathbf x^*)$. El conjunto $W=\{\mathbf x\in \text{int}\,B: E(\mathbf x)<m\}$ es un entorno de $\mathbf x^*$, e invariante: una órbita que empieza en $W$ no puede alcanzar el borde, donde $E\ge m$. Aplicando lo mismo con discos cada vez más chicos sale la estabilidad.

Toma $\mathbf x_0\in W$, $\mathbf x_0\ne\mathbf x^*$, y $c=E(\mathbf x_0)\in(E(\mathbf x^*),m)$. Sea $K=\{\mathbf x\in B:E(\mathbf x)=c\}$, compacto, que no toca el borde ni contiene a $\mathbf x^*$. En cada $\mathbf y\in K$ es $\nabla E(\mathbf y)\ne0$, así que el teorema de la función implícita dice que $K$ es, cerca de $\mathbf y$, un arco $C^1$. Sea $C$ la componente conexa de $K$ que contiene a $\mathbf x_0$; la órbita de $\mathbf x_0$ no sale de $C$.

Cerca de $\mathbf y\in C$, los puntos $\varphi_\tau\mathbf y$ con $\lvert\tau\rvert$ pequeño están en $K$ (porque $E$ se conserva) y, como $\mathbf f(\mathbf y)\ne0$ es tangente al arco, cubren un entorno de $\mathbf y$ en el arco. Así, **cada órbita contenida en $C$ es abierta en $C$**. Las órbitas reparten $C$ en abiertos disjuntos y $C$ es conexo: $C$ es una sola órbita.

Falta ver que es periódica. Los conjuntos $A_n=\{\varphi_t\mathbf x_0:\lvert t\rvert<n\}$ son abiertos en $C$ (por el argumento anterior), crecen y cubren $C$. Como $C$ es compacto, $C=A_N$ para algún $N$. Entonces $\varphi_{2N}\mathbf x_0\in C=A_N$, es decir $\varphi_{2N}\mathbf x_0=\varphi_s\mathbf x_0$ con $\lvert s\rvert<N$, y la órbita tiene período $2N-s>0$. $\blacksquare$

∎

*Diagrama: **La demostración en un dibujo.** Dentro del disco $B$, la curva $E=c$ con $c<m$ no puede tocar el borde. La órbita es abierta y cerrada dentro de su componente, así que la recorre toda.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-3))

En el péndulo, $E=\tfrac12\omega^2-\cos\theta$ tiene mínimo estricto $-1$ en $(0,0)$, y $\nabla E=(\operatorname{sen}\theta,\omega)$ solo se anula en $(k\pi,0)$: el origen es un **centro no lineal** (*nonlinear center*). Lo mismo vale en $(1,1)$ para presas y depredadores.

**Ejemplo 5.7** (la linealización no ayuda, la energía sí). En $x''+x^3=0$, el origen de $x'=y$, $y'=-x^3$ tiene matriz linealizada $\begin{pmatrix}0&1\\0&0\end{pmatrix}$, con valor propio doble $0$: la linealización no decide nada. Pero $E=\tfrac12y^2+\tfrac14x^4$ se conserva, tiene un mínimo estricto en el origen y es su único punto crítico. Por el [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia), el origen es un centro.

Hay una segunda ruta, la reversibilidad, que viene dos secciones más adelante. El diagrama resume qué hacer ante un centro lineal.

*Diagrama: **Cómo decidir si un centro lineal es un centro.** Primero, ¿hay una cantidad conservada con extremo estricto? Después, ¿es reversible? Si ninguna sirve, se miran los términos no lineales.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-4))

El centro dudoso del [cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html), $x'=-y+ax(x^2+y^2)$, $y'=x+ay(x^2+y^2)$, es el contraejemplo: con $a\ne0$ es un foco, no conserva nada y no es reversible.

## Sistemas hamiltonianos y el teorema de Liouville

Hay una clase de sistemas que conservan una cantidad por construcción. Son los de la mecánica sin rozamiento.

**Definición 5.8** (sistema hamiltoniano). Dada $H(q,p)$ de clase $C^2$ en un abierto del plano, el **sistema hamiltoniano** (*Hamiltonian system*) con **hamiltoniano** $H$ es

$$
q'=\frac{\partial H}{\partial p},\qquad p'=-\frac{\partial H}{\partial q}.\tag{5.3}
$$

Aquí $q$ es la posición y $p$ el momento; para el péndulo, $q=\theta$, $p=\omega$ y $H=E$. Que $H$ se conserva es una línea: $H'=H_qq'+H_pp'=H_qH_p-H_pH_q=0$. Los puntos fijos de [(5.3)](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#eq:sd05-ham) son los puntos críticos de $H$, y la matriz linealizada tiene traza $H_{pq}-H_{qp}=0$. Sus valores propios son $\pm\sqrt{-\det\operatorname{Hess}H}$, con $\operatorname{Hess}H$ el **hessiano** (*Hessian*), la matriz de segundas derivadas de $H$, lo que deja solo dos casos genéricos.

**Corolario 5.9** (silla o centro). Un punto fijo de un sistema hamiltoniano del plano con $\det\operatorname{Hess}H\ne0$ es una silla (si el determinante es negativo) o un centro (si es positivo).

**Demostración · [Corolario 5.9](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-silla-centro).** Con determinante negativo los valores propios son reales de signos opuestos: silla hiperbólica ([cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)). Con determinante positivo, el Hessiano es definido y, por Taylor ([extremos](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html)), $H$ tiene un extremo estricto y aislado en ese punto, que además es un punto crítico aislado. Aplica el [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia). $\blacksquare$

∎

Los hamiltonianos hacen algo más que conservar la energía: **conservan el área**. Lo mide la **divergencia** (*divergence*) del campo, $\operatorname{div}\mathbf f=\partial_xf_1+\partial_yf_2$, que dice con qué rapidez se expanden o se comprimen las áreas.

**Teorema 5.10** (Liouville). Sea $\varphi_t$ el flujo de $\mathbf x'=\mathbf f(\mathbf x)$ en el plano, con $\mathbf f$ de clase $C^1$, y $D$ una región acotada con área, con $\varphi_t$ definido en $\overline D$. Entonces

$$
\text{área}(\varphi_tD)=\int_D\exp\Big(\int_0^t\operatorname{div}\mathbf f(\varphi_s\mathbf x)\,ds\Big)\,d\mathbf x .\tag{5.4}
$$

En particular, si $\operatorname{div}\mathbf f=0$, el flujo conserva las áreas. Todo sistema hamiltoniano tiene divergencia cero.

**Demostración · [Teorema 5.10](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-liouville).** Como $\varphi_t$ es inyectiva, el cambio de variables ([integral](https://aaramirez.github.io/mate-calculo-varias-variables/08-cambio-de-variables.html)) da $\text{área}(\varphi_tD)=\int_D\lvert\det J(t,\mathbf x)\rvert\,d\mathbf x$, con $J=D\varphi_t(\mathbf x)$. $J$ cumple la **ecuación variacional** (*variational equation*) $J'=D\mathbf f(\varphi_t\mathbf x)\,J$, con $J(0)=I$. Fija $\mathbf x$ y escribe $A=D\mathbf f(\varphi_t\mathbf x)$. Entonces $J(t+h)=(I+hA+o(h))\,J(t)$, y para una matriz $2\times2$

$$
\det(I+hA+o(h))=(1+ha_{11})(1+ha_{22})-h^2a_{12}a_{21}+o(h)=1+h\,\text{tr}\,A+o(h).
$$

Luego $\frac d{dt}\det J=\text{tr}A\,\det J=\operatorname{div}\mathbf f(\varphi_t\mathbf x)\det J$. Integrando con $\det J(0)=1$ queda $\det J=\exp\int_0^t\operatorname{div}\mathbf f(\varphi_s\mathbf x)\,ds>0$, y con ello [(5.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#eq:sd05-liouville). Para un hamiltoniano, $\operatorname{div}\mathbf f=\partial_q H_p-\partial_p H_q=0$. $\blacksquare$

∎

Hay un recíproco: si $\operatorname{div}\mathbf f=0$ en un dominio **simplemente conexo**, existe $H$ con $\mathbf f=(H_p,-H_q)$, porque la forma $-f_2\,dq+f_1\,dp$ es cerrada y por tanto exacta ([teorema de Green](https://aaramirez.github.io/mate-calculo-varias-variables/11-teorema-de-green.html)). En el plano, conservar áreas y ser hamiltoniano son casi lo mismo.

Con rozamiento el péndulo tiene divergencia $-b$ y [(5.4)](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#eq:sd05-liouville) da $\text{área}(\varphi_tD)=e^{-bt}\,\text{área}(D)$: todas las regiones se aplastan al mismo ritmo.

> **Laboratorio interactivo: Liouville: mueve una región de condiciones iniciales en un sistema hamiltoniano y mira que su área no cambia**
>
> Arrastra el disco, avanza el tiempo y lee su área. Elige péndulo o doble pozo, agrega rozamiento $b$ y compara con la predicción $e^{-bt}$. En «Cómo se integra» puedes cambiar el flujo por Euler explícito (*explicit Euler*, avanzar con la pendiente del punto de partida) o Euler simpléctico con paso $0{,}1$: el primero no conserva el área. Arranca en el péndulo con un disco de radio $0{,}3$ centrado en $(1,0)$.
>
> Arrastra el disco o usa los deslizadores; después mueve el tiempo. En gris punteado, el disco inicial; en azul, su imagen en el tiempo t.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-2

*Diagrama: **El mismo disco, con y sin rozamiento.** Sin rozamiento se deforma y conserva el área; con $b=0{,}3$ el área se multiplica por $e^{-0{,}3t}$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-5))

Un método numérico que ignore esta geometría se equivoca de forma sistemática. **Euler explícito** hace $q_{n+1}=q_n+hp_n$, $p_{n+1}=p_n-h\operatorname{sen}q_n$; el jacobiano de ese paso tiene determinante $1+h^2\cos q_n$, que no es $1$. **Euler simpléctico** (*symplectic Euler*) actualiza primero $p$ con la posición vieja y después $q$ con la velocidad nueva. Es la composición de dos **cizallas** (*shears*, deslizamientos en una sola dirección), $(q,p)\mapsto(q,p-h\operatorname{sen}q)$ y $(q,p)\mapsto(q+hp,p)$, cada una con determinante $1$: conserva el área **exactamente**. Un método que lo hace se llama **integrador simpléctico** (*symplectic integrator*).

### Práctica (en la terminal): Euler contra simpléctico en el péndulo: la energía que se inventa

En la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con el entorno activado, vas a integrar el péndulo con los dos métodos y con `integrar`, y a medir la energía y el área.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `energia.py` en `dinamica`, junto a `dinamica.py`, y ejecútalo con `python energia.py`.

```
"""Euler explícito contra Euler simpléctico en el péndulo θ' = ω, ω' = -sen θ.

Uso: python energia.py   (en la carpeta del curso, junto a dinamica.py)
"""
import sys
import numpy as np
import matplotlib.pyplot as plt
from dinamica import integrar

sys.stdout.reconfigure(encoding="utf-8")

def pendulo(x):
    return [x[1], -np.sin(x[0])]

def energia(q, p):
    return p ** 2 / 2 - np.cos(q)

def euler(q, p, h):
    return q + h * p, p - h * np.sin(q)

def simplectico(q, p, h):
    p = p - h * np.sin(q)  # primero la velocidad, con la posición vieja
    return q + h * p, p    # después la posición, con la velocidad nueva

def correr(paso, q0, p0, h, T):
    """Estados en t = 0, h, 2h, ..., T. q0 y p0 pueden ser números o vectores (muchas condiciones a la vez)."""
    n = round(T / h)
    q, p = [q0], [p0]
    for _ in range(n):
        a, b = paso(q[-1], p[-1], h)
        q.append(a)
        p.append(b)
    return np.array(q), np.array(p)

def area(q, p):
    """Área del polígono de vértices (q[i], p[i]) (fórmula del agrimensor)."""
    return 0.5 * abs(np.dot(q, np.roll(p, -1)) - np.dot(p, np.roll(q, -1)))

E0 = energia(1.0, 0.0)
print(f"energía inicial en (1, 0): {E0:.6f}")
print("\n    Δt   método        E(100)    máx |E - E0|")
for h in (0.1, 0.05):
    for nombre, paso in (("Euler", euler), ("simpléctico", simplectico)):
        q, p = correr(paso, 1.0, 0.0, h, 100)
        E = energia(q, p)
        print(f"  {h:<5} {nombre:<12} {E[-1]:9.6f}    {np.max(np.abs(E - E0)):.6f}")

t, x = integrar(pendulo, (1.0, 0.0), 100, n=2001)
print(f"  referencia (integrar, con solve_ivp): E(100) = {energia(x[0, -1], x[1, -1]):.6f}")

# Liouville: un disco de condiciones iniciales y su área en t = 10
a = np.linspace(0, 2 * np.pi, 400, endpoint=False)
q0, p0 = 1 + 0.3 * np.cos(a), 0.3 * np.sin(a)
print(f"\nárea del disco inicial: {area(q0, p0):.6f}")
for nombre, paso in (("Euler", euler), ("simpléctico", simplectico)):
    q, p = correr(paso, q0, p0, 0.1, 10)
    print(f"área en t = 10 con {nombre}: {area(q[-1], p[-1]):.6f}")

fig, (izq, der) = plt.subplots(1, 2, figsize=(11, 4.2))
for nombre, paso, color in (("Euler", euler, "tab:red"), ("simpléctico", simplectico, "tab:blue")):
    q, p = correr(paso, 1.0, 0.0, 0.1, 100)
    izq.plot(q, p, color=color, lw=0.7, label=nombre)
    der.plot(0.1 * np.arange(len(q)), energia(q, p), color=color, label=nombre)
izq.set_xlabel("θ")
izq.set_ylabel("ω")
izq.set_title("Órbita numérica, Δt = 0.1")
der.axhline(E0, color="0.4", ls="--", label="E exacta")
der.set_xlabel("t")
der.set_title("Energía a lo largo de la órbita")
izq.legend()
der.legend()
fig.tight_layout()
plt.savefig("energia.png", dpi=120)
plt.show()
```

2. La salida en esta máquina fue:

```
energía inicial en (1, 0): -0.540302

    Δt   método        E(100)    máx |E - E0|
  0.1   Euler         4.539153    5.212972
  0.1   simpléctico  -0.524604    0.022622
  0.05  Euler         2.096576    2.647879
  0.05  simpléctico  -0.532293    0.011060
  referencia (integrar, con solve_ivp): E(100) = -0.540302

área del disco inicial: 0.282732
área en t = 10 con Euler: 0.536576
área en t = 10 con simpléctico: 0.282730
```

3. Prueba $h=0{,}2$ y $h=0{,}01$ en la lista `(0.1, 0.05)`.

**Qué observar:** Euler explícito **inventa energía**: en $t=100$ la órbita ya no está ni en el pozo ($E>1$ quiere decir que el péndulo gira). El simpléctico no conserva $E$ exactamente, pero su error no crece: oscila, y se reduce a la mitad al reducir el paso a la mitad. El área dice lo mismo: Euler la agranda un $90\,\%$ y el simpléctico la conserva (la diferencia de la sexta cifra es la del polígono).

*Diagrama: **Dos integradores, la misma ecuación.** La órbita de Euler se abre en espiral; la simpléctica se queda en un óvalo. A la derecha, la energía de cada una.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-6))

> **En la práctica.** **Simulaciones que deben correr millones de pasos.** En mecánica celeste se usan integradores simplécticos: la biblioteca REBOUND incluye WHFast (*Wisdom-Holman rápido*), un método de tipo Wisdom-Holman. En dinámica molecular, GROMACS integra por defecto con *leap-frog*, un simpléctico de segundo orden. `DifferentialEquations.jl`, en Julia, ofrece Euler simpléctico y el método de Verlet (*velocity Verlet*, simpléctico de segundo orden) para ecuaciones de segundo orden. En estadística, el muestreo hamiltoniano de Monte Carlo (*Hamiltonian Monte Carlo*, el de Stan) propone puntos integrando un hamiltoniano con *leapfrog*: conservar el volumen y ser reversible es lo que hace correcta su regla de aceptación. Para una sola trayectoria corta, `scipy.integrate.solve_ivp` sirve; para muy largas, mira si la energía deriva. El error de los métodos es tema de [análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

## Sistemas reversibles y su simetría

Filma un péndulo sin rozamiento y pasa la película al revés: es una película igual de posible, con las velocidades cambiadas de signo. Esa simetría se llama reversibilidad y produce centros aun sin ninguna cantidad conservada.

**Definición 5.11** (sistema reversible). Sea $R$ una **involución** (*involution*) lineal del plano ($R^2=I$: aplicarla dos veces no cambia nada), por ejemplo la reflexión $R(x,y)=(x,-y)$. El sistema $\mathbf x'=\mathbf f(\mathbf x)$ es **reversible** (*reversible*) respecto de $R$ si $\mathbf f(R\mathbf x)=-R\,\mathbf f(\mathbf x)$.

Para $R(x,y)=(x,-y)$ la condición dice que $f_1$ es impar en $y$ y $f_2$ es par en $y$. El péndulo lo cumple con $(\theta,\omega)\mapsto(\theta,-\omega)$.

**Proposición 5.12** (la película al revés). Si el sistema es reversible y $\mathbf x(t)$ es solución, entonces $\mathbf y(t)=R\,\mathbf x(-t)$ también. En términos del flujo, $\varphi_t(R\mathbf x)=R\,\varphi_{-t}(\mathbf x)$.

**Demostración · [Proposición 5.12](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-simetria).** $\mathbf y'(t)=-R\,\mathbf x'(-t)=-R\,\mathbf f(\mathbf x(-t))=\mathbf f(R\,\mathbf x(-t))=\mathbf f(\mathbf y(t))$. La segunda fórmula sale de comparar las condiciones iniciales y usar la unicidad. $\blacksquare$

∎

Las órbitas salen en pares espejados, con el sentido invertido. Reversible no quiere decir conservativo: el sistema $x'=xy$, $y'=y^2-1+x$ es reversible y, sin embargo, $(0,-1)$ es un **atractor** (matriz linealizada con valores propios $-1$ y $-2$) y su espejo $(0,1)$ es un repulsor. Por el [Teorema 5.4](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-sin-atractores) no conserva nada.

*Diagrama: **Simetría sin conservación.** Reflejar en el eje $x$ e invertir las flechas deja el retrato igual. El atractor de abajo es el espejo del repulsor de arriba; la silla está sobre el eje.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-7))

Un punto sobre el eje de simetría es especial: allí una órbita no puede «elegir» entre espiralar hacia dentro y hacia fuera, porque el espejo haría las dos cosas.

**Teorema 5.13** (centro por reversibilidad). Sea $\mathbf f$ de clase $C^1$, reversible respecto de $R(x,y)=(x,-y)$, y $\mathbf x^*$ un punto fijo sobre el eje $y=0$ cuya matriz linealizada tiene valores propios $\pm i\nu$ con $\nu>0$. Entonces $\mathbf x^*$ es un centro.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-reversible).** Pon $\mathbf x^*$ en el origen. Al derivar la condición $\mathbf f(R\mathbf x)=-R\mathbf f(\mathbf x)$ en $0$ queda $AR=-RA$, así que $A=D\mathbf f(0)=\begin{pmatrix}0&a\\c&0\end{pmatrix}$ con $ac=-\nu^2<0$. Cambiando solo la escala de $y$ (con $Y=ay/\nu$, que no altera la reflexión) el sistema queda $x'=\nu Y+g$, $Y'=-\nu x+k$, donde $g,k=o(\rho)$ y $\rho$ es la distancia al origen. En polares, $(x,Y)=\rho(\cos\theta,\operatorname{sen}\theta)$ ([cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)),

$$
\theta'=-\nu+\frac{x k-Y g}{\rho^2}=-\nu+o(1),\qquad \frac{\rho'}{\rho}=o(1).
$$

Elige $\rho_0$ tal que, si $0<\rho<\rho_0$, sea $\theta'<-\nu/2$ y $\lvert\rho'/\theta'\rvert\le\rho$. Entonces $\theta$ decrece y $\rho$, como función de $\theta$, cumple $\lvert d\rho/d\theta\rvert\le\rho$: al girar un ángulo $\alpha$ crece a lo sumo $e^{\alpha}$ veces. Toma $\mathbf p_0$ en el semieje $x>0$ con $\rho<\rho_0e^{-2\pi}$. Su órbita gira $\pi$ sin salir del disco de radio $\rho_0$ y llega en un tiempo $T>0$ a un punto $\mathbf p_1$ del semieje $x<0$.

Ahora usa la simetría: $\mathbf p_0$ y $\mathbf p_1$ están sobre el eje, así que $R\mathbf p_i=\mathbf p_i$. Por la [Proposición 5.12](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-simetria), $\varphi_T(\mathbf p_1)=\varphi_T(R\mathbf p_1)=R\,\varphi_{-T}(\mathbf p_1)=R\,\mathbf p_0=\mathbf p_0$. Entonces $\varphi_{2T}(\mathbf p_0)=\mathbf p_0$: la órbita es periódica. Y toda órbita que empieza con $\rho<\rho_0e^{-4\pi}$ cruza el semieje $x>0$ antes de girar $2\pi$, todavía con $\rho<\rho_0e^{-2\pi}$, de modo que es una de esas. $\blacksquare$

∎

## El péndulo: libración, rotación y la separatriz

Con todo lo anterior, el retrato completo del péndulo sale de las curvas $\tfrac12\omega^2-\cos\theta=E$. Como $E\ge-1$ siempre, hay cuatro situaciones:

- $E=-1$: reposo abajo, $(2k\pi,0)$, centros.
- $-1<E<1$: **libración** (*libration*): $\theta$ oscila entre $\pm\theta_0$, con $\cos\theta_0=-E$.
- $E=1$: la **separatriz** (*separatrix*), que pasa por las sillas $(\pm\pi,0)$, el péndulo arriba.
- $E>1$: **rotación** (*rotation*): $\omega$ no cambia de signo y el péndulo da vueltas.

Como el ángulo es periódico, el espacio de estados verdadero es un cilindro: $\theta=\pi$ y $\theta=-\pi$ son el mismo punto, y las rotaciones se cierran dando la vuelta.

*Diagrama: **El retrato del péndulo.** Ojos de libración alrededor de los centros, la separatriz de silla a silla y bandas de rotación arriba y abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-8))

¿Cuánto tarda una libración? Para amplitud $\theta_0$ chica, casi $2\pi$, el período del oscilador lineal $\theta''=-\theta$. Para amplitudes grandes, más.

**Teorema 5.14** (el período del péndulo). El período de la libración de amplitud $\theta_0\in(0,\pi)$ es $T(\theta_0)=4K(\operatorname{sen}\tfrac{\theta_0}2)$, donde

$$
K(k)=\int_0^{\pi/2}\frac{du}{\sqrt{1-k^2\operatorname{sen}^2u}}\tag{5.5}
$$

es la **integral elíptica completa de primera especie** (*complete elliptic integral*). Además $T\to2\pi$ si $\theta_0\to0$ y $T\to\infty$ si $\theta_0\to\pi$.

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-periodo).** Sale de $\theta=\theta_0$ con $\omega=0$. Por la simetría $\omega\mapsto-\omega$ y por $\theta\mapsto-\theta$ (el campo es impar), el período son cuatro cuartos iguales, y en el primero, de $\theta_0$ a $0$, $\theta'=-\sqrt{2(\cos\theta-\cos\theta_0)}$. Como $\cos\theta=1-2\operatorname{sen}^2\frac\theta2$, queda $\lvert\theta'\rvert=2\sqrt{k^2-\operatorname{sen}^2\frac\theta2}$ con $k=\operatorname{sen}\frac{\theta_0}2$, y

$$
T=4\int_0^{\theta_0}\frac{d\theta}{2\sqrt{k^2-\operatorname{sen}^2(\theta/2)}} .
$$

Sustituye $\operatorname{sen}\frac\theta2=k\operatorname{sen}u$, con $u\in[0,\tfrac\pi2]$. Entonces $\tfrac12\cos\frac\theta2\,d\theta=k\cos u\,du$, es decir $d\theta=\dfrac{2k\cos u\,du}{\sqrt{1-k^2\operatorname{sen}^2u}}$, y el denominador es $2k\cos u$. El cociente es $\dfrac{du}{\sqrt{1-k^2\operatorname{sen}^2u}}$: queda $T=4K(k)$. Si $k\to0$, el integrando tiende a $1$ uniformemente y $T\to4\cdot\frac\pi2=2\pi$. Si $k\to1$, el integrando crece hacia $1/\cos u$, cuya integral diverge; por convergencia monótona $T\to\infty$. $\blacksquare$

∎

Las cifras de referencia: $T=6{,}295169$ (10°), $7{,}416299$ (90°), $15{,}326968$ (170°) y $24{,}511115$ (179°). Cerca de arriba, $T\approx4\ln\dfrac4{\cos(\theta_0/2)}$, un crecimiento **logarítmico**: el péndulo se demora en la zona casi vertical.

> **Laboratorio interactivo: El péndulo completo: suéltalo con distinta energía y mira libración, separatriz y rotación**
>
> Usa los botones (10°, 90°, 170°, 179°, separatriz, rotación), los deslizadores o toca el plano; después «Soltar el péndulo». Se ve el péndulo de verdad y su punto en el retrato. La lectura da la energía, la clase de movimiento y el período. Arranca en $\theta_0=90°$, con $T=7{,}416299$.
>
> Suelta el péndulo y mira a la vez el balanceo y el punto en el plano. También puedes tocar el plano para elegir la condición inicial.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-3

*Diagrama: **El período crece sin límite.** A la izquierda, $T(\theta_0)$, que parte de $2\pi$. A la derecha, $\theta(t)$ para $45°$, $135°$ y $179°$: con amplitud grande, las mesetas arriba son cada vez más largas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-9))

La separatriz es una de las pocas órbitas que se escriben con funciones elementales.

**Proposición 5.15** (la separatriz explícita). Las soluciones de energía $E=1$ con $\theta(0)=0$ son $\theta(t)=\pm(4\arctan e^{t}-\pi)$, con $\omega(t)=\pm2\operatorname{sech}t$.

**Demostración · [Proposición 5.15](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-separatriz).** Con $E=1$, $\omega^2=2(1+\cos\theta)=4\cos^2\frac\theta2$. Toma $\omega=2\cos\frac\theta2$ y verifica $\theta=4\arctan e^t-\pi$: derivando, $\theta'=\dfrac{4e^t}{1+e^{2t}}=2\operatorname{sech}t$. Con $\alpha=\arctan e^t$, $\cos\frac\theta2=\cos(2\alpha-\tfrac\pi2)=\operatorname{sen}2\alpha=\dfrac{2e^t}{1+e^{2t}}=\operatorname{sech}t$. Así $\theta'=2\cos\frac\theta2=\omega$, y de $\omega=2\operatorname{sech}t$, $\omega'=-2\operatorname{sech}t\tanh t=-\operatorname{sen}\theta$, como debe. La otra rama es la imagen por $(\theta,\omega)\mapsto(-\theta,-\omega)$. $\blacksquare$

∎

Cuando $t\to\pm\infty$, $\theta\to\pm\pi$ y $\omega\to0$: la órbita sale de la silla de la izquierda y llega a la de la derecha, **sin alcanzarla nunca**.

Con rozamiento, $E$ deja de conservarse: $E'=\omega\omega'+\operatorname{sen}\theta\,\theta'=-b\,\omega^2\le0$. La energía baja y los centros se vuelven **espirales estables** (focos). Con $b=0{,}2$, el origen tiene valores propios $-0{,}1\pm0{,}994987i$ y la silla de arriba, $0{,}904988$ y $-1{,}104988$; desde $(2,0)$, en $t=10$ el estado es $(-0{,}523522;\,-0{,}359901)$. La reversibilidad también se rompe.

> **Laboratorio interactivo: Agrega rozamiento: mira cómo los centros se vuelven espirales y la energía baja**
>
> Mueve $b$ (lleva también a $0$) y la condición inicial. Arriba, la órbita en el plano; abajo, la energía contra el tiempo. La lectura da los valores propios del fondo del pozo, el estado en $t=10$ y cuánto queda del área de un disco. Puedes cambiar a doble pozo (con $b=0{,}25$). Arranca en el péndulo con $b=0{,}2$ desde $(2,0)$.
>
> Lleva b a 0 y vuelve a subirlo. Toca el plano para cambiar la condición inicial. Arriba, la órbita; abajo, su energía.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-4

El [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) usa esa energía que baja para probar, con el principio de LaSalle, que casi toda órbita termina en el reposo.

## Órbitas homoclínicas y heteroclínicas

Las órbitas que van de un punto fijo a otro, o que salen de uno y vuelven a él, ordenan todo el retrato.

**Definición 5.16** (homoclínica y heteroclínica). Sea $\mathbf x(t)$ una órbita que no es un punto fijo, con $\mathbf x(t)\to\mathbf p$ si $t\to-\infty$ y $\mathbf x(t)\to\mathbf q$ si $t\to\infty$, con $\mathbf p,\mathbf q$ puntos fijos. Es **homoclínica** (*homoclinic orbit*) si $\mathbf p=\mathbf q$ y **heteroclínica** (*heteroclinic orbit*) si $\mathbf p\ne\mathbf q$.

Son órbitas de la variedad inestable de $\mathbf p$ que también están en la variedad estable de $\mathbf q$ ([cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html)). La separatriz del péndulo es heteroclínica en el plano, entre $(-\pi,0)$ y $(\pi,0)$, y homoclínica en el cilindro, donde las dos sillas son una.

**Observación 5.17** (La galería). **El doble pozo** (Duffing; entra aquí y vuelve en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html), con dos cuencas): $x'=y$, $y'=x-x^3-by$, con $E=\tfrac12y^2-\tfrac12x^2+\tfrac14x^4$. Sin rozamiento $b=0$; con rozamiento $b=0{,}25$.

Los puntos fijos son $(0,0)$, silla, y $(\pm1,0)$, centros por el [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia), con $E=-\tfrac14$. El nivel $E=0$ es $y^2=x^2-\tfrac12x^4$: un ocho.

**Proposición 5.18** (las dos homoclínicas). En el doble pozo sin rozamiento, $x(t)=\pm\sqrt2\operatorname{sech}t$, $y(t)=x'(t)=\mp\sqrt2\operatorname{sech}t\tanh t$ son dos órbitas homoclínicas del origen.

**Demostración · [Proposición 5.18](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-pozo).** Con $x=\sqrt2\operatorname{sech}t$, $x''=\sqrt2\operatorname{sech}t\,(\tanh^2t-\operatorname{sech}^2t)=\sqrt2\operatorname{sech}t\,(1-2\operatorname{sech}^2t)=x-x^3$, porque $x^3=2\sqrt2\operatorname{sech}^3t$. Luego $(x,x')$ es solución, con $x,x'\to0$ si $t\to\pm\infty$, así que es homoclínica. La otra es su imagen por $(x,y)\mapsto(-x,-y)$, que también es simetría del sistema. $\blacksquare$

∎

Las tres clases de órbitas son: **dentro de un pozo** ($-\tfrac14<E<0$), una oscilación alrededor de un solo centro; **las homoclínicas** ($E=0$), con período infinito; y **las que rodean los dos pozos** ($E>0$).

> **Laboratorio interactivo: El doble pozo: la energía, la homoclínica y las tres clases de órbitas**
>
> Toca el plano, usa los deslizadores o los botones. Arriba, el potencial $V(x)=-\tfrac12x^2+\tfrac14x^4$ con la línea de la energía $H$; abajo, la órbita con las homoclínicas en naranja. La lectura da $H$, la clase de órbita y su período. Arranca en $(1{,}2;\,0)$, dentro del pozo derecho.
>
> Toca el plano o usa los botones. Arriba, el potencial: la bolita solo llega donde V(x) no supera a H. Abajo, la órbita.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-lab-5

*Diagrama: **Volver o llegar a otra.** A la izquierda, las dos homoclínicas del doble pozo; a la derecha, las dos heteroclínicas del péndulo.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#05-diagrama-10))

Las conexiones entre sillas son frágiles: basta un rozamiento, por pequeño que sea, para romperlas, porque $E$ deja de ser constante y la órbita que sale de la silla ya no vuelve con la misma energía. Cómo se cortan esas variedades bajo un forzamiento periódico es una puerta al caos del [cap. 12](https://aaramirez.github.io/mate-sistemas-dinamicos/12-fractales-y-atractores-extranos.html); las homoclínicas que aparecen al mover un parámetro son del [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html).

## Ejercicios

**Ejercicio 5.1** ★☆☆. Para $x''=-x+x^2$ escribe el sistema, halla una cantidad conservada, los puntos fijos y clasifica cada uno.

**Pista.** $V'(x)=x-x^2$. Mira el signo de $V''$ en cada punto fijo.

**Solución.** $x'=y$, $y'=-x+x^2$, con $E=\tfrac12y^2+\tfrac12x^2-\tfrac13x^3$. Puntos fijos $(0,0)$ y $(1,0)$. $V''(x)=1-2x$: en $0$ vale $1>0$ (mínimo de $E$: centro); en $1$ vale $-1<0$ (silla). La energía de la silla es $\tfrac16$.

**Ejercicio 5.2** ★☆☆. Comprueba que $H=x-\ln x+y-\ln y$ tiene un mínimo estricto en $(1,1)$ y concluye que es un centro de presas y depredadores.

**Pista.** Calcula el gradiente y el Hessiano.

**Solución.** $\nabla H=(1-1/x,\,1-1/y)$ se anula solo en $(1,1)$. El Hessiano es $\operatorname{diag}(1/x^2,1/y^2)$, definido positivo: mínimo estricto y punto crítico aislado. $(1,1)$ es el único punto fijo del cuadrante y $H$ se conserva: por el [Teorema 5.6](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-energia) es un centro.

**Ejercicio 5.3** ★★☆. Verifica que $x(t)=1-\tfrac32\operatorname{sech}^2(t/2)$ es la homoclínica de la silla $(1,0)$ del ejercicio 1.

**Pista.** Con $u=\operatorname{sech}^2(t/2)$, se tiene $u''=u-\tfrac32u^2$.

**Solución.** $x=1-\tfrac32u$, luego $x''=-\tfrac32u''=-\tfrac32u+\tfrac94u^2$. Y $-x+x^2=-1+\tfrac32u+1-3u+\tfrac94u^2=-\tfrac32u+\tfrac94u^2$. Coinciden. Si $t\to\pm\infty$, $u\to0$ y $x\to1$ con $x'\to0$; y en $t=0$, $x=-\tfrac12$, donde $V=\tfrac16$.

**Ejercicio 5.4** ★★☆. Demuestra que Euler simpléctico conserva el área exactamente y que Euler explícito la multiplica en cada paso por $1+h^2\cos q$ (péndulo).

**Pista.** Calcula el determinante de la matriz jacobiana de cada paso; el simpléctico es la composición de dos cizallas.

**Solución.** Euler: el jacobiano es $\begin{pmatrix}1&h\\-h\cos q&1\end{pmatrix}$, de determinante $1+h^2\cos q$. Simpléctico: $(q,p)\mapsto(q,p-h\operatorname{sen}q)$ tiene matriz triangular con unos en la diagonal, y $(q,p)\mapsto(q+hp,p)$ también. El determinante de la composición es $1\cdot1=1$; por el cambio de variables, el área se conserva.

**Ejercicio 5.5** ★★☆. Muestra que $x'=y-y^3$, $y'=-x-y^2$ es reversible y que el origen es un centro.

**Pista.** Reflexión $y\mapsto-y$; después, la matriz en el origen.

**Solución.** $f_1=y-y^3$ es impar en $y$ y $f_2=-x-y^2$ es par en $y$: reversible respecto de $(x,y)\mapsto(x,-y)$. La matriz en el origen es $\begin{pmatrix}0&1\\-1&0\end{pmatrix}$, con valores propios $\pm i$. Por el [Teorema 5.13](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-centro-reversible), centro.

**Ejercicio 5.6** ★★☆. Calcula el período de las oscilaciones pequeñas alrededor de $(1,0)$ en el doble pozo.

**Pista.** $V''(1)$ es la «constante del resorte».

**Solución.** $V''(x)=3x^2-1$ vale $2$ en $x=1$. La linealización es $u''=-2u$, con período $2\pi/\sqrt2=4{,}4429$. Para $x_0=1{,}02$ el laboratorio 5 da $4{,}4442$.

**Ejercicio 5.7** ★★★. Demuestra que en $x''+x^3=0$ la oscilación de amplitud $A$ tiene período $T(A)=C/A$ y expresa $C$ con $K$.

**Pista.** La energía es $A^4/4$; sustituye $x=Au$. Para la integral, prueba $u=\cos\psi$.

**Solución.** $x'^2=\tfrac12(A^4-x^4)$, así que $T=4\sqrt2\displaystyle\int_0^A\frac{dx}{\sqrt{A^4-x^4}}=\frac{4\sqrt2}A\int_0^1\frac{du}{\sqrt{1-u^4}}$. Con $u=\cos\psi$, $1-u^4=\operatorname{sen}^2\psi\,(1+\cos^2\psi)=\operatorname{sen}^2\psi\,(2-\operatorname{sen}^2\psi)$, y la integral es $\tfrac1{\sqrt2}K(1/\sqrt2)$. Luego $C=4K(1/\sqrt2)=7{,}416299$: la misma cifra que el período del péndulo a $90°$, porque allí $k=\operatorname{sen}45°=1/\sqrt2$.

**Ejercicio 5.8** ★★★. Demuestra que el péndulo con rozamiento $b>0$ no tiene órbitas periódicas que encierren una región del plano.

**Pista.** Si hubiera una, ¿qué le pasa al área de la región que encierra?

**Solución.** Sea $D$ la región encerrada por una órbita periódica. El flujo lleva la órbita en sí misma y, por continuidad y unicidad, $\varphi_tD=D$. Pero por el [Teorema 5.10](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html#sd05-liouville) con $\operatorname{div}\mathbf f=-b$, $\text{área}(\varphi_tD)=e^{-bt}\,\text{área}(D)<\text{área}(D)$ para $t>0$. Contradicción. (Las rotaciones en el cilindro no encierran un disco; hace falta la energía para descartarlas.)

**Ejercicio 5.9** ★★★. En un sistema reversible, demuestra que si $\mathbf x^*$ es asintóticamente estable, entonces $R\mathbf x^*$ es un repulsor (asintóticamente estable para $t\to-\infty$).

**Pista.** Usa $\varphi_t(R\mathbf x)=R\,\varphi_{-t}(\mathbf x)$.

**Solución.** Primero, $\mathbf f(R\mathbf x^*)=-R\mathbf f(\mathbf x^*)=0$. Sea $\mathbf y$ cerca de $R\mathbf x^*$ y $\mathbf x=R\mathbf y$, cerca de $\mathbf x^*$. Entonces $\varphi_{-t}\mathbf y=\varphi_{-t}(R\mathbf x)=R\,\varphi_t\mathbf x\to R\mathbf x^*$ si $t\to\infty$, porque $\mathbf x^*$ atrae. La estabilidad en sentido de Lyapunov se traslada igual, porque $R$ es lineal. Así $R\mathbf x^*$ repele en tiempo directo.

## Con la IA

### Prompt para la IA: Ayúdame a decidir si es un centro

```
Te voy a dar un sistema del plano con un punto fijo de valores propios imaginarios puros. Antes de responder, pídeme que busque una cantidad conservada o una simetría de inversión del tiempo. Revisa cada paso: que la cantidad no sea constante en un abierto, que el extremo sea estricto y aislado, y que la reflexión cumpla f(Rx) = −R f(x). Si nada sirve, ayúdame a pasar a polares, sin darme la respuesta.
```

### Prompt para la IA: Revisa mi cuenta del período

```
Calculé el período de una oscilación conservativa como una integral. Revisa los límites, el factor de simetría (cuatro cuartos o dos mitades) y la sustitución, y señala el primer error sin rehacer todo.
```

## La idea clave

Una cantidad que no cambia convierte una ecuación que no se puede resolver en un dibujo de curvas de nivel. Un extremo estricto garantiza un centro que la linealización solo sugería; una silla de la energía produce separatrices que dividen libración de rotación; y como la energía no se olvida, no hay atractores. Los hamiltonianos además conservan el área, y la reversibilidad da centros sin energía. **Si algo se conserva, las órbitas quedan atrapadas en sus curvas de nivel.**

## Pruébate

### Pruébate

- **¿Por qué se pide que la cantidad conservada no sea constante en ningún abierto?**
  Respuesta: Porque una constante se conservaría en cualquier sistema y la definición no diría nada.
- **¿Puede un sistema conservativo tener un punto fijo asintóticamente estable?**
  Respuesta: No: la cantidad conservada tendría que ser constante en toda su cuenca, que es un abierto.
- **¿Qué tipo de puntos fijos no degenerados tiene un hamiltoniano del plano?**
  Respuesta: Sillas (determinante del Hessiano negativo) y centros (positivo).
- **¿Cuánto cambia el área de una región en el péndulo con $b=0{,}2$ en $t=10$?**
  Respuesta: Se multiplica por $e^{-2}\approx0{,}135$.
- **¿Qué le pasa al período del péndulo al acercarse la amplitud a 180°?**
  Respuesta: Crece sin límite, de forma logarítmica.
- **¿Por qué un atractor puede existir en un sistema reversible?**
  Respuesta: Porque su espejo es un repulsor: la simetría intercambia ambos, y no exige conservar nada.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el corchete de Poisson y cómo dice cuándo una cantidad se conserva en un sistema hamiltoniano?
   Pista: busca «Poisson bracket conserved quantity Hamiltonian».
2. ¿Cómo se relaciona cada simetría de un sistema mecánico con una cantidad conservada (teorema de Noether)?
   Pista: busca «Noether theorem symmetry conservation law».
3. ¿Qué es el hamiltoniano modificado de un integrador simpléctico y por qué su energía no deriva?
   Pista: busca «backward error analysis symplectic integrators modified Hamiltonian».
4. ¿Qué afirma el teorema de Kolmogórov-Arnold-Moser (KAM) sobre las órbitas de un hamiltoniano casi integrable?
   Pista: busca «KAM theorem invariant tori».
5. ¿Cómo mide el método de Melnikov si una homoclínica forzada se corta a sí misma?
   Pista: busca «Melnikov method homoclinic tangle».

## Para saber más

### Para saber más

- [Pendulum (mechanics)](https://en.wikipedia.org/wiki/Pendulum_%28mechanics%29) · el período exacto, la integral elíptica y la separatriz, en inglés
- [Liouville's theorem (Hamiltonian)](https://en.wikipedia.org/wiki/Liouville%27s_theorem_%28Hamiltonian%29) · la conservación del volumen en el espacio de fases, en inglés
- [Hamiltonian system](https://en.wikipedia.org/wiki/Hamiltonian_system) · definición y ejemplos, en inglés
- [Reversible dynamics](https://en.wikipedia.org/wiki/Reversible_dynamics) · la reversibilidad temporal, en inglés
- [Homoclinic orbit](https://en.wikipedia.org/wiki/Homoclinic_orbit) · órbitas que salen de una silla y vuelven, en inglés
- [Symplectic integrator](https://en.wikipedia.org/wiki/Symplectic_integrator) · por qué y cómo conservan la estructura, en inglés
- [scipy.special.ellipk](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.ellipk.html) · la integral elíptica en SciPy (su argumento es k^2), en inglés
- [Problemas dinámicos en DifferentialEquations.jl](https://docs.sciml.ai/DiffEqDocs/stable/solvers/dynamical_solve/) · integradores simplécticos en Julia, en inglés
- [Algoritmos de dinámica molecular en GROMACS](https://manual.gromacs.org/current/reference-manual/algorithms/molecular-dynamics.html) · el integrador leap-frog en una simulación real, en inglés
- [REBOUND](https://rebound.readthedocs.io/en/latest/) · integradores para mecánica celeste, en inglés
- [Muestreo de Monte Carlo en Stan](https://mc-stan.org/docs/reference-manual/mcmc.html) · el muestreo hamiltoniano y el integrador leapfrog, en inglés
