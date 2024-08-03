# Proyecto final Taller de Lenguajes I

## Puntos solicitados
### 1. Características de personajes
El jugador así como el contrincante tendrán _tres_ características que los favorecen en las partidas:

**-> Fuerza**: el leñador no puede hacer menos daño del establecido por su fuerza. Es la cota inferior del daño de golpe.

**-> Velocidad**: para el _jugador_: un punto de velocidad descuenta una letra a las palabras a escribir; para el _contrincante_: la velocidad con la que el contrincante pega depende de otros factores, que se aclaran [acá](https://github.com/TallerDeLenguajes1/tl1-proyectofinal2024-Jasimus/wiki/Home/#velocidad-del-contrincante)

**-> Suerte**: la suerte determina la probabilidad de un _golpe fuerte_ al momento del cálculo de la fuerza del golpe. Cómo influye en la probabilidad se profundiza [acá](https://github.com/TallerDeLenguajes1/tl1-proyectofinal2024-Jasimus/wiki/Home/#relaci%C3%B3n-probabilidad--suerte).

***

### 2. Generación aleatoria de personajes
El método de generación de contrincantes se basa obtener un valor para la _Fuerza_, la _Velocidad_ y la _Suerte_. Los valores de cada uno de las características no pueden ser menores a los de las características del jugador, y se obtienen de forma aleatoria:

_FuerzaContrincante = FuerzaJugador + rand.Next(0, 2)_
_VelocidadContrincante = VelocidadJugador + rand.Next(0, 2)_
_SuerteContrincante = SuerteJugador + rand.Next(0, 2)_

donde rand es una instancia de **Random**. Esto asegura que la partida no va a ser extremadamente fácil cuando el jugador esté avanzado en las rondas.

La función que uso para la generación aleatoria de contrincantes se llama _GenerarOtro_.

***

### 3.Persistencia de datos
#### 1ra parte
Al momento en el que el jugador termina el juego, guardo en:

_personajes.json:_ los contrincantes contra los cuales el jugador batalló, que son instancias de la clase **Personajes**.

_historialJugador.json:_ el personaje que controla el jugador desde el principio del juego, cuyas características se escriben con los valores que tienen al finalizar el juego. Estos datos pertenecen a instancias de la clase **InfoJugador**. 

_historialGanadores.json:_ lo mismo que en _historialJugador.json_, pero sólo si el jugador pudo ganar el juego.

Al momento de pedir el primer contrincante, leo solamente la primera línea de _personajes.json_. Los demás contrincantes se generan a través de _GenerarOtro_.

#### 2da parte
Antes de pedir o escribir algo en los archivos _.json_ ya mencionados, primero compruebo si existen con el método _File.Exists(url)_.

### 4. Mecánicas del juego
#### Juego
El jugador es un leñador, y el contrincante también. El jugador gana el juego si gana tantas partidas como la cantidad ingresadas al principio del mismo. Lo pierde si no consigue lo anterior.

El juego se basa en la velocidad de escritura del jugador. La fuerza del golpe que da el leñador es directamente proporcional a la velocidad de escritura del mismo:

_FuerzaDeGolpe = Coef * VelocidadDeEscritura + Fuerza_

donde **Coef** depende de la suerte, y se lo explica más detalladamente [acá](https://github.com/TallerDeLenguajes1/tl1-proyectofinal2024-Jasimus/wiki/Home/#relaci%C3%B3n-probabilidad--suerte).

#### Partida
El jugador gana una partida si suma tanto daño de golpe como vida tenga el lado suyo del árbol. Pierde la partida si el contrincante hace lo mismo con su lado del árbol antes que el jugador.

## Velocidad del contrincante
La velocidad del contrincante no es relevante en el juego, pero sí su **velocidad de escritura**. Como el contrincante es la máquina, el tiempo que se demora en "escribir" una palabra depende de la _Velocidad Media_ del jugador y un **Coeficiente de Importancia (CI)** que detallaré abajo.

### Dependencia con la velocidad media del jugador (VM)
La velocidad de "escritura" del contrincante está dada por un tiempo, que es el tiempo que se toma en "escribir" la palabra. Así como el jugador, el contrincante también tendrá un **tiempo disponible (TD)** para escribir la palabra: si se toma más tiempo en escribir la palabra que el tiempo disponible, _FALLA_ el golpe; si se toma menos tiempo que el tiempo disponible, se calcula el daño y se lo descuenta de su lado del árbol.

Ahora, el tiempo de escritura del contrincante es un valor aleatorio en un intervalo _[α, β]_, donde α = α(VM) y β = β(VM).

Para saber cómo acotar tales funciones se tiene que saber:

1. VM ∈ [0, 1]
2. impongo α ∈ [0, TD/3]
3. impongo β ∈ [TD, 5TD/3]

<div align:"center">
<image src="https://github.com/user-attachments/assets/59a90077-ea89-4ad3-8acb-d5df26df5f86" width="500">
</div>

Puedo encontrar expresiones para α y β:

<img src="https://github.com/user-attachments/assets/707275d8-49e1-487c-85ca-7868ce5cc19b" width="400">

Ahora, para obtener un valor aleatorio entre α y β, puedo obtener un valor aleatorio entre 0 y 1 con el método _NextDouble()_ de la clase **Random**, y posteriormente mapearlos al intervalo _[α, β]_, y así obtengo la expresión para el _tiempoOtro_ (tiempo de escritura del otro):

<div style="text-align: center;">
<image src="https://github.com/user-attachments/assets/2106301f-681f-49da-aa68-843a52a168f7" width="400">
</div>

<div style="text-align: center;">
<image src="https://github.com/user-attachments/assets/08513cf7-9b4c-460e-b486-c219fd1c63f6" width="400">
</div>

Esto me da como resultado un valor en el intervalo _[0, TD]_ cuando _VM = 1_, y comprendido entre _[TD/3, 5TD/3]_ cuando _VM = 0_, lo que en la partida significa que: hay un 50% de probabilidad de que el contrincante golpee si el jugador no escribió ninguna palabra, y un 100% de probabilidad de que el contrincante golpee si el jugador escribió todas las palabras en un tiempo menor o igual a TD/3.

### Coeficiente de Importancia
Como en las primeras rondas las palabras que tiene que escribir el jugador son cortas, hay mucha más chance que su velocidad media VM sea 1. Esto causaba que el contrincante siempre pegara y sea muy difícil vencerlo en niveles bajos. La solución que encontré es hacer un cambio de variable:

<div style="text-align: center;">
<image src="https://github.com/user-attachments/assets/99634bcf-373c-49d8-959e-6c293baa4e14" width="300">
</div>

donde **CI = coeficiente de importancia**, que depende de la suerte del jugador de la siguiente forma:

$$CI = tanh(0.4*suertePJ)$$

<div style="text-align: center;">
<image src="https://github.com/user-attachments/assets/118f14dc-237c-41f6-a321-357667d29a70" width="800">
</div>

haciendo que la expresión para el tiempo de "escritura" del contrincante quede:

<div style="text-align: center;">
<image src="https://github.com/user-attachments/assets/9d7aaae6-b5ac-40b8-bffa-18d51241f9b6" width="500">
</div>

Esta expresión depende de la velocidad media del jugador **(VM)** y la suerte del jugador **(implícita en CI)**.

**NOTA:** este coeficiente es propio para cada contrincante, y se genera al momento de la creación de un nuevo contrincante.

A medida que el jugador aumenta su suerte, el coeficiente de importancia va tendiendo a 1 (la suerte no puede ser negativa).

## Relación probabilidad / suerte
La fuerza del golpe que da el jugador depende de la _velocidad de escritura_ del mismo, la cual está siendo multiplicada por un coeficiente al que llamé **Coef**. Este coeficiente es un valor aleatorio entre 0 y _cantGolpes/2_, donde cantGolpes es la vida del lado del árbol que le corresponde.

El número aleatorio del que depende **Coef** es uno que obtengo con _rand.NextDouble()_ (rand instancia de Random), pero la distribución de probabilidad de dicho número es uniforme, por lo que hay igual probabilidad de que valga 0 como 1.

Haciendo uso del **teorema de la transformación integral**, transformo la distribución uniforme de _rand.NextDouble()_ a una distribución aproximadamente normal, con _media_ directamente proporcional a la **Suerte** del jugador:

$$media=cantGolpes/4+cantGolpes*(suertePJ/cantRondas)/4$$

La desviación estándar la explico [acá](https://github.com/TallerDeLenguajes1/tl1-proyectofinal2024-Jasimus/wiki#coeficiente-a-y-desviaci%C3%B3n-est%C3%A1ndar-s).

El valor máximo que puede llegar a tomar la media es _cantGolpes/2_, con una desviación estándar tal que el pico de la campana de Gauss alcance 0.9.

Al mapeo lo hago de la siguiente forma:

<div style="text-align: center;">
<image src="https://github.com/user-attachments/assets/efe0101b-7125-49d0-98c2-9930efc7b7f7" width="1000">
</div>

La función con la que mapeo el número generado aleatoriamente es la función _sigmoide inversa_, ya que la función sigmoide es bastante parecida a la función de distribución acumulada de la distribución **Normal**. En la imagen anterior _media = 1_ y _max = 1_, donde _max_ es la cota superior del valor que puedo obtener aleatoriamente con _rand.NextDouble()_.

### Coeficiente a y desviación estándar (S)

La función sigmoide tiene la forma:

$$max/(1+b*a^x)$$

donde b se relaciona con la media de la forma: 

$$**media** = ln(b)/ln(a)$$

tomo a **S** como la inversa del valor $a$

$$S=1/a$$

$$x=rand.NextDouble()*max$$

La función _normal aproximada_ es la función derivada de la _sigmoide_, y tiene la forma:

$$ba^{-x}ln(a)/(1+ba^{-x})^2$$

si evalúo la función anterior en $x = media$, queda la siguiente expresión:

$$ln(a)/4$$

es decir, el _pico_ de la campana de Gauss va a tomar el valor $ln(a)/4$.

Digo que:

$$a=a(n)$$ 

donde $n=media/max$.

Impongo que:

$$ln(a)/4=0.9\ cuando\ n=1$$

$$ln(a)/4=0.5\ cuando\ n=0.5$$

$$ln(a)/4=0\ cuando\ n=0$$

Entonces:

$$a(1)=e^{3.6}$$

$$a(0.5)=e^2$$

$$a(0)=1$$

Quiero aproximar a $a$ con una función exponencial del tipo $e^{f(n)}$, entonces:

$$f(1)=3.6$$

$$f(0.5)=2$$

$$f(0)=0$$

Usando interpolación de Newton para interpolar los puntos (1, 3.6), (0.5, 2) y (0, 0), obtengo un polinomio interpolante:

$$p(n)=4.4n-0.8n^2$$

quedando

$$a=e^{4.4n-0.8n^2}$$

![image](https://github.com/user-attachments/assets/07e38723-41a5-4639-bc7a-48b3f052c916)

$$media=0$$

![image](https://github.com/user-attachments/assets/d4408a28-c452-4c16-bc02-781b6e3dd2ab)

$$media=0.5$$

![image](https://github.com/user-attachments/assets/1b17a129-ebda-4401-ab44-12cb89e4c174)

$$media=1$$

Al final, **Coef** es el valor que me devuelve una función llamada _Sigmoide_inversa_ y que recibe como parámetros:

* _número_: que es el valor $x=rand.NextDouble()*max$

* _S_: que en realidad es $a$, pero se comporta como la desviación estándar

* _b_: tal que $b=e^{media*ln(a)}$

* _MaxRand_: que es el valor máximo que puede tomar número.

y se calcula:

$$Coef=(ln(b)-ln(MaxRand/número-1))/ln(S)$$

Esta es la función con la que mapeo los valores, y mostré su gráfica [acá](https://private-user-images.githubusercontent.com/86808651/354417159-efe0101b-7125-49d0-98c2-9930efc7b7f7.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjI3MDczNDEsIm5iZiI6MTcyMjcwNzA0MSwicGF0aCI6Ii84NjgwODY1MS8zNTQ0MTcxNTktZWZlMDEwMWItNzEyNS00OWQwLTk4YzItOTkzMGVmYzdiN2Y3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MDMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODAzVDE3NDQwMVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTMwZTAxMDA2ZDE0ZmMwMjcwNmUxMzBmNDI1NjIzYzI3NDhkMTQ0NDNjNTk5NTBjZmI3YTZiMjA1ODQ0OTlkZjcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.l6e_FNbYNnLwAqDmZl43OW7VSH4KAAxfEoYKAdU8k5E)