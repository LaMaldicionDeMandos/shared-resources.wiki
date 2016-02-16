## Como:
**Administrador**
## Quiero:
**Mapear las reservas**
## Para:
**No perder las reservas por cambios en el tipo de reserva**
## Para eso necesito:
* Pasar las reservas de un tipo a otro, por ejemplo, si las reservas originales estaban en horas, y las quiepo pasar a fracciones con nombres

## Criterio de Aceptación:
* Se Mapean todas las reservas del recurso en cuestión

## Comentarios
**Un ejemplo puede ser:**
* Criterio original: MAÑANA, TARDE, NOCHE
* Nuevo Criterio: [0:00..7:00], [7:00..12:00], [12:00..16:00], [17:00..20:00], [20:00..00:00]

MAÑANA -> [0:00..7:00] + [7:00..12:00]

TARDE -> [12:00..16:00] + [17:00..20:00]

NOCHE -> [20:00..00:00]

La inversa seria:

[0:00..7:00] -> MAÑANA

[7:00..12:00] -> MAÑANA

[12:00..16:00] -> TARDE

[17:00..20:00] -> TARDE

[20:00..00:00] -> NOCHE

En estos últimos casos puede ser que no se puedan asignar algunos recursos.