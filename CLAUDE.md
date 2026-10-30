# Shot Party (Party Hub) — guía para Claude

Jhonny (CONTAX / NUMMEROS, Santa Cruz, Bolivia) no es programador y no lee inglés:
responder siempre en español, en palabras simples.

## Para qué sirve
«Party Hub»: app web de juegos para fiestas y reuniones con tragos. Incluye Ruleta (y Ruleta Rusa),
Dados (también dados personalizados), Cartas (y cartas personalizadas), «Yo nunca nunca…»,
«¿Quién es más probable que…?», Shots, juego de mesa, temporizadores y lista de jugadores con foto/avatar.
Tiene **sala en línea**: se crea un código de 4 letras y otros jugadores se unen desde su celular;
también invitaciones entre jugadores conectados.

## Para qué empresa
Proyecto de entretenimiento de **NUMMEROS** (aparece la marca CONTAX en el código; el link para compartir
por defecto apunta a `jmenachocntx.github.io/EntretenimientoCONTAX/`). No es un sistema para un cliente.

## Cómo está armado (archivos principales)
- `index.html` — TODA la app actual (HTML + CSS + JS en un solo archivo, ~1,6 MB). Versión visible en el título: «Party Hub v59».
- `party_hub_full.html` — versión vieja y más chica (~40 KB), sin Firebase. No es la que se publica; parece un respaldo.
- `CNAME` — dominio propio.
- No hay README, ni reglas de base de datos en el repo.

## Dónde se guardan los datos
- **Firebase Realtime Database**, proyecto `app-juegos-nummeros`:
  - `salas/<código>` — salas en línea (jugadores, estado del juego).
  - `presencia/<uid>` — quién está conectado. `invitaciones/<uid>/...` — invitaciones entre jugadores.
  - `config/txt`, `config/idx`, `config/img/<id>` — contenido de los juegos e imágenes que publica el administrador.
- Los jugadores entran con **inicio de sesión anónimo** de Firebase. El administrador entra con correo y contraseña
  (Firebase Authentication) y desde el panel «Admin» publica el contenido para todos.
- Preferencias y datos locales de cada jugador: `localStorage` del navegador.

## Cómo se publica
- GitHub Pages desde `main` del repo `JMenachoCNTX/Shot_Pary_Nummeros` (público).
- Dominio: https://shotparty.nummeros.contaxbolivia.com (archivo `CNAME`).
- Los cambios se suben subiendo el archivo desde la web de GitHub (commits «Update index.html» / «Add files via upload»).
  El número de versión se cambia a mano en el `<title>` de `index.html` (`Party Hub vNN`).
- Las **reglas de Realtime Database** se manejan solo en la consola de Firebase (no están en el repo).

## Cuidados importantes
- Repo público: nunca poner contraseñas del administrador ni datos de jugadores en el código.
- La `apiKey` de Firebase en `index.html` NO es secreta por sí sola; lo que protege los datos son las reglas
  de Realtime Database. Hay una revisión de seguridad pendiente de reglas y de la cuenta admin (Jhonny tiene el detalle aparte).
- `index.html` es muy grande: editar con cuidado y probar en el celular antes de subir.
- Contenido para mayores de edad (juegos con alcohol).
