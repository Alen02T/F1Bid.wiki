Primer prototipo

La primera prueba debe ser extremadamente sencilla:

6 pilotos.
3 managers.
10 vueltas.
Un solo circuito.
Neumáticos blandos y duros.
Sin lluvia.
Sin boxes inicialmente.
Tres órdenes: atacar, mantener y conservar.
Carrera mostrada primero en la consola.


Fase 1: motor en consola
Crear pilotos y estadísticas.
Crear un circuito.
Simular vueltas.
Calcular posiciones y diferencias.
Introducir las tres órdenes.
Añadir desgaste.
Crear tests automáticos.


Fase 2: carrera desde la API

Endpoints iniciales:

POST /api/races
POST /api/races/{id}/start
POST /api/races/{id}/commands
GET  /api/races/{id}


Fase 3: carrera en tiempo real

Añadimos un BackgroundService que hace avanzar la simulación periódicamente. ASP.NET Core ofrece servicios alojados para trabajos temporizados y colas secuenciales.

SignalR enviaría eventos como:

RaceStarted
LapCompleted
PositionsUpdated
DriverPitted
DriverRetired
RaceFinished


Fase 4: pantalla Angular

Creamos una única pantalla funcional de carrera. Cuando eso funcione, incorporamos:

Paradas en boxes.
Tercer compuesto.
Clasificación.
Salas multijugador.
Base de datos.
Subastas.
Usuarios.
Campeonato.