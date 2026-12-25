---
titulo: "Del lineal al no lineal: linealización, Hartman-Grobman y variedades"
curso: "Sistemas dinámicos y caos"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Del lineal al no lineal: linealización, Hartman-Grobman y variedades

*Dos especies comen el mismo pasto. Según cuántos conejos y cuántas ovejas haya al principio, sobreviven unos u otras, y la frontera entre los dos destinos es una curva que pasa por un equilibrio donde nadie se queda. Para entender esa curva basta mirar de cerca: junto a casi todo punto fijo, un sistema no lineal se ve como su aproximación lineal. Este capítulo repasa la clasificación de los sistemas lineales del plano, define el jacobiano y los puntos hiperbólicos, demuestra que valores propios con parte real negativa dan estabilidad y enuncia (y prueba en una dimensión) el teorema de Hartman-Grobman, muestra cuándo la linealización no decide y calcula las variedades estable e inestable, las separatrices y las cuencas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un campo tiene conejos y ovejas. Los dos comen el mismo pasto, así que cada especie frena a la otra además de frenarse a sí misma. Empiezas con la mitad de cada una y al final solo quedan conejos; con unas ovejas más al principio, solo quedan ovejas. En medio hay un punto donde las dos poblaciones pueden quedarse quietas, pero cualquier empujón las saca. Ese punto y las curvas que pasan por él organizan todo el dibujo, y para hallarlas no hace falta resolver ninguna ecuación: basta aproximar el sistema por uno lineal cerca de cada equilibrio. La aproximación a veces dice la verdad completa y a veces nada; saber cuándo es el tema de este capítulo.

Se usa la leyenda del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html): punto estable lleno, repulsor (*repeller*, punto del que se alejan las órbitas) hueco, silla hueca con cruz y centro con un punto; la variedad estable va con guiones y la inestable, gruesa. El flujo se escribe $\varphi_t(\mathbf x)$ y un campo plano, $\mathbf x'=\mathbf f(\mathbf x)$, con $\mathbf x\in\mathbb R^2$.

## Repaso: el diagrama de traza y determinante (a fondo en «Ecuaciones diferenciales»)

> **Imagínalo así.** Antes de cruzar una ciudad con calles curvas, se aprende a leer el plano de una cuadrícula. Los sistemas lineales son la cuadrícula: se resuelven del todo y solo hay un puñado de dibujos posibles. Cerca de un punto, una ciudad curva se parece a una cuadrícula.

Un **sistema lineal** (*linear system*) del plano es $\mathbf x'=A\mathbf x$ con $A$ una matriz real de $2\times2$. El origen es siempre punto fijo, y el dibujo lo deciden los **valores propios** (*eigenvalues*, los $\lambda$ con $A\mathbf v=\lambda\mathbf v$ para un $\mathbf v\neq0$, el **vector propio**, *eigenvector*; ver [Álgebra lineal, valores propios](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html)). Cada par propio da una solución $e^{\lambda t}\mathbf v$. Los métodos de solución están en [Ecuaciones diferenciales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html); aquí solo se necesita el mapa.

Con la **traza** (*trace*) $\tau$ y el **determinante** (*determinant*) $\Delta$ de $A$,

$$
\lambda^2-\tau\lambda+\Delta=0,\qquad\lambda=\frac{\tau\pm\sqrt{\tau^2-4\Delta}}{2},\qquad\lambda_1\lambda_2=\Delta,\quad\lambda_1+\lambda_2=\tau .\tag{4.1}
$$

**Proposición 4.1** (clasificación por traza y determinante). Sea $A$ de $2\times2$.

- Si $\Delta<0$: valores propios reales de signos opuestos (**silla**, *saddle*).
- Si $\Delta>0$ y $\tau^2-4\Delta\ge0$: reales del mismo signo que $\tau$ (**nodo**, *node*; si $\tau^2=4\Delta$, nodo degenerado o **estrella**, *star node*, donde todas las direcciones son propias).
- Si $\Delta>0$ y $\tau^2-4\Delta<0$: un par complejo conjugado con parte real $\tau/2$: **foco** o espiral (*focus, spiral*) si $\tau\ne0$ y **centro** (*center*) si $\tau=0$.
- Si $\Delta=0$: un valor propio es cero y los puntos fijos no son aislados.

En nodos y focos, $\tau<0$ da estabilidad y $\tau>0$ inestabilidad.

**Demostración · [Proposición 4.1](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-clasif).** Todo sale de [(4.1)](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#eq:sd04-caract). Si $\Delta<0$, el discriminante $\tau^2-4\Delta$ es positivo y el producto de las raíces es negativo. Si $\Delta>0$ y las raíces son reales, tienen el mismo signo (su producto es positivo), que es el de su suma $\tau$. Si el discriminante es negativo, las raíces son $\tau/2\pm i\sqrt{4\Delta-\tau^2}/2$. Si $\Delta=0$, $\lambda=0$ es raíz y existe $\mathbf v\ne0$ con $A\mathbf v=0$: toda la recta $\mathbb R\mathbf v$ son puntos fijos. $\blacksquare$

∎

*Diagrama: **El plano de traza y determinante.** Debajo del eje, las sillas; encima, nodos y focos separados por la parábola $\Delta=\tau^2/4$; a la izquierda estables, a la derecha inestables, y en el semieje vertical los centros. Abajo, cinco retratos.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-1))

> **Laboratorio interactivo: Traza y determinante: arrastra la matriz por el diagrama y mira el retrato de fase cambiar de tipo**
>
> Arranca en la silla de conejos y ovejas, $\tau=-2$, $\Delta=-1$, con $\lambda=-1\pm\sqrt2$. Arrastra el punto por el plano $(\tau,\Delta)$ o usa los deslizadores, cruza la parábola y el eje $\tau=0$ y observa qué cambia en el retrato. Prueba las otras formas de la matriz: el mismo $(\tau,\Delta)$ da dibujos con formas distintas pero del mismo tipo.
>
> Arrastra el punto del primer dibujo o usa los deslizadores. Abajo, el retrato de fase de la matriz.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-1

**Ejemplo 4.2** (una matriz de la galería). Para $A=\begin{pmatrix}-1&-2\\-1&-1\end{pmatrix}$ se tiene $\tau=-2$ y $\Delta=(-1)(-1)-(-2)(-1)=-1<0$: es una silla, con $\lambda=-1\pm\sqrt2$, es decir $0{,}414214$ y $-2{,}414214$. Resolviendo $(A-\lambda I)\mathbf v=0$, el vector inestable es $(1,-1/\sqrt2)$ y el estable, $(1,1/\sqrt2)$. Las soluciones se acercan al origen por la dirección estable y se alejan por la inestable.

## El jacobiano y la linealización alrededor de un punto fijo

Sea $\mathbf x^*$ un punto fijo de $\mathbf x'=\mathbf f(\mathbf x)$, con $\mathbf f$ de clase $C^1$. Escribe $\mathbf x=\mathbf x^*+\mathbf u$. Como $\mathbf f(\mathbf x^*)=0$, la [regla de Taylor](https://aaramirez.github.io/mate-calculo-varias-variables/05-taylor-y-extremos.html) da

$$
\mathbf u'=A\mathbf u+\mathbf r(\mathbf u),\qquad A=D\mathbf f(\mathbf x^*),\qquad\frac{|\mathbf r(\mathbf u)|}{|\mathbf u|}\to0\ \text{si}\ \mathbf u\to0 .\tag{4.2}
$$

**Definición 4.3** (jacobiano y linealización). La matriz $D\mathbf f(\mathbf x^*)$ de derivadas parciales, $a_{ij}=\partial f_i/\partial x_j(\mathbf x^*)$, es el **jacobiano** (*Jacobian*) de $\mathbf f$ en $\mathbf x^*$. El sistema $\mathbf u'=A\mathbf u$ es su **linealización** (*linearization*).

El resto $\mathbf r$ no es un detalle: es todo lo no lineal. Si $\mathbf f$ es de clase $C^2$, además $|\mathbf r(\mathbf u)|\le C|\mathbf u|^2$ cerca de $0$. La pregunta del capítulo es: ¿cuándo el retrato de $\mathbf u'=A\mathbf u$ es el del sistema verdadero cerca de $\mathbf x^*$?

**Observación 4.4** (La galería). **Conejos y ovejas** (entran aquí; vuelven en el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) y el [cap. 14](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)): $x'=x(3-x-2y)$, $y'=y(2-x-y)$, con $x$ los conejos e $y$ las ovejas, en unidades reescaladas.

**Ejemplo 4.5** (los cuatro puntos fijos de conejos y ovejas). El jacobiano es

$$
D\mathbf f=\begin{pmatrix}3-2x-2y&-2x\\-y&2-x-2y\end{pmatrix}.
$$

Los puntos fijos salen de $x(3-x-2y)=0$ y $y(2-x-y)=0$: $(0,0)$, $(3,0)$, $(0,2)$ y $(1,1)$. Sus jacobianos, escritos por filas, son $[3,0;\,0,2]$, $[-3,-6;\,0,-1]$, $[-1,0;\,-2,-2]$ y $[-1,-2;\,-1,-1]$.

| Punto | $\lambda_1$, $\lambda_2$ | Tipo |
|---|---|---|
| $(0,0)$ | $3$, $2$ | nodo inestable |
| $(3,0)$ | $-3$, $-1$ | nodo estable |
| $(0,2)$ | $-1$, $-2$ | nodo estable |
| $(1,1)$ | $-1\pm\sqrt2$ | silla |

Sin resolver nada: el origen repele, cada especie sola es un **atractor** (*attractor*, punto al que tienden las órbitas cercanas; el [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) lo define con rigor) local y la coexistencia es una silla.

*Diagrama: **Cómo analizar un sistema plano.** Puntos fijos, jacobiano, clasificación, la pregunta de hiperbolicidad, isóclinas y variedades de las sillas.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-2))

Las **isóclinas** (*nullclines*) son las curvas donde una componente del campo se anula. En ellas las órbitas cruzan en vertical o en horizontal, y donde se cortan hay un punto fijo.

### Práctica (en la terminal): Jacobiano, puntos fijos y clasificación con SymPy

Vas a dejar que la computadora haga las cuentas del ejemplo y a dibujar las variedades. Usa la carpeta `dinamica` del [cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), con su módulo `dinamica.py`, y activa su entorno.

```
# Windows
cd $HOME\dinamica
.venv\Scripts\activate

# macOS y Linux
cd ~/dinamica
source .venv/bin/activate
```

1. Guarda este programa como `jacobiano.py` en esa carpeta y ejecútalo con `python jacobiano.py`.

```
"""Puntos fijos, jacobiano y clasificación con SymPy, y el retrato de fase con las variedades de la silla.

Uso: python jacobiano.py   (con dinamica.py en la misma carpeta)
"""
import sys

import matplotlib.pyplot as plt
import numpy as np
import sympy as sp
from scipy.integrate import solve_ivp

from dinamica import retrato

sys.stdout.reconfigure(encoding="utf-8")

x, y = sp.symbols("x y", real=True)
F = sp.Matrix([x * (3 - x - 2 * y), y * (2 - x - y)])
J = F.jacobian([x, y])
print("Jacobiano:", J)

def clasificar(A):
    tau, det = A.trace(), A.det()
    disc = tau**2 - 4 * det
    if det < 0:
        return "silla"
    if det == 0 or tau == 0:
        return "no hiperbólico o sin decidir"
    forma = "nodo" if disc >= 0 else "foco"
    return forma + (" estable" if tau < 0 else " inestable")

fijos = sorted(sp.solve(F, [x, y], dict=True), key=lambda p: (float(p[x]), float(p[y])))
for p in fijos:
    A = J.subs(p)
    print(f"\n({p[x]}, {p[y]}): {clasificar(A)}   traza = {A.trace()}, det = {A.det()}")
    for valor, _, vectores in A.eigenvects():
        v = vectores[0] / vectores[0].norm()
        print(f"   λ = {valor} = {float(valor):.6f}   v = ({float(v[0]):.4f}, {float(v[1]):.4f})")

# Dibujo: las órbitas y las variedades de la silla (1, 1)
numerico = sp.lambdify((x, y), [F[0], F[1]], "numpy")
f = lambda u: numerico(u[0], u[1])
ax = retrato(f, (0, 3.5), (0, 2.8), [(0.2, 0.1), (0.1, 0.2), (3.4, 0.6), (3.4, 2.6), (1.6, 2.7), (0.5, 2.7)], T=20)

def salir(t, u):  # se detiene al salir del recuadro
    return min(u[0] + 0.05, u[1] + 0.05, 4 - u[0], 3.5 - u[1])

salir.terminal = True
valores, vectores = np.linalg.eig(np.array(J.subs({x: 1, y: 1}), dtype=float))
for lam, v in zip(valores.real, vectores.real.T):
    T = 60 if lam > 0 else -60  # inestable hacia adelante, estable hacia atrás
    for signo in (1, -1):
        s = solve_ivp(lambda t, u: f(u), (0, T), np.array([1.0, 1.0]) + signo * 1e-5 * v,
                      events=salir, rtol=1e-9, atol=1e-11, max_step=0.05)
        ax.plot(s.y[0], s.y[1], "C3--" if lam < 0 else "C0", lw=2.5)
ax.plot([0, 3, 0, 1], [0, 0, 2, 1], "ko")
ax.set_title("Conejos (x) y ovejas (y): variedades de la silla")
plt.savefig("jacobiano.png", dpi=120)
plt.show()
```

2. Cambia el `2 * y` de la primera ecuación por `y / 2`, la segunda por `y * (2 - x / 2 - y)` y vuelve a ejecutarlo (ajusta el punto `{x: 1, y: 1}` y la lista `[0, 3, 0, 1], [0, 0, 2, 1]` a los nuevos equilibrios que imprima).

Con el programa sin cambios, la salida empieza así:

```
Jacobiano: Matrix([[-2*x - 2*y + 3, -2*x], [-y, -x - 2*y + 2]])

(0, 0): nodo inestable   traza = 5, det = 6
   λ = 2 = 2.000000   v = (0.0000, 1.0000)
   λ = 3 = 3.000000   v = (1.0000, 0.0000)

(0, 2): nodo estable   traza = -3, det = 2
   λ = -2 = -2.000000   v = (0.0000, 1.0000)
   λ = -1 = -1.000000   v = (-0.4472, 0.8944)

(1, 1): silla   traza = -2, det = -1
   λ = -1 + sqrt(2) = 0.414214   v = (-0.8165, 0.5774)
   λ = -sqrt(2) - 1 = -2.414214   v = (0.8165, 0.5774)
```

**Qué observar:** SymPy da los valores propios exactos; los vectores pueden salir con el signo cambiado respecto del texto, porque $\mathbf v$ y $-\mathbf v$ son la misma dirección. En la figura, la curva roja de guiones separa las órbitas que terminan en un eje de las que terminan en el otro.

## Puntos hiperbólicos y el teorema de Hartman-Grobman

**Definición 4.6** (punto fijo hiperbólico). $\mathbf x^*$ es **hiperbólico** (*hyperbolic*) si ningún valor propio de $D\mathbf f(\mathbf x^*)$ tiene parte real cero. En el plano: $\Delta\ne0$ y no se da a la vez $\Delta>0$, $\tau=0$.

Hiperbólico quiere decir que las direcciones se contraen o se estiran, ninguna es neutra. Por eso un resto pequeño no puede cambiar la conclusión. La primera prueba es la estabilidad. Recuerda que $\mathbf x^*$ es **estable** (*stable*) si toda órbita que empieza cerca se queda cerca, y **asintóticamente estable** (*asymptotically stable*) si además tiende a $\mathbf x^*$.

**Teorema 4.7** (estabilidad por la linealización). Si todos los valores propios de $A=D\mathbf f(\mathbf x^*)$ tienen parte real negativa, $\mathbf x^*$ es asintóticamente estable y las soluciones cercanas convergen exponencialmente.

La idea: construir una «energía» cuadrática que el sistema lineal disipa, y ver que el resto no alcanza para reponerla.

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-estab).** Traslada $\mathbf x^*$ a $0$, de modo que $\mathbf u'=A\mathbf u+\mathbf r(\mathbf u)$. La [forma de Jordan](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html) da constantes $C,\alpha>0$ con $\|e^{At}\|\le Ce^{-\alpha t}$, así que converge

$$
P=\int_0^\infty e^{A^{\mathsf T}t}e^{At}\,dt .
$$

$P$ es simétrica y $\mathbf u^{\mathsf T}P\mathbf u=\int_0^\infty|e^{At}\mathbf u|^2dt>0$ si $\mathbf u\ne0$. Además

$$
A^{\mathsf T}P+PA=\int_0^\infty\frac{d}{dt}\big(e^{A^{\mathsf T}t}e^{At}\big)dt=0-I=-I .
$$

Sea $V(\mathbf u)=\mathbf u^{\mathsf T}P\mathbf u$, con $\mu_m|\mathbf u|^2\le V\le\mu_M|\mathbf u|^2$ (menor y mayor valor propio de $P$; se llaman $\mu$ para no confundirlos con los $\lambda$ de $A$). A lo largo de las soluciones,

$$
V'=\mathbf u^{\mathsf T}(A^{\mathsf T}P+PA)\mathbf u+2\mathbf u^{\mathsf T}P\,\mathbf r(\mathbf u)\le-|\mathbf u|^2+2\mu_M|\mathbf u|\,|\mathbf r(\mathbf u)| .
$$

Por [(4.2)](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#eq:sd04-taylor) hay $\delta>0$ con $|\mathbf r(\mathbf u)|\le|\mathbf u|/(4\mu_M)$ si $|\mathbf u|\le\delta$; allí $V'\le-|\mathbf u|^2/2\le-V/(2\mu_M)$. Sea $c=\mu_m\delta^2$: el conjunto $\{V\le c\}$ está dentro del disco $|\mathbf u|\le\delta$. Una solución que empieza en él no puede salir, porque $V$ no crece mientras está dentro; en consecuencia existe para todo $t\ge0$. Integrando, $V(t)\le V(0)e^{-t/(2\mu_M)}$, y entonces

$$
|\mathbf u(t)|\le\sqrt{\mu_M/\mu_m}\;|\mathbf u(0)|\,e^{-t/(4\mu_M)} .\qquad\blacksquare
$$

∎

*Diagrama: **La prueba en un dibujo.** El disco donde el resto es chico, dentro una elipse $V\le c$ y una órbita que entra hacia $\mathbf x^*$ sin volver a salir.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-3))

Esta $V$ es una **función de Lyapunov** (*Lyapunov function*), tema del [cap. 8](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html). Si algún valor propio tiene parte real positiva, el punto es inestable (Perko, sección 2.9). En la galería, $(3,0)$ y $(0,2)$ son asintóticamente estables.

La estabilidad es solo una parte: el teorema siguiente dice que se conserva **todo el retrato**.

**Teorema 4.8** (Hartman-Grobman). Sea $\mathbf f$ de clase $C^1$ y $\mathbf x^*$ un punto fijo hiperbólico, con $A=D\mathbf f(\mathbf x^*)$. Hay entornos $U$ de $\mathbf x^*$ y $W$ de $0$ y un **homeomorfismo** (*homeomorphism*, una aplicación continua con inversa continua) $h:U\to W$, con $h(\mathbf x^*)=0$, tal que

$$
h(\varphi_t(\mathbf x))=e^{At}h(\mathbf x)
$$

mientras la órbita siga en $U$. Se dice que el flujo es **topológicamente conjugado** (*topologically conjugate*) a su linealización.

La demostración general está en Hartman, Grobman o Perko (sección 2.8). Observa qué promete y qué no: un homeomorfismo lleva órbitas en órbitas respetando el sentido del tiempo, pero **no** tiene por qué ser derivable; si lo fuera, con inversa derivable, sería un **difeomorfismo** (*diffeomorphism*). No conserva ángulos, formas ni velocidades de aproximación. La prueba en dimensión 1 muestra de dónde sale $h$.

**Proposición 4.9** (Hartman-Grobman en la recta). Si $f$ es $C^1$, $f(0)=0$ y $a=f'(0)\ne0$, entonces cerca de $0$ el flujo de $x'=f(x)$ es conjugado al de $x'=ax$.

**Demostración · [Proposición 4.9](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-hg1).** Basta el caso $a<0$ (si $a>0$, se invierte el tiempo). Hay $\delta>0$ tal que $f<0$ en $(0,\delta]$, $f>0$ en $[-\delta,0)$ y $|f(x)|\le2|a|\,|x|$ en $[-\delta,\delta]$. Para $x\in(0,\delta]$ sea $T(x)=\int_\delta^xds/f(s)\ge0$, el tiempo que tarda la solución que sale de $\delta$ en llegar a $x$. Como $|f(s)|\le2|a|s$, $T(x)\ge\frac1{2|a|}\ln(\delta/x)\to\infty$ si $x\to0^+$. Define

$$
h(x)=\delta\,e^{aT(x)}\quad(x>0),\qquad h(0)=0,
$$

y de modo simétrico $h(x)=-\delta e^{aT_-(x)}$ para $x<0$, con $T_-(x)=\int_{-\delta}^xds/f(s)$. Como $a<0$ y $T\to\infty$, $h$ es continua en $0$. Fuera de $0$ es derivable con $h'(x)=a\,h(x)/f(x)>0$, porque $ah$ y $f$ tienen el mismo signo. Así $h$ es estrictamente creciente, con $h(\pm\delta)=\pm\delta$: es un homeomorfismo de $[-\delta,\delta]$.

Conjugación: para $t\ge0$ y $x>0$, la solución desde $x$ sigue en $(0,\delta]$ y el tiempo desde $\delta$ hasta $\varphi_t(x)$ es $T(x)+t$. Luego $h(\varphi_t(x))=\delta e^{a(T(x)+t)}=e^{at}h(x)$. Con $x<0$ es igual, y para $t<0$ vale mientras la órbita siga en el intervalo. $\blacksquare$

∎

**Ejemplo 4.10** (un nodo y un foco son conjugados). Sean el nodo $\mathbf x'=-\mathbf x$ y el foco $\mathbf x'=B\mathbf x$, con $B=\begin{pmatrix}-1&-1\\1&-1\end{pmatrix}$. En polares $(\rho,\theta)$, los flujos son $(\rho e^{-t},\theta)$ y $(\rho e^{-t},\theta+t)$. La aplicación $h(\rho,\theta)=(\rho,\theta-\ln\rho)$, con $h(0)=0$, es continua e invertible, y

$$
h(\rho e^{-t},\theta)=(\rho e^{-t},\theta-\ln\rho+t),
$$

que es el flujo del foco aplicado a $h(\rho,\theta)$. Topológicamente, nodo y foco estables son lo mismo; en el dibujo, muy distintos. $h$ no es derivable en $0$: enrolla infinitas vueltas.

*Diagrama: **Un homeomorfismo, no un difeomorfismo.** Los rayos del nodo se convierten en las espirales del foco con $h(\rho,\theta)=(\rho,\theta-\ln\rho)$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-4))

En el plano, por tanto, hay tres clases hiperbólicas: atractores, repulsores y sillas, según cuántos valores propios tienen parte real negativa (dos, ninguno o uno). Es la clasificación topológica de los sistemas lineales hiperbólicos, que se cita sin demostrar (Perko, sección 2.8); junto con Hartman-Grobman, cada punto hiperbólico queda en una de las tres.

> **Laboratorio interactivo: Zoom al punto fijo: compara el sistema no lineal con su linealización a distintas escalas**
>
> La ventana tiene radio $r$ alrededor del punto fijo y se amplía para llenar el dibujo. Elige un punto, sube el zoom y compara las órbitas continuas (no lineales) con las de guiones (lineales). La lectura da el máximo del error relativo $|\mathbf f(\mathbf x^*+\mathbf u)-A\mathbf u|/|\mathbf u|$ en $|\mathbf u|=r$; en la silla $(1,1)$ vale $1{,}813958$ con $r=1$ y $0{,}181396$ con $r=0{,}1$. Prueba también el centro dudoso, que no es hiperbólico.
>
> Sube el deslizador para acercarte. La ventana se amplía, así que la linealización se ve siempre igual: lo que cambia es el sistema no lineal.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-2

*Diagrama: **Acercarse endereza.** La silla $(1,1)$ de conejos y ovejas a dos escalas, con su linealización en guiones.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-5))

## Cuando la linealización falla: centros y casos no hiperbólicos

Si $\mathbf x^*$ no es hiperbólico, el resto $\mathbf r$, por pequeño que sea, puede decidirlo todo. El caso clásico es el centro lineal.

**Observación 4.11** (La galería). **El centro dudoso** (entra aquí; vuelve en el [cap. 7](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html)): $x'=-y+ax(x^2+y^2)$, $y'=x+ay(x^2+y^2)$, con $a$ constante.

**Proposición 4.12** (el centro dudoso). Para todo $a$, la linealización en el origen es el centro $\begin{pmatrix}0&-1\\1&0\end{pmatrix}$. El sistema no lineal es un foco estable si $a<0$, un centro si $a=0$ y un foco inestable si $a>0$.

**Demostración · [Proposición 4.12](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-centro).** Los términos con $a$ son cúbicos y no tocan las derivadas en $0$. En polares, con $\rho\rho'=xx'+yy'$ y $\rho^2\theta'=xy'-yx'$,

$$
\rho\rho'=a\rho^4\ \Rightarrow\ \rho'=a\rho^3,\qquad\theta'=1 .
$$

Se separan variables: $\rho(t)=\rho_0/\sqrt{1-2a\rho_0^2t}$. Si $a<0$, $\rho\to0$ con $\theta$ creciendo sin parar (espiral hacia dentro). Si $a=0$, $\rho=\rho_0$. Si $a>0$, $\rho$ crece y escapa a infinito en $t^*=1/(2a\rho_0^2)$. $\blacksquare$

∎

*Diagrama: **Misma linealización, tres destinos.** Retratos con $a<0$, $a=0$ y $a>0$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-6))

> **Laboratorio interactivo: El centro dudoso: el término que la linealización no ve**
>
> Mueve $a$ y la distancia inicial $\rho_0$. El círculo en guiones es lo que predice la linealización. Con $a=-0{,}1$ y $\rho_0=1$, $\rho(10)=0{,}577350$. Pulsa «Animar» y compara lo lento de esta espiral con la contracción exponencial de un foco lineal.
>
> Con cualquier valor de a la linealización en el origen es la misma rotación.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-3

Dos detalles. Primero, con $a<0$ el origen es asintóticamente estable aunque el [Teorema 4.7](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-estab) no se aplique: la convergencia es como $1/\sqrt t$. Segundo, en casos como este la linealización no se **equivoca**: solo no sabe. Otros casos no hiperbólicos, con $\Delta=0$: $x'=x^2$, $y'=-y$ es un punto semiestable (una silla-nodo, como en el [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html)), y $x'=\mp x^3$, $y'=-y$ es estable o silla según el signo, con la misma linealización.

Para que un centro sea seguro hacen falta razones propias del sistema, como una cantidad que se conserva o una simetría de inversión del tiempo: son el tema del [cap. 5](https://aaramirez.github.io/mate-sistemas-dinamicos/05-sistemas-conservativos.html).

## Las variedades estable e inestable y el teorema de la variedad

**Definición 4.13** (variedades estable e inestable). Para un punto fijo $\mathbf x^*$,

$$
W^s(\mathbf x^*)=\{\mathbf x:\varphi_t(\mathbf x)\to\mathbf x^*\ \text{si}\ t\to\infty\},\qquad W^u(\mathbf x^*)=\{\mathbf x:\varphi_t(\mathbf x)\to\mathbf x^*\ \text{si}\ t\to-\infty\},
$$

la **variedad estable** (*stable manifold*) y la **inestable** (*unstable manifold*). Son conjuntos invariantes.

En un sistema lineal con silla son dos rectas: los espacios propios $E^s$ (estable) y $E^u$ (inestable). En el no lineal se curvan.

**Teorema 4.14** (de la variedad estable). Sea $\mathbf f$ de clase $C^k$ ($k\ge1$) y $\mathbf x^*$ una silla del plano. En un entorno $U$ de $\mathbf x^*$, los puntos cuya órbita futura se queda en $U$ y tiende a $\mathbf x^*$ forman una curva $C^k$ que pasa por $\mathbf x^*$ y es **tangente** a $E^s$; lo mismo para el pasado, tangente a $E^u$. $W^s$ y $W^u$ completas se obtienen dejando fluir esas curvas locales.

Se enuncia sin demostración (Perko, sección 2.7; vale en cualquier dimensión). Un ejemplo donde se calcula a mano:

**Ejemplo 4.15** (una variedad exacta). Sea $x'=-x$, $y'=y+x^2$. El origen es una silla con $E^s$ el eje $x$ y $E^u$ el eje $y$. Se resuelve: $x=x_0e^{-t}$, y $y'-y=x_0^2e^{-2t}$ da

$$
y(t)=\Big(y_0+\frac{x_0^2}{3}\Big)e^{t}-\frac{x_0^2}{3}e^{-2t}.
$$

Hacia el futuro, $y\to0$ exactamente si $y_0=-x_0^2/3$: $W^s$ es la parábola $y=-x^2/3$, tangente al eje $x$. Hacia el pasado, $x\to0$ solo si $x_0=0$: $W^u$ es el eje $y$. Además $(y+x^2/3)'=y+x^2/3$: el signo de $y+x^2/3$ no cambia a lo largo de una órbita.

*Diagrama: **Una variedad que se ve.** $W^s$ es $y=-x^2/3$ (guiones), tangente a $E^s$ en el origen; $W^u$, el eje $y$.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-7))

Como las órbitas no se cruzan ([cap. 1](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html), por la unicidad), ninguna atraviesa $W^s$ ni $W^u$: las variedades son barreras. Para calcularlas cuando no hay fórmula se usa que son órbitas. Se sale a una distancia $\varepsilon$ de la silla sobre un vector propio: para $W^u$ se integra **hacia adelante** y para $W^s$ **hacia atrás**, donde la dirección estable pasa a ser la que se aleja. Integrar $W^s$ hacia adelante sería inútil: cualquier error crece como $e^{\lambda_ut}$ y la órbita se escapa de la curva.

*Diagrama: **Calcular las variedades de una silla.** Vectores propios, semillas a distancia $\varepsilon$ e integrar hacia adelante (inestable) o hacia atrás (estable).* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-8))

## Separatrices y cuencas de atracción

**Definición 4.16** (cuenca de atracción y separatriz). Si $\mathbf x^*$ es asintóticamente estable, su **cuenca de atracción** (*basin of attraction*) es $B(\mathbf x^*)=\{\mathbf x:\varphi_t(\mathbf x)\to\mathbf x^*\}$. Una **separatriz** (*separatrix*) es una órbita, o la curva que forman varias, que separa zonas de comportamiento distinto.

**Proposición 4.17** (las cuencas son abiertas e invariantes). $B(\mathbf x^*)$ es un conjunto abierto e invariante.

**Demostración · [Proposición 4.17](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-abierta).** Invariante: $\varphi_t(\varphi_s\mathbf x)=\varphi_{t+s}\mathbf x$, así que el límite en $t\to\infty$ no cambia. Abierta: por la estabilidad asintótica hay un disco $D$ alrededor de $\mathbf x^*$ contenido en $B(\mathbf x^*)$. Si $\mathbf x\in B(\mathbf x^*)$, hay $T$ con $\varphi_T(\mathbf x)$ en el interior de $D$. Como $\varphi_T$ es continua respecto de la condición inicial, $\varphi_T(\mathbf y)\in D$ para todo $\mathbf y$ cerca de $\mathbf x$, y entonces $\mathbf y\in B(\mathbf x^*)$. $\blacksquare$

∎

Esto tiene una consecuencia fuerte. Si dos cuencas son no vacías, no pueden cubrir toda una región conexa: dos abiertos disjuntos no vacíos no forman un conjunto [conexo](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html) (*connected*, de una sola pieza). Entre ellas queda una frontera de puntos que no van a ninguna de las dos, y en el plano esa frontera suele ser la variedad estable de una silla.

> **Laboratorio interactivo: Variedades: dibuja la variedad estable e inestable de una silla y mira cómo separan las cuencas**
>
> Arrastra el punto negro y sigue su órbita. En conejos y ovejas, las zonas de colores son las dos cuencas y la curva de guiones es $W^s$ de la silla. El sistema exacto permite comprobar que la curva calculada es $y=-x^2/3$. El tercero es un **interruptor de dos genes** (*toggle switch*, dos genes que se reprimen entre sí): $x'=\frac{3}{1+y^2}-x$, $y'=\frac{\alpha_2}{1+x^2}-y$; mueve $\alpha_2$ y mira qué pasa con la silla y con las cuencas.
>
> Arrastra el punto negro. La órbita puede acercarse a la variedad estable, pero no la cruza.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-4

**Observación 4.18** (La galería). **El interruptor de dos genes** (entra aquí): $x'=\dfrac{3}{1+y^2}-x$, $y'=\dfrac{\alpha_2}{1+x^2}-y$, con $\alpha_2=3$: silla en $(1{,}213412;\,1{,}213412)$, con la diagonal como $W^s$.

En el interruptor, con $\alpha_2=3$, la simetría $x\leftrightarrow y$ hace invariante la diagonal, que es la $W^s$ de la silla $(1{,}213412;\,1{,}213412)$: el estado final dice qué gen quedó encendido. Es una memoria de un bit.

## Conejos contra ovejas: competencia y exclusión

Ahora se juntan las piezas. En $x'=x(3-x-2y)$, cada conejo baja la tasa de crecimiento de los conejos en $1$ y cada oveja en $2$; en $y'=y(2-x-y)$, los conejos frenan a las ovejas en $1$ y las ovejas entre sí en $1$. Los ejes son invariantes (si $x=0$, $x'=0$), así que las poblaciones nunca se vuelven negativas; y como $x'\le x(3-x)$ e $y'\le y(2-y)$, tampoco crecen sin límite.

Las isóclinas son $x=0$, $x+2y=3$ (donde $x'=0$), $y=0$ y $x+y=2$ (donde $y'=0$). La silla $(1,1)$ tiene $W^s$ que sale del origen y sigue hacia el infinito; calculada, pasa por $y=0{,}614814$ en $x=0{,}5$ y por $y=1{,}639331$ en $x=2$. Debajo ganan los conejos y arriba las ovejas:

| Comienzo $(x_0,y_0)$ | Destino |
|---|---|
| $(0{,}5;\,0{,}5)$, $(1{,}5;\,1)$, $(0{,}5;\,0{,}3)$ | $(3,0)$: ganan los conejos |
| $(1;\,1{,}5)$, $(0{,}3;\,0{,}5)$ | $(0,2)$: ganan las ovejas |

*Diagrama: **El retrato completo.** Isóclinas, cuatro puntos fijos, la variedad estable (guiones) que separa las dos cuencas y la inestable que las conecta.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-9))

La **exclusión competitiva** (*competitive exclusion*) es eso: cuando dos especies usan el mismo recurso y la competencia entre ellas es fuerte, una desaparece. Pero no es inevitable. El laboratorio generaliza las tasas cruzadas: $x'=x(3-x-ay)$, $y'=y(2-bx-y)$.

> **Laboratorio interactivo: Competencia: cambia las tasas de competencia y mira qué especie sobrevive según la condición inicial**
>
> Arranca en la galería, $a=2$, $b=1$, desde $(0{,}5;\,0{,}5)$. Mueve $a$ y $b$ y arrastra el comienzo. Busca los valores en que las dos especies conviven y los valores en que el destino ya no depende del comienzo.
>
> Arrastra el punto negro o usa los deslizadores. Punteadas, las isóclinas: donde una de las dos poblaciones no cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-lab-5

El equilibrio interior, cuando existe, es $x=\frac{3-2a}{1-ab}$, $y=\frac{2-3b}{1-ab}$. En $(3,0)$ los valores propios son $-3$ y $2-3b$; en $(0,2)$, $3-2a$ y $-2$. El signo de $2-3b$ y el de $3-2a$ dan los cuatro resultados:

*Diagrama: **Cuatro resultados de la competencia.** Coexistencia, **biestabilidad** (*bistability*: dos estados estables, según el comienzo) y las dos exclusiones.* ([ver el diagrama](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#04-diagrama-10))

Coexisten si la competencia cruzada es débil ($a<\tfrac32$ y $b<\tfrac23$). En las fronteras $a=\tfrac32$ o $b=\tfrac23$ un equilibrio deja de ser hiperbólico y los puntos chocan: es la bifurcación transcrítica del [cap. 3](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html). Que ninguna órbita oscile para siempre (no hay ciclos) se justifica en el [cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html).

> **En la práctica.** **Dónde se usa.** Los programas de continuación como MatCont y XPPAUT calculan jacobianos y variedades de modelos biológicos y de circuitos. En control, `python-control` ofrece [`linearize`](https://python-control.readthedocs.io/en/latest/generated/control.linearize.html) para obtener el modelo lineal de un robot o un dron alrededor de un punto de operación, y diseñar el controlador sobre él: el [Teorema 4.7](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-estab) garantiza que, si los **polos del lazo cerrado** (*closed-loop poles*, los valores propios del sistema ya con el controlador) tienen parte real negativa, el sistema real es estable cerca del punto. En biología sintética, el interruptor de Gardner, Cantor y Collins (2000) es un circuito de dos genes que se reprimen, con dos cuencas y una silla entre ellas.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Clasifica el origen para $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$, $B=\begin{pmatrix}1&-2\\1&-1\end{pmatrix}$ y $C=\begin{pmatrix}2&1\\3&0\end{pmatrix}$.

**Pista.** Calcula $\tau$, $\Delta$ y $\tau^2-4\Delta$.

**Solución.** $A$: $\tau=-3$, $\Delta=2$, disc. $1$: nodo estable ($-1$, $-2$). $B$: $\tau=0$, $\Delta=1$: centro. $C$: $\tau=2$, $\Delta=-3$: silla ($3$, $-1$).

**Ejercicio 4.2** ★☆☆. Calcula el jacobiano de conejos y ovejas en $(0,2)$ y sus vectores propios. ¿Por qué dirección llegan casi todas las órbitas cercanas?

**Pista.** El valor propio de menor módulo domina al final.

**Solución.** $D\mathbf f(0,2)=\begin{pmatrix}-1&0\\-2&-2\end{pmatrix}$. Para $\lambda=-1$: $-2v_1-v_2=0$, $\mathbf v=(1,-2)$. Para $\lambda=-2$: $\mathbf v=(0,1)$. La componente $e^{-2t}$ muere antes, así que casi todas las órbitas llegan tangentes a $(1,-2)$.

**Ejercicio 4.3** ★★☆. En el centro dudoso con $a=-0{,}1$ y $\rho_0=1$, ¿cuánto tarda $\rho$ en bajar a $0{,}1$? Compara con un foco lineal $\rho'=-0{,}1\rho$.

**Pista.** Usa la fórmula de $\rho(t)$.

**Solución.** $\rho^2=1/(1+0{,}2t)=0{,}01$ da $t=495$. En el foco lineal, $e^{-0{,}1t}=0{,}1$ da $t=10\ln10\approx23{,}03$. La estabilidad no hiperbólica es mucho más lenta.

**Ejercicio 4.4** ★★☆. Halla $W^s$ y $W^u$ del origen de $x'=x$, $y'=-y+x^2$.

**Pista.** Prueba con una parábola $y=cx^2$ invariante.

**Solución.** Sobre $y=cx^2$, $y'=2cxx'=2cx^2$, y también $-y+x^2=(1-c)x^2$. Así $2c=1-c$, $c=\tfrac13$. Sobre esa parábola $x'=x$: el punto tiende a $0$ cuando $t\to-\infty$, así que $W^u$ es $y=x^2/3$. El eje $y$ es invariante con $y'=-y$: es $W^s$.

**Ejercicio 4.5** ★★☆. Para $x'=-x$, $y'=y+x^2$, demuestra que $h(x,y)=(x,\,y+x^2/3)$ conjuga el flujo con el de su linealización.

**Pista.** Aplica $h$ a la solución explícita.

**Solución.** De la solución, $y(t)+x(t)^2/3=(y_0+x_0^2/3)e^t$ y $x(t)=x_0e^{-t}$. Luego $h(\varphi_t(x_0,y_0))=(x_0e^{-t},(y_0+x_0^2/3)e^t)=e^{At}h(x_0,y_0)$. $h$ es un difeomorfismo global (su inversa es $(x,y-x^2/3)$): aquí se puede pedir más que Hartman-Grobman.

**Ejercicio 4.6** ★★☆. En la competencia con $a=1$, $b=\tfrac12$, halla el equilibrio interior y clasifícalo.

**Pista.** El jacobiano en el interior es $\begin{pmatrix}-x&-ax\\-by&-y\end{pmatrix}$.

**Solución.** $x=\frac{1}{0{,}5}=2$, $y=\frac{0{,}5}{0{,}5}=1$. $D\mathbf f=\begin{pmatrix}-2&-2\\-0{,}5&-1\end{pmatrix}$: $\tau=-3$, $\Delta=1$, disc. $5$: nodo estable, $\lambda=(-3\pm\sqrt5)/2$, es decir $-0{,}381966$ y $-2{,}618034$. Las especies coexisten.

**Ejercicio 4.7** ★★★. Demuestra que en conejos y ovejas hay condiciones iniciales con $x,y>0$ que no van ni a $(3,0)$ ni a $(0,2)$.

**Pista.** El cuadrante abierto es conexo.

**Solución.** Sea $Q=\{x>0,y>0\}$, invariante. Las cuencas $B(3,0)$ y $B(0,2)$ son abiertas ([Proposición 4.17](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html#sd04-abierta)) y disjuntas (el límite es único), y ambas cortan a $Q$: contienen $(0{,}5;\,0{,}5)$ y $(1;\,1{,}5)$. Si cubrieran $Q$, $Q$ sería unión de dos abiertos disjuntos no vacíos, lo que contradice la conexidad. Por ejemplo, $(1,1)$ no está en ninguna.

**Ejercicio 4.8** ★★★. Demuestra que los flujos de $x'=-x$ y $x'=-2x$ son conjugados, pero no por un difeomorfismo.

**Pista.** Prueba con $h(x)=x|x|$; para lo segundo, deriva la conjugación en $x=0$.

**Solución.** $h(x)=x|x|$ es un homeomorfismo de $\mathbb R$ y $h(xe^{-t})=e^{-2t}x|x|$, que es el flujo de $x'=-2x$ desde $h(x)$. Si $g$ fuera un difeomorfismo con $g(xe^{-t})=e^{-2t}g(x)$, al derivar en $x=0$ (con $g(0)=0$, porque el punto fijo va al punto fijo) quedaría $e^{-t}g'(0)=e^{-2t}g'(0)$ para todo $t$, así que $g'(0)=0$, imposible para un difeomorfismo.

## Con la IA

### Prompt para la IA: Ponme a clasificar puntos fijos

```
Dame un sistema plano no lineal sencillo (dos ecuaciones polinómicas). Yo hallaré los puntos fijos, el jacobiano y el tipo de cada uno, y diré si Hartman-Grobman se aplica. Corrige cada paso y, si alguno es no hiperbólico, pídeme argumentar por qué la linealización no decide.
```

### Prompt para la IA: Dibujemos las variedades

```
Proponme un sistema con una silla. Describiré con palabras hacia dónde van W^s y W^u, cuál es la tangente en la silla y qué órbitas separan. Señala si mi descripción cruza alguna trayectoria o contradice la dirección del tiempo.
```

## La idea clave

Cerca de un punto fijo hiperbólico el sistema se ve como su linealización: la estabilidad se lee en el signo de las partes reales y el retrato, en el jacobiano. En las sillas, las variedades estable e inestable organizan el dibujo y separan las cuencas. En los puntos no hiperbólicos la linealización no decide. **Cerca de un punto fijo hiperbólico, el sistema no lineal se ve como su linealización.**

## Pruébate

### Pruébate

- **¿Qué signo de $\Delta$ da una silla?**
  Respuesta: Negativo: valores propios reales de signos opuestos.
- **¿Qué es un punto fijo hiperbólico?**
  Respuesta: Ningún valor propio del jacobiano tiene parte real cero.
- **¿Qué asegura Hartman-Grobman y qué no?**
  Respuesta: Una conjugación por un homeomorfismo cerca del punto; no conserva ángulos ni formas, y no vale sin hiperbolicidad.
- **¿Cómo se calcula $W^s$ de una silla?**
  Respuesta: Saliendo a distancia $\varepsilon$ sobre el vector estable e integrando hacia atrás.
- **En el centro dudoso, ¿qué dice la linealización con $a<0$?**
  Respuesta: Nada sobre la estabilidad: es un centro lineal, pero el sistema es un foco estable.
- **¿Puede una órbita cruzar $W^s$?**
  Respuesta: No: $W^s$ está formada por órbitas y las órbitas no se cruzan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la variedad central y cómo permite decidir la estabilidad cuando hay valores propios con parte real cero?
   Pista: busca «center manifold theorem».
2. ¿Cuándo se puede pedir que la conjugación sea derivable, y qué son las resonancias entre valores propios?
   Pista: busca «Sternberg linearization theorem resonance».
3. ¿Cómo se calculan variedades inestables de dimensión dos, por ejemplo en el sistema de Lorenz?
   Pista: busca «computing two-dimensional invariant manifolds Krauskopf Osinga».
4. ¿Qué experimentos con protozoos llevaron a Gause al principio de exclusión competitiva?
   Pista: busca «Gause Paramecium experiments».

## Para saber más

### Para saber más

- [Hartman–Grobman theorem](https://en.wikipedia.org/wiki/Hartman%E2%80%93Grobman_theorem) · el enunciado y sus hipótesis, en inglés
- [Stable manifold theorem](https://en.wikipedia.org/wiki/Stable_manifold_theorem) · variedades estable e inestable, en inglés
- [Competitive Lotka–Volterra equations](https://en.wikipedia.org/wiki/Competitive_Lotka%E2%80%93Volterra_equations) · el modelo de competencia con más especies, en inglés
- [Competitive exclusion principle](https://en.wikipedia.org/wiki/Competitive_exclusion_principle) · la exclusión en ecología, en inglés
- [Synthetic biological circuit](https://en.wikipedia.org/wiki/Synthetic_biological_circuit) · los circuitos genéticos, entre ellos los interruptores de dos estados, en inglés
- [Jacobiano en SymPy](https://docs.sympy.org/latest/modules/matrices/matrices.html) · matrices, jacobian y valores propios, en inglés
- [solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · los integradores de SciPy, en inglés
