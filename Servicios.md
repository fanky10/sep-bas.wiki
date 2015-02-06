# Servicios

## Partido

**partido-url:** /secure/api/partido

### Partido actual

_Url:_

<partido-url>/get.json

_Method:_

GET

_ResponseBody:_
	{
		code:0, 
		content:{
			"jugadoresLocalesDisponibles" :[{jugadorObject}],
			"jugadoresVisitantesDisponibles" :[{jugadorObject}],
			"cuartoNumero":<Integer>,
			"partido":{partidoObject},
			"jugadoresLocalesSeleccionados" :[{jugadorObject}],
			"jugadoresVisitantesSeleccionados" :[{jugadorObject}]
		}
	}
## Eventos
Las url de eventos:

**evt-url:** /secure/api/evento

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