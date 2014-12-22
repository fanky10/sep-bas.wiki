# Servicios


## Eventos
Las url de eventos:

**evt-url:** /api/secure/evento

### Lanzamiento
_Url:_ 
<evt-url>/lanzamiento.json

_Method:_ 
POST

_RequestBody:_

{"numeroPuntos":2, "idJugadorLanzador":39, "idJugadorAsistencia":0}

_ResponseBody:_

**OK**

{"code":"0","message":"","content":null,"extras":null}

**Error: Id Jugador Lanzador Desconocido**

{"code":"-10","message":"Id jugador lanzador desconocido","content":null,"extras":null}

**Error: Numero de puntos desconocido**

{"code":"-11","message":"Id jugador lanzador desconocido","content":null,"extras":null}

**Respuesta Error Comun**

**Error: Numero de puntos desconocido**

{"code":"-1","message":"Sin Partido Inicializado","content":null,"extras":null}

{"code":"-2","message":"Sin Cuarto Inicializado","content":null,"extras":null}