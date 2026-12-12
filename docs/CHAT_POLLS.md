# Encuestas de chat (CPOLL)

Las encuestas son administradas por el cliente SickoMenu cuya configuración local contiene el Friend Code del propietario. El propietario puede crear y administrar encuestas sin ser host. No se guarda el Friend Code en el repositorio.

## Configuración del propietario

En el archivo de configuración local seleccionado de SickoMenu (`SickoMenu/sicko-config/<config>.json`), agrega o edita:

```json
"PollOwnerFriendCode": "TU_FRIEND_CODE"
```

Solo el cliente del propietario debe configurar este valor. Los demás jugadores lo dejan vacío. No publiques ni subas tu Friend Code al repositorio.

## Sintaxis

```text
/cpoll new "Pregunta" 30 (Opción A) (Opción B)
/cpoll 15 "Pregunta" 60 (Opción A) (Opción B) (Opción C) (Opción D)
```

- `new` asigna el siguiente ID automático disponible.
- Para un ID manual se escribe directamente el número; no se escribe la palabra `manual`.
- Los IDs son numéricos y no se reutilizan durante la sesión.
- Si el ID manual ya existe, se asigna automáticamente otro ID disponible.
- La pregunta debe ir entre comillas dobles.
- Cada opción debe ir entre paréntesis; admite espacios.
- Se requieren entre 2 y 4 opciones.
- La duración se indica en segundos y debe ser de al menos 5.

Las encuestas ilimitadas se ponen en cola FIFO. El temporizador comienza cuando la encuesta se activa, no cuando se crea.

## Votación y comandos

- `/vote <opción>`: votar A, B, C o D según las opciones disponibles.
- Cada jugador se identifica por su Player ID y tiene un voto; puede cambiarlo mientras la encuesta está activa.
- Los fantasmas también pueden votar.
- Al desconectarse un jugador, se elimina su elegibilidad y su voto.
- La encuesta termina cuando vence el tiempo o cuando todos los jugadores elegibles han votado.
- Si no hay votos, el resultado público indica que no hubo votos.
- Los porcentajes se calculan sobre los votos registrados y se muestran con un decimal.
- Los resultados finales se ordenan por cantidad de votos; los empates comparten posición.
- El siguiente elemento de la cola se activa inmediatamente.

Comandos de administración (solo el propietario):

- `/endpoll <id>`: finaliza inmediatamente una encuesta activa o pendiente y publica sus resultados.
- `/cancelpoll <id>`: cancela una encuesta activa o pendiente y publica los resultados disponibles.
- `/polls`: muestra la encuesta activa y la cola pendiente.
- `/pollinfo <id>`: consulta los resultados parciales o finales, incluidos los votos individuales.
- `/pollresult <id>`: consulta el historial de una encuesta finalizada o cancelada.

El historial se conserva por ID durante la sesión actual. Si el cliente propietario se desconecta, el sistema deja de administrar las encuestas y la sesión local se reinicia al salir de la partida.
