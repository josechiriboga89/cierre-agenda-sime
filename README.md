# Cierre de agenda SIME

Herramienta de una sola página para solicitar el cierre de agendas de consulta en SIME.
Desde el 1 de diciembre de 2026 el cierre se gestiona directamente con el gerente de sede
o coordinador de cada centro, y esta página convierte ese trámite en tres toques.

## Qué hace

1. Eliges una fecha con un toque (hoy, mañana o los próximos días con consulta) o un rango de días.
2. La página detecta qué agendas caen en esas fechas. Cada bloque se puede cerrar entero o solo un tramo.
3. Eliges el motivo.
4. Genera un mensaje por sede y abre WhatsApp con el texto ya escrito para cada coordinador.

Además:

- **Seguimiento**: cada aviso abierto queda como pendiente hasta marcarlo como confirmado, con un botón para enviar un recordatorio.
- **Reapertura**: el mismo flujo sirve para pedir que se reabra una agenda cerrada.
- **Poca antelación**: si el cierre es para hoy o mañana, el mensaje lo reconoce.
- **Horarios editables** desde la propia página, sin tocar el código.
- Modo oscuro y se puede añadir a la pantalla de inicio del teléfono.

El mensaje **no se envía solo**: el botón abre el chat con el texto listo y el envío lo
hace la persona.

## Contactos

Los teléfonos de los coordinadores no están en texto legible en este repositorio. Van
cifrados dentro de `index.html` (AES-GCM, con la clave derivada por PBKDF2) y solo se leen
con la clave del propietario. La página la pide la primera vez en cada dispositivo y, una
vez descifrados, guarda los contactos en el `localStorage` de ese navegador.

También se pueden cargar a mano, con este formato:

```
# Sede
Nombre Apellido, 09XXXXXXXX
Otro Nombre, 09XXXXXXXX, Nombre para el saludo
```

## Horarios

Los bloques de consulta por día de la semana se editan en «Mis horarios» y se guardan en el
navegador. El horario de partida está en `HORARIO_ORIGINAL`, dentro de `index.html`.

## Uso

Es un único archivo estático, sin dependencias ni build. Se puede abrir en local o servir
desde GitHub Pages.
