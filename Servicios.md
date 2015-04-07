# Servicios

## Reportes

### Partido

**reporte-url:** /secure/api/reportes

_Url:_

<reporte-url>/partido/{partidoId}

_Method:_

GET

_ResponseBody:_
```json
{
	"code":0, 
	"content":{
		"partido": {
	        "id": 87,
	        "fecha": 1423223389663,
	        "resultadoLocal": 102,
	        "resultadoVisitante": 103,
	        "arbitro": {
	        	"id":1,
	        	"nombre": "Nestor",
	        	"apellido": "Pitana"
	        },
	        "clubLocal": {
	            "id": 2,
	            "nombre": "Fisherton",
	            "localidad": "Default"
	        },
	        "clubVisitante": {
	            "id": 1,
	            "nombre": "Libertad",
	            "localidad": "Default"
	        }
	    },
		"cuartos": [
			{
				"id": 33,
			    "numero": 1,
			    "resultadoLocal": 100,
			    "resultadoVisitante": 100
			},
			{				
			    "id": 34,
			    "numero": 2,
			    "resultadoLocal": 2,
			    "resultadoVisitante": 3				
			}
		]
	}
}
```


### Estadisticas de Jugadores

**reporte-url:** /secure/api/reportes

_Url:_
<reporte-url>/jugadores/{partidoId}
<reporte-url>/jugadores/{partidoId}/{cuartoId}

_Method:_

GET

_ResponseBody:_
```json
[
	{
		"jugador":{
			jugadorObject
		},
		"cantidadSimples":2,
		"cantidadDobles":2,
		"cantidadTriples":2,
		"cantidadAsistencias":2,
		"cantidadFaltas":2
	},
	{
		"jugador":{
			jugadorObject
		},
		"cantidadSimples":2,
		"cantidadDobles":2,
		"cantidadTriples":2,
		"cantidadAsistencias":2,
		"cantidadFaltas":2
	}
]
```

## Partido

**partido-url:** /secure/api/partido

### Partido actual

_Url:_

<partido-url>/get.json

_Method:_

GET

_ResponseBody:_
```json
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
```

### Fin Partido

_Url:_

<partido-url>/finalizar.json

_Method:_

POST

_RequestBody:_
```json
{
	"resultadoLocal":100, 
	"resultadoVisitante":123
}
```

_ResponseBody:_
```json
{
	code:0, 
	content:{partidoObject}
}
```
## Eventos

**evt-url:** /secure/api/evento

### Agregar evento
_Url:_ 
<evt-url>/post.json

_Method:_ 
POST

_RequestBody:_
```json
{
	"nombreEvento":TipoEventoNombre, 
	"idJugador":39,
	"eventoGenerador":{eventoData}
}
```

_ResponseBody:_

**OK**
```json
{
	"code":"0",
	"message":"",
	"content":{evento},
	"extras":null
}
```

**Error: Id Jugador Desconocido**
```json
{
	"code":"-10",
	"message":"Id jugador lanzador desconocido",
	"content":null,
	"extras":null
}
```

## Cuartos

**cuarto-url:** /secure/api/cuarto

### Nuevo cuarto
_Url:_ 
<cuarto-url>/nuevo.json

_Method:_ 
POST

_RequestBody:_
```json
{}
```

_ResponseBody:_

**OK**
```json
{
	"code":"0",
	"message":"",
	"content":{cuarto},
	"extras":null
}
```
## Objetos JSON:
### Jugador

```json
{
	"id": 10,
	"nombre": "Julius",
	"apellido": "Erving",
	"numero": 89,
	"club": {
		"id": 2,
		"nombre": "Fisherton",
		"localidad": "Default"
	},
	"fechaNacimiento": "2013-03-27",
	"estado": "HABILITADO"
}
```

### Cuarto

```json
{
	"id": 33,
	"numero": 1,
	"partido": {
		"id": 87,
		"fecha": 1423223389663,
		"resultadoLocal": null,
		"resultadoVisitante": null,
		"clubLocal": {
			"id": 2,
			"nombre": "Fisherton",
			"localidad": "Default"
		},
		"clubVisitante": {
			"id": 1,
			"nombre": "Libertad",
			"localidad": "Default"
		}
	}
}
```

### Evento

```json
{
	"id": 377,
	"cuarto": {cuarto},
	"jugador": {jugador},
	"tipoEvento": "SALIDA_JUGADOR",
	"eventoGenerador": {evento},
	"fechaHora": 1424954186942,
	"estado": "NO_ELIMINADO"
}
```
### TipoEventoNombre:
```json
{
	"nombres":[
		"INGRESA_JUGADOR",
		"SALIDA_JUGADOR",
		"LANZAMIENTO_JUGADOR_UN_PUNTO",
		"LANZAMIENTO_JUGADOR_DOS_PUNTOS",
		"LANZAMIENTO_JUGADOR_TRES_PUNTOS",
		"ASISTENCIA_JUGADOR",
		"FALTA_JUGADOR"
	]
}
```

## Respuesta Error Comun

**Error: No se ha iniciado el partido**
```json
{
	"code":"-1",
	"message":"Sin Partido Iniciado",
	"content":null,
	"extras":null
}
```

**Error: No se ha iniciado el cuarto**
```json
{
	"code":"-2",
	"message":"Sin Cuarto Inicializado",
	"content":null,
	"extras":null
}
```