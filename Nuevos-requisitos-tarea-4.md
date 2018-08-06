# Requisitos nuevos tarea 4

## Requisitos Generales
- 3\. ~~No se puede crear más de una cuenta en el sistema con el mismo correo
electrónico~~
- 6\. El sistema debe permitir que personas naturales realicen reservas de espacios.
- 11\. Las reservas del quincho caducan 24 horas antes de la fecha/hora de inicio del
préstamo.
- 13\. La reserva de cualquier espacio, menos el quincho, deben realizarse al menos 1
hora antes de la fecha/hora de inicio del préstamo.

## Landing page para personas naturales:
- 19\. Por defecto, la grilla debe mostrar el estado de las reservas y préstamos correspondientes a la semana actual.
- 20\. El sistema debe permitir al usuario filtrar la grilla por espacio, mostrando solo las reservas y préstamos asociados a los espacios indicados por el usuario.
- 21\. ~~El sistema debe permitir al usuario avanzar/retroceder de una semana o mes a la vez, tomando en cuenta los filtros definidos por el usuario.~~
- 22\. El sistema debe permitir al usuario seleccionar una o más celdas en la grilla para crear una reserva de un espacio en el horario correspondiente.

## Perfil del usuario (vista por el dueño del perfil):
- 27\. El usuario puede acceder al detalle de una reserva individual desde el resumen
de las reservas.
- 29\. El sistema debe mostrar un listado de los últimos 10 préstamos concretados por
el usuario, ordenados por fecha (más nuevos al inicio de la lista), indicando los artículos y espacios que aún deben ser entregados al CEI y en qué fecha/hora.

## Ficha de un espacio:
- 41\. El sistema debe mostrar la siguiente información para un espacio: nombre, foto,
capacidad, texto descriptivo y estado actual (disponible, en préstamo, en
reparación).
- 42\. El sistema también debe mostrar un resumen de las fechas en las cuales ha sido
reservado el espacio, en la forma de una grilla.
- 43\. ~~El sistema debe permitir al usuario avanzar/retroceder de una semana o mes a
la vez.~~
- 44\. En el caso de personas naturales, el sistema debe permitir al usuario seleccionar
una o más celdas en la grilla para crear una reserva del espacio en el horario
correspondiente.
- 45\. En el caso de los administradores, el sistema debe permitir gestionar la
información del espacio.

## Ficha de una reserva:
- 46\. El sistema debe mostrar la siguiente información para una reserva: usuario que
realizó la reserva, estado actual de la reserva, resumen del artículo reservado,
fechas y horas de la reserva.
- 47\. En el caso del usuario que realizó la reserva, el sistema debe permitirle al
usuario cancelar la reserva.

## Ficha de un préstamo:
- 48\. El sistema debe mostrar la siguiente información para un préstamo: usuario que
realizó la reserva asociada, estado actual del préstamo, resumen del artículo
prestado, fechas y horas del préstamo.
- 49\. En el caso del usuario asociado al préstamo, el sistema debe permitirle indicar
que perdio el artículo.

## Landing page para administradores:
- 52\. Por defecto, la grilla debe mostrar el estado de las reservas y préstamos
correspondientes a la semana actual.
- 53\. El sistema debe permitir al usuario avanzar/retroceder de una semana o mes a
la vez.
- 57\. El sistema debe permitir que el administrador marque una o más préstamos,
pudiendo cambiar su estado a recibido o perdido.
- 61\. El sistema debe permitir la gestión (creación, modificación y eliminacion)
artículos.