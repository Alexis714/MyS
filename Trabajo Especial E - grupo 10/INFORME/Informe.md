# Trabajo Práctico Especial
# Modelos y Simulación

### Grupo 10 :

- Manu saharrea 

- Alexis Ortiz


# Índice

- [Resumen](#resumen)
- [Descripción teórica de los generadores](#descripción-teórica-de-los-generadores)
    - [Generador congruencial lineal](#generador-congruencial-lineal-lcg)

    - [XORShift (64 bits)](#xorshift-64-bits)

    - [Mernesse Twister MT19937](#mersenne-twister-mt19937)
- [Descripción del problema de simulación](#descripción-del-problema-de-simulación)
- [Metodología](#metodología)

    - [Detalles de la implementación](#detalles-de-la-implementación)

    - [Test realizados](#test-realizados)

    - [Herramientas utilizadas](#herramientas-utilizadas)

    - [Cantidad de repeticiones](#cantidad-de-repeticiones)

    - [Criterios de comparación](#criterios-de-comparación)

- [Resultados](#resultados)

    - [Resultados de los tests sobre las propiedades de los generadores](#resultados-de-los-tests-sobre-las-propiedades-de-los-generadores)

    - [Resultados de la aplicación de generadores en el método de Monte Carlo para la estimación de la integral utilizando 5000 simulaciones y 10.000 muestras](#resultados-de-la-aplicación-de-generadores-en-el-método-de-monte-carlo-para-la-estimación-de-la-integral-utilizando-5000-simulaciones-y-10000-muestras)

    - [Distribución de las estimaciones obtenidas en 1000 simulaciones y 10000 muestras](#distribución-de-las-estimaciones-obtenidas-en-1000-simulaciones-y-10000-muestras)

    - [Análisis comparativo entre generadores](#análisis-comparativo-entre-generadores)

- [Conclusiones](#conclusiones)

    - [Tests sobre las propiedades de los generadores](#tests-sobre-las-propiedades-de-los-generadores)

    - [Impacto del generador en la estimación de la integral](#impacto-del-generador-en-la-estimación-de-la-integral)

    - [Recomendaciones para simulaciones futuras](#recomendaciones-para-simulaciones-futuras)

    - [Limitaciones de estudio](#limitaciones-de-estudio)


## Resumen

En este trabajo especial, se plantea como objetivo el estudio de distintos métodos de generación de números pseudoaleatorios uniformes mediante la resolución de un problema concreto de simulación.

¿Que problema se aborda en este TP?

El problema consiste en estimar una integral mediante el método de "Monte Carlo", integral que representa el valor esperado del cuadrado de la suma de cinco variables independientes uniformes.
La resolución del problema se llevará a cabo mediante el uso de 3 generadores distintos para obtener puntos aleatorios en el hipercubo [0,1]^5.
Esto implica diferencias en la variabilidad de los resultados, diferencias que serán analizadas teniendo como foco los siguientes puntos:

- El valor estimado de la integral y el error cuadrático medio del estimador respecto al valor teórico.

- La varianza de las estimaciones.

- La distribución de las estimaciones obtenidas en múltiples ejecuciones.

- La eficiencia del generador en función del tamaño de la muestra.


¿Que generadores elegimos?

- Generador congruencial lineal (LCG), con a = 16807, c = 0, m = 2^31−1.

- XORShift (64 bits).

- Mersenne Twister (MT19937).

## Descripción teórica de los generadores

### Generador congruencial lineal (LCG)

Es un método de generación de números pseudoaleatorios (uno de los más antiguos y conocidos) cuya particularidad es que la secuencia de dichos números se calcula mediante una función lineal partiendo de una semilla X0.

**Fórmula :** 

$$ X_{n+1} = a \cdot X_n + c \pmod{m} $$

**Parámetros :**
- **Módulo :** En este caso particular, vamos a tomar como módulo 2^31 - 1, por lo general este número nos indica el período de nuestro generador (Decimos en general, porque realmente es el período máximo que puede tener el generador con los parámetros bien seleccionados).

- **Multiplicador :** En este caso particular, vamos a tomar como multiplicador 16807, este número también tiene relevancia a la hora de conseguir el período máximo del generador, ya que debe cumplir la condición de ser raíz primitiva de 2^31 - 1.

- **Incremento :**  En este caso particular, vamos a tomar como incremento 0, este número tiene relevancia ya que, no solo evita problemas si X0 = 0, sino que también, si es elegido correctamente, logra que el generador sea completo.

- **Semilla :** Es el punto de partida de la secuencia de números pseudoaleatorios, en este caso al ser un generador multiplicativo, proporcionaremos una que sea distinta de 0 y que sea menor a 2^31 - 1.

Esta eleccion de parametros en un LCG, se conoce como el **"Minimal Standard"** de Park y Miller, propuesto en 1988.

¿Por qué Minimal Standard?, porque representa el mínimo aceptable de calidad que un generador debería tener para ser útil científicamente, proporcionando una base segura: **si vas a usar un generador congruencial este es el más sencillo que aún cumple con requisitos estadísticos razonables**. 

**Características estadísticas :**
- **Período máximo :** El generador puede producir casi 2.1 mil millones valores diferentes.

- **Distribución uniforme en una dimensión :** Los números pseudoaleatorios generados están bien distribuidos en el intervalo (0,1) al normalizarlos dividiendo por **(2^31 - 1)**.

- **Valores correlacionados en múltiples dimensiones :** En dimensiones más altas, los puntos tienden a caer sobre hiperplanos.

**Ventajas :**
- Su **implementación es sencilla**, se consigue con una sola multiplicación y un módulo.

- **Extremadamente rápido** en la práctica, ideal para entornos con recursos limitados.

- Es un generador **reconocido históricamente**, por lo tanto es fiable y robusto.

**Desventajas :**

- Al ser un generador conocido como el estándar mínimo, no va a sobresalir en pruebas estadísticas modernas.

### XORShift (64 bits)

También llamado generador de registros de desplazamiento, es un método de generación de números pseudoaleatorios cuya particularidad recae en el uso de la operación XOR (OR exclusivo) sobre una representación binaria del anterior número en la secuencia desplazado en bits, todo esto partiendo de una semilla X0.

**Fórmula :**

$$ x = x \oplus (x \ll a) \\
x = x \oplus (x \gg b) \\
x = x \oplus (x \ll c) $$

**Parámetros :**

Estos dependen de la cantidad de bits sobre los que trabajemos, nosotros elegimos el de 64 bits ya que provee una implementación simple y para el uso que le vamos a dar en este trabajo tiene un desempeño aceptable.

Para el XORShift que vamos a emplear, los valores son los siguientes:

- **Valor de a :** 13

- **Valor de b :** 7

- **Valor de c :** 17

Cada uno indica un desplazamiento utilizado en las operaciones de bits.
La elección de estos números no fue arbitraria, fue un trabajo realizado por **George Marsaglia** quien introdujo el generador en un paper del año 2003. En él, analizó muchas combinaciones para distintos tamaños de enteros y eligió aquellas que:

- Maximizan el período.

- Mantienen la secuencia sin ciclos cortos.

- Tienen buenas propiedades estadísticas.

Llegando así a la combinación anterior que demostró un buen rendimiento en suites de pruebas estadísticas como TestU01 (BigCrush, SmallCrush, etc), que están diseñadas para detectar fallas en los generadores de números pseudoaleatorios.

Es importante recalcar también el uso de la semilla, que tiene el mismo propósito que en el generador anterior, emplearemos uno distinto de 0 debido a la desventaja que se mencionará posteriormente.

**Características estadísticas :**

- **Período máximo :** XORShift mediante el diseño de los parámetros busca que el generador tenga un período máximo largo, que corresponda con la cantidad de bits empleados por el generador, en este caso **2^64 - 1**.

- **Buenas propiedades de aleatoriedad :**
    - Los valores generados se distribuyen uniformemente en el rango (0 a 2^64 − 1).

    - Los parámetros aseguran que todos los bits del estado interno contribuyan con el valor siguiente, esto evita que se sigan patrones predecibles.

**Ventajas :**

- **Extremadamente rápido**, solo utiliza operaciones XOR y desplazamientos, que son muy eficientes en hardware.

- Su **implementación es muy sencilla**, requiere pocas líneas de código.

- Es muy **adecuado para simulaciones rápidas** que requieren incluso millones de valores.

**Desventajas :**

- Semillas con muchos ceros o patrones simples pueden producir secuencias deficientes. **Nunca debe iniciarse con 0**.

- Inadecuado en actividades donde la calidad de la aleatoriedad es crucial.

### Mersenne Twister (MT19937).

Es un método de generación de números pseudoaleatorios cuya particularidad radica en el uso de un "registro de desplazamiento lineal generalizado torcido" (TGFSR), que se basa en operaciones de desplazamiento y combinación lineal junto con una transformación llamada "twisting" (por eso torcido) que permite alcanzar el período máximo **2^19937 − 1**.
Por último, incorpora un proceso de "tempering" que mejora las propiedades estadísticas de la secuencia generada.

**Fórmula :**

Este algoritmo es más complejo que los anteriores dos, por lo que explicaré las diferentes secciones del algoritmo junto con el respectivo propósito de cada una.

1. **Inicialización del estado :** Construimos un vector de 624 enteros.

2. **Aplicar Twist:** Se realiza una **mezcla** de bits más significativos y menos significativos de números consecutivos dentro del vector, luego se toma ese resultado y se vuelve a realizar otra mezcla con un elemento del estado que está separado en una distancia particular.

3. **Realizar Tempering:** Similar a lo que se realiza en XORShift, utilizando operaciones XOR y desplazamientos sobre el número para introducir **no linealidad** en la salida, y ayudando a su equidistribución en altas dimensiones.

**Parámetros :**

- **Palabras de estado :** El anteriormente mencionado vector de 624 enteros, es un estado interno de palabras de 32 bits.

- **Constantes de transformación :**
    - **Twist :**
        - **Lower_mask :** 0x7FFFFFFF, enmascara los 31 bits menos significativos.

        - **Upper_mask :** 0x80000000, enmascara el bit más significativo.

        - **m :** 397, indica el desplazamiento dentro del estado que tenemos que hacer, para hallar el número que vamos a combinar utilizando la mezcla que realizamos entre un número del estado y su siguiente.

        - **a :** 0x9908B0DF, constante de mezcla que se utiliza cuando el bit menos significativo de la palabra combinada es 1.

        - **n :** 624, el tamaño del estado mencionado con anterioridad.
    - **Tempering :**

        - **Desplazamientos :** Emplea 7 y 15 para los desplazamientos de la
        izquierda y 11 y 18 para los desplazamientos de la derecha.
            El orden es : desplaza 11 a la derecha, 7 a la izquierda, 15 a la izquierda y 18 a la derecha.
        - **Mascaras de mezcla :** 0x9D2C5680 y 0xEFC60000. 
            Estas máscaras se utilizan en operaciones AND después de ciertos desplazamientos para introducir una no linealidad adicional y mejorar la calidad de la mezcla de bits.
    
Todos estos parámetros son fijos de la versión MT19937, creada por Makoto Matsumoto y Takuji Nishimura en 1997. Como dato interesante, el algoritmo se llama así debido a que su período es el número primo de Mersenne.

**Características estadísticas :**

- **Período extremadamente largo :**  Genera una cantidad de valores equivalente a 2^19937 - 1.

- **Equidistribución en altas dimensiones :** Diseñado para ser equidistribuido en 623 dimensiones.

**Ventajas :**

- Mersenne Twister pasa la mayoría de las pruebas estadísticas estándar para la aleatoriedad.

- Tiene baja correlación entre los bits generados y produce secuencias con apariencia altamente aleatoria.

- Es rápido y eficiente.

**Desventajas :**

- Es bastante complejo de implementar y entender.

- Inicialización costosa.

- Emplea gran cantidad de memoria.

## Descripción del problema de simulación

**Definición de la integral :**

$$ \int_{[0,1]^5}^{} (\sum_{i = 1}^{5} x_{i})^2 dx_1 ... dx_5 $$


Como se menciona en el resumen, esta integral representa el valor esperado del cuadrado de la suma de cinco variables independientes uniformes.

**Valor teórico de referencia :**

Teniendo en cuenta lo mencionado anteriormente, podemos obtener el valor teórico calculando la esperanza sobre la sumatoria al cuadrado dentro de la integral.

$$\mathbb{E} \left[(\sum_{i = 1}^{5} x_{i})^2 \right]$$

Obteniendo :

`Valor teórico = 6.6667 ` 

## Metodología 

### Detalles de la implementación

Partamos primero de la semilla que elegimos :

$$ \text{Seed} = 123456789 $$

Esta elección se hizo en base a una investigación sobre semillas usualmente utilizadas para generadores de números pseudoaleatorios, y a las restricciones impuestas por cada uno de estos, buscando una con las propiedades adecuadas para ambos.

Restricciones:
- **LCG :**  Por la definición teórica de este tipo de generador, la semilla siempre se encuentra en el rango {1, ..., Módulo - 1}. No podemos emplear el valor de 0 debido a que se destruye la aleatoriedad (genera una constancia de ceros).

- **XORShift :** En este caso, también debemos emplear una semilla distinta de 0 por la misma razón que LCG. Además, para evitar generar secuencias deficientes (nombrado en las desventajas), esta semilla posee una **buena distribución de 1's y 0's en toda su longitud y no tiene patrones simples ni repetitivos.**

Otro detalle digno de mención en nuestra implementación, es el aumento en 1 que hacemos en la semilla a la hora de calcular la varianza y el ECM.
Esto lo hacemos para conseguir nuevas muestras con la semilla siguiente, pero siempre y en todo momento, todos los generadores van a usar exactamente la misma semilla, por lo que las comparaciones se van a realizar sobre las mismas bases.

Por último, es **SÚPER IMPORTANTE** para la resolución de este problema normalizar los valores proporcionados por ambos generadores. Esto se debe a que el método de Monte Carlo precisa de variables uniformemente distribuidas en el intervalo (0,1).

Para que los generadores devuelvan números en el intervalo (0,1), dividimos el valor creado por el generador en esa iteración, por el máximo entero posible:

- **LCG :** (2**31 - 1)
- **XORShift :** 0xFFFFFFFFFFFFFFFF 

Con respecto al código de los tres generadores.

Para el generador "LGC" implementamos una función que toma dos parámetros `(x,n)` y devuelve una lista que representa la secuencia de números pseudoaleatorios de tamaño n, que parte desde la seed x.

Para el generador "XORShift" implementamos dos funciones, una que efectivamente, genera un valor aleatorio a partir de una seed x, y otra que retorna una lista que representa la secuencia de valores conseguidos tras compilar el código, la misma tiene un tamaño `n` (uno de los parámetros de la función).

Para el generador "Mernesse Twister", utilizamos la función de la librería random: random.random(), que en palabras de la documentación de Python:

>"Casi todas las funciones del módulo dependen de la función básica random(), la cuál genera uniformemente un número flotante aleatorio en el rango semiabierto [0.0, 1.0). Python utiliza Mersenne Twister como generador principal. Éste produce números de coma flotante de 53 bits de precisión y tiene un periodo de 2**19937-1. La implementación subyacente en C es rápida y segura para subprocesos."

Y para la resolución en Monte Carlo, implementamos 3 funciones donde se resuelve la respectiva integral utilizando cinco valores de un generador particular, con una seed en particular.

### Test realizados

En particular, expusimos nuestros generadores a las siguientes 3 pruebas.

- **Uniformidad :** Queremos medir si los números generados están distribuidos uniformemente en [0,1). Esto lo haremos dividiendo el intervalo en varios subintervalos, contando los valores que caen dentro de cada uno. Usaremos 10000 muestras para cada generador. La exposición del resultado la haremos mediante un histograma.

- **Comparación de la media y la varianza con las de una v.a U(0,1) :** Realizando una 10000 muestras de cada generador, vamos a calcular su media y varianza muestral y realizar una comparación con los valores esperados de una uniforme U(0,1).

- **Correlación :** Lo que queremos medir es si los valores están correlacionados entre sí. Esto lo haremos calculando la correlación entre dos elementos de la muestra con `numpy.correlate()`.

### Herramientas utilizadas

- Matplotlib para la generación de gráficos.

- Librería random para Mersenne Twister.

### Cantidad de repeticiones

Para estimar la integral mediante el método de Monte Carlo, se utilizaron dos parámetros fundamentales: la **cantidad de simulaciones** y la **cantidad de muestras por simulación.**

Cada simulación constituye una estimación independiente del valor de la integral. La repetición del experimento múltiples veces permite analizar la **variabilidad**, el **sesgo** y el **error cuadrático medio (ECM)** asociado al generador de números aleatorios empleado. Por esta razón, se optó por realizar **5000 simulaciones**, cantidad que ofrece una muestra estadísticamente robusta de estimaciones, permitiendo comparar con mayor confiabilidad el comportamiento de los distintos generadores.

Por otro lado, cada muestra dentro de una simulación representa un punto aleatorio en el dominio de integración. El valor estimado de la integral se obtiene como el promedio de la función evaluada en dichos puntos. En este contexto, se utilizaron **10.000 muestras por simulación** con el objetivo de asegurar que cada estimación individual tuviera una **precisión adecuada**, ya que la varianza del estimador de Monte Carlo decrece inversamente con la cantidad de muestras.

### Criterios de comparación

Los criterios que utilizaremos para comparar estas tres implementaciones son los solicitados en la consigna:

- El valor estimado de la integral y el error cuadrático medio del estimador respecto al valor teórico.

- La varianza de las estimaciones.

- La distribución de las estimaciones obtenidas en múltiples ejecuciones.

- La eficiencia del generador en función del tamaño de la muestra.

## Resultados

### Resultados de los tests sobre las propiedades de los generadores

**Test de uniformidad LCG :**

![UniformidadLCG](imgs/Uniformidad%20LCG.png)

$$\text{Figura 1.0 : Histograma de frecuencias de los valores generados por LCG.}$$ 

**Test de uniformidad XORShift :**

![UniformidadXORShift](imgs/Uniformidad%20XORShift.png)

$$\text{Figura 1.1 : Histograma de frecuencias de los valores generados por XORShift.}$$ 

**Test de uniformidad Mernesse Twister :**

![UniformidadXORShift](imgs/Uniformidad%20Mernesse%20Twister.png)

$$\text{Figura 1.2 : Histograma de frecuencias de los valores generados por MT.}$$ 

**Comparación de medias y varianzas por generador :**

| $$\text{Generador}$$         | $$\text{Media estimada}$$   | $$\text{Varianza estimada}$$   |
|:----------------------------:|-----------------------------:|-------------------------------:|
| $$\text{LCG}$$               | $$\text{0.49831}$$           | $$\text{0.08373}$$             |
| $$\text{XORShift}$$          | $$\text{0.49994}$$           | $$\text{0.08237}$$             |
| $$\text{Mersenne Twister}$$ | $$\text{0.49893}$$           | $$\text{0.08217}$$             |



**Test de correlación en LCG :**

![CorrelacionLCG](imgs/Correlacion%20LCG.png)

$$\text{Figura 1.3 : Dispersión de pares sucesivos en LCG.}$$ 

**Test de correlación en XORShift:**

![CorrelacionXORShift](imgs/Correlacion%20XORShift.png)

$$\text{Figura 1.4 : Dispersión de pares sucesivos en XORShift.}$$ 

**Test de correlación en Mernesse Twister :**

![CorrelacionMernesseTwister](imgs/Correlacion%20Mernesse%20Twister.png)

$$\text{Figura 1.5 : Dispersión de pares sucesivos en MT.}$$ 


### Resultados de la aplicación de generadores en el método de Monte Carlo para la estimación de la integral utilizando 5000 simulaciones y 10.000 muestras:

**Comparación de generadores — valor estimado, varianza, ECM y duración**

| $$\text{Generador}$$         | $$\text{Valor estimado}$$   | $$\text{Varianza}$$     | $$\text{ECM}$$          | $$\text{Duración (s)}$$     |
|------------------------------|------------------------------|--------------------------|--------------------------|------------------------------|
| $$\text{LCG}$$               | $$\text{6.64830}$$           | $$\text{0.00105}$$       | $$\text{0.00105}$$       | $$\text{100.56362}$$         |
| $$\text{XORShift}$$          | $$\text{6.67810}$$           | $$\text{0.00109}$$       | $$\text{0.00109}$$       | $$\text{224.14223}$$         |
| $$\text{Mersenne Twister}$$ | $$\text{6.67323}$$           | $$\text{0.00108}$$       | $$\text{0.00108}$$       | $$\text{24.15836}$$          |


### Distribución de las estimaciones obtenidas en 1000 simulaciones y 10000 muestras 

![Distribucion estimaciones LCG](imgs/DistribucionesLCG.png)

$$\text{Figura 2.0 : Distribución de estimaciones de la integral con LCG.}$$ 

![Distribucion estimaciones XORShift](imgs/DistribucionXORShift.png)

$$\text{Figura 2.1 : Distribución de estimaciones de la integral con XORShift.}$$ 

![Distribucion estimaciones Mernesse Twister](imgs/DistribucionesMernesseTwister.png)

$$\text{Figura 2.2 : Distribución de estimaciones de la integral con MT.}$$ 

### Análisis comparativo entre generadores

**Comparacion de varianzas :**


| $$\text{Generador}$$       | $$\text{LCG}$$      | $$\text{XORShift}$$   | $$\text{Mersenne Twister}$$ |
|------------------|---------|----------|-------------------|
| $$\text{Varianza}$$       | $$\text{0.00105}$$     | $$\text{0.00109}$$   | $$\text{0.00108}$$       |

**Comparacion de tiempos de ejecucion :**


| $$\text{Generador}$$       | $$\text{LCG}$$      | $$\text{XORShift}$$   | $$\text{Mersenne Twister}$$ |
|------------------|---------|----------|-------------------|
| $$\text{Duración (s)}$$       | $$\text{100.56362}$$      | $$\text{224.14223}$$   | $$\text{24.15836}$$       |


En términos de precisión estadística (varianza), todos los generadores muestran resultados similares y razonablemente buenos.

Sin embargo, en eficiencia computacional, Mersenne Twister es notablemente superior, seguido por LCG, mientras que XORShift de 64 bits presenta un desempeño pobre en comparación.

En conjunto, Mersenne Twister logra un mejor balance entre aleatoriedad y velocidad, por lo que puede considerarse el generador más adecuado entre los tres para simulaciones de Monte Carlo, al menos bajo las condiciones evaluadas. Esto en gran parte se debe a que la implementación de este algoritmo está realizada en C, lo que implica una ejecución más cercana al hardware, con mejor aprovechamiento de los recursos del sistema.

## Conclusiones 

### Tests sobre las propiedades de los generadores

**Test de uniformidad :**

Viendo las **figuras 1.0, 1.1 y 1.2** podemos notar cómo los generadores presentan resultados aceptables con respecto a esta prueba de uniformidad, ya que la frecuencia con la que se generan valores para cada subintervalo se mantiene relativamente constante, con solo pequeñas variaciones entre ellos. Estas diferencias leves son esperables y naturales debido al carácter aleatorio de la generación: **incluso en un generador idealmente uniforme, los números no se distribuyen de manera perfectamente equitativa en cada intervalo, sino que presentan oscilaciones menores por azar estadístico.**

Resumidamente, todos los generadores evaluados muestran una distribución de frecuencias que respeta la uniformidad esperada, lo que es indicativo de un buen desempeño en el test.

**Comparación de media y varianza muestral :**

Utilizando las fórmulas de la esperanza y la varianza de las variables aleatorias uniformes :

$$\mathbb{E}[X] = \frac{a+b}{2}$$

$$\text{Var}(X) = \frac{(b-a)^2}{12}$$

Tomando a = 0 y b = 1 conseguimos:

$$\text{Var}(X) = \frac{(1-0)^2}{12} = \frac{1^2}{12} = \frac{1}{12}$$

$$\mathbb{E}[X] = \frac{0+1}{2} = \frac{1}{2}$$

Como podemos ver en los gráficos, las medias y varianzas muestrales (estimadores correspondientes a la esperanza y a la varianza) en cada uno de los generadores son muy cercanas a los valores teóricos de una variable uniforme.

Esto sugiere que los generadores están produciendo números con un comportamiento consistente con la distribución uniforme.

**Test de Correlacion :**

**LCG :** Sabemos que en este generador se presenta una notoria correlación entre los elementos cuando observamos más de dos dimensiones, pero en este caso, observando la **figura 1.3**, no podemos encontrar patrones obvios, por lo que podemos concluir que su comportamiento es aceptable.

Sin embargo, en la imagen existen ciertas áreas con menor densidad de puntos, dando indicio al problema anteriormente mencionado.

**XORShift :** Observando la **figura 1.4** podemos ver que presenta una dispersión en los puntos bastante uniforme, aunque en ciertas áreas haya menor densidad que en otras, en general no presenta patrones regulares, lo que indica que no existe un alto nivel de correlación en elementos sucesivos con esta semilla en particular.

**Mernesse Twister :** dentro de la **figura 1.5** podemos ver una buena dispersión en los puntos, con áreas donde existe menor densidad de puntos que otras. Sin embargo, este es el generador más robusto de los 3, y aunque sea imperceptible al ojo humano, debe de mostrar menos independencia entre elementos sucesivos que los anteriores dos.

En general, podemos concluir que en los 3 generadores existe la noción de la correlación, pero en una medida baja que no afecta prácticamente en nada al problema que queremos solucionar.

### Impacto del generador en la estimación de la integral
**LCG :**

 - Buen comportamiento en términos de precisión, con la varianza más baja de las tres.

 - El valor estimado de la integral es el más cercano al valor teórico de los tres, aunque este se produce con menor frecuencia que los demás **Figura 2.0**.

 - Su tiempo de ejecución fue de aproximadamente 100 segundos, lo que refleja su limitada eficiencia computacional en comparación con generadores modernos.

A través de estas observaciones, podemos concluir que este estimador funciona de manera adecuada para el problema que se plantea en este trabajo.
 
**XORShift :**

 - Mayor varianza de las tres.

 - El valor estimado más alejado del valor teórico.

 - Implementación costosa en términos de tiempo de ejecución.

 - Mayor frecuencia de estimaciones óptimas generadas, según la **Figura 2.1**.
 
Por lo tanto, podemos decir que el impacto en los resultados es negativo en comparación con los otros. Desde nuestra perspectiva, esto se debe a que se implementó en un lenguaje interpretado como Python, donde las operaciones bit a bit características de XORShift no se benefician de optimizaciones de bajo nivel, generando así una penalización en el tiempo de ejecución.

**Mernesse Twister :**

- Excelente desempeño computacional.

- El generador más rápido con diferencia.

- Provee el valor estimado más cercano al valor teórico.

- Varianza apenas mayor que la del LCG (aceptable dentro del contexto de simulaciones con Monte Carlo).

- La mejor frecuencia de estimaciones óptimas generadas, según la **Figura 2.2**.

El mejor de los tres generadores, para nosotros, por lo ya mencionado en el análisis comparativo entre los generadores, la implementación de Mersenne Twister está optimizada en las bibliotecas estándar de los lenguajes de programación, lo que contribuye a su alto rendimiento.

### Recomendaciones para simulaciones futuras

- Incorporar generadores de mayor calidad estadística para obtener mejores resultados en la simulación del problema.

- Aumentar el tamaño de las muestras y el número de simulaciones, ya que esto mejora la estabilidad de los resultados, reduce la varianza de los estimadores y permite evidenciar mejor las diferencias entre generadores.

- Probar diferentes semillas y no depender de una única elección, para observar cómo varían los resultados y detectar posibles sensibilidades o patrones recurrentes.

- Investigar con mucho detenimiento el problema a atacar para seleccionar generadores con características óptimas para su resolución.

### Limitaciones de estudio

En general la mayoría de las limitaciones dentro del estudio están relacionadas con las debilidades de cada uno de los generadores.

Las que nos parecieron las mas importantes :

**La elección de XORShift de 64 bits, antes que el de 128 bits** impone una restricción en los resultados de la simulación considerable. Esto se debe a que el periodo del generador se ve reducido, limitando la cantidad de valores distintos que puede producir antes de repetirse. Además, la versión de 64 bits es más propensa a generar patrones menos aleatorios en ciertas aplicaciones como en este caso la estimación de la integral con Monte Carlo.

**Lo sensible que son los generadores con la semilla** también es algo que debemos destacar, si no se elige de forma cuidadosa, pensando en los efectos negativos que pueden tener en los generadores, los resultados pueden ser realmente malos.

Inclusive con la seed que elegimos que es frecuentemente usada, no podemos liberarnos de cosas como la correlación entre los valores generados, lo que implica una disminución en la calidad de la aleatoriedad.

**El tamaño de las muestras generadas y la cantidad de simulaciones** también representan una limitación clave. Dado que no trabajamos con valores de tamaños y simulaciones muy grandes, las propiedades estadísticas de los generadores (como la uniformidad en altas dimensiones o la minimización de la correlación) no pueden ser evaluadas exhaustivamente o manifestarse plenamente. Si bien los aumentamos para mejorar la precisión, esto conlleva un mayor **costo computacional**, y aun así no garantiza eliminar los efectos negativos de los generadores.

**Los test que sometimos a nuestros generadores evalúan parcialmente las propiedades estadísticas**, esto debido a que seleccionamos las pruebas que consideramos fundamentales para mostrar el comportamiento de nuestras implementaciones.

Por lo tanto, test más rigurosos como Diehard, TestU01 o NIST no fueron llevados a cabo, por lo que se podrían haber pasado por alto defectos estadísticos sutiles.








