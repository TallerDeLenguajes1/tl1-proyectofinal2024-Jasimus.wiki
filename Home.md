# Proyecto final Taller de Lenguajes I

## Puntos solicitados
### 1. Características de personajes
El jugador así como el contrincante tendrán _tres_ características que los favorecen en las partidas:

**-> Fuerza**: el leñador no puede hacer menos daño del establecido por su fuerza. Es la cota inferior del daño de golpe.

**-> Velocidad**: para el _jugador_: un punto de velocidad descuenta una letra a las palabras a escribir; para el _contrincante_: la velocidad con la que el contrincante pega depende de otros factores, que se aclaran [acá](https://github.com/TallerDeLenguajes1/tl1-proyectofinal2024-Jasimus/wiki#velocidad-del-contrincante).

**-> Suerte**: la suerte determina la probabilidad de un _golpe fuerte_ al momento del cálculo de la fuerza del golpe. Cómo influye en la probabilidad se profundiza [acá](https://github.com/TallerDeLenguajes1/tl1-proyectofinal2024-Jasimus/wiki/Home/_edit#relaci%C3%B3n-probabilidad--suerte).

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

donde **Coef** depende del a suerte, y se lo explica más detalladamente [acá](https://github.com/TallerDeLenguajes1/tl1-proyectofinal2024-Jasimus/wiki/Home/_edit#relaci%C3%B3n-probabilidad--suerte).

#### Partida
El jugador gana una partida si suma tanto daño de golpe como vida tenga el lado suyo del árbol. Pierde la partida si el contrincante hace lo mismo antes que el jugador.

## Velocidad del contrincante

## Relación probabilidad / suerte