# Reglas del repositorio

Sistema de biblioteca en Flask con SQLite, hecho como trabajo de formación del SENA (ADSO). Maneja usuarios con código QR, autores, libros, préstamos y devoluciones, computadoras, préstamos de computadoras y salas.

## Bases de datos (regla número uno, por encima de todas)

- Jamás se borra una base de datos: ni producción, ni staging, ni local, ni la de pruebas. Nada de `DROP DATABASE`, `DROP TABLE`, `TRUNCATE`, `DELETE` sin `WHERE`, `docker compose down -v`, `docker volume rm`, `supabase db reset`, `flyway clean`, borrar un archivo `.sqlite` ni migraciones que eliminen tablas o columnas con datos. Si una tarea parece necesitarlo, se para y se le pregunta al dueño del repo; nada más lo autoriza.
- Migraciones, datos nuevos y CRUD completo se prueban solo en una base de pruebas aparte: mismo esquema (aplicando las migraciones) y llena solo con datos inventados. Nada de datos reales, ni copias de ellos, ni datos parecidos. Si algo falla ahí, a la base original no le pasa nada.
- Las pruebas nunca se conectan a la base real: usan una base en memoria o su propia variable de conexión de pruebas, y fallan si esa variable falta.
- Antes de cualquier cambio de esquema en una base real, respaldo verificado.

## Comandos

- Instalar: `cd app && pip install -r requirements.txt` (en Linux, `pyzbar` necesita `libzbar0`).
- Probar todo: `cd app && python -m pytest app/test` (45 pruebas). El CI corre `python -m pytest app/test -v --junitxml=test-results.xml` en cada PR a `master` y publica el resumen.
- Crear el primer usuario: `cd app && flask --app run.py crear-usuario <nombre>` (pide la contraseña).
- Correr: `cd app && python run.py` (puerto 5000). Con Docker: copiar `.env.example` como `.env`, poner `SECRET_KEY` y `docker compose up`.
- Entregar: `node ~/repos/herramientas/skills/git/entregar.js "tipo: descripción" --probar "cd app && python -m pytest app/test"`.

## Reglas

- Todo en español: commits, PR, issues y textos de la interfaz.
- Una funcionalidad por rama y por PR, con su issue; commits `tipo: descripción`.
- Nada de force, reset --hard, amend ni rebase sobre lo publicado; se corrige con `git revert`.
- Sin atribución a herramientas de IA en commits, PRs ni archivos. `CLAUDE.md` y `.claude/` nunca se suben.
- Archivos de código de máximo 700 líneas y casi sin comentarios.
- El `.env` real no se sube; las variables van documentadas en `.env.example`.
- Se construye lo que pide la guía, con la estructura de carpetas y los nombres que enseña, sin agregar funcionalidades que la guía no pide.
- El código modelo de la guía solo sirve de referencia; nunca se copia.
- Comentarios y textos mínimos, con redacción natural.
- Toda ruta, menos el login, pide sesión. Las contraseñas se guardan con hash de Werkzeug, nunca en texto plano.
- Todo lo nuevo entra con sus pruebas en `app/app/test/`.

## Estructura

- `app/run.py`: arranque de la app y creación de tablas.
- `app/config.py`: base SQLite y `SECRET_KEY` desde el entorno.
- `app/app/__init__.py`: fábrica de la app, registro de blueprints, sesión obligatoria y comando `crear-usuario`.
- `app/app/models/`: usuarios, autores, libros, préstamos (`loans`), computadoras, préstamos de computadoras (`cloans`) y salas.
- `app/app/routes/`: un blueprint por módulo, más `auth.py` para entrar y salir.
- `app/app/templates/`: `base.html`, `menu.html`, `login.html` y una carpeta de vistas por módulo.
- `app/app/static/`: estilos, favicon, logo del SENA y lector QR (`html5-qrcode.min.js`).
- `app/app/test/`: pruebas con pytest; `conftest.py` arma la app y el cliente de prueba.
- `docker-compose.yml`: corre la app con `python:3.12-slim` montando `app/` en el puerto 5000.
- `app/Dockerfile`: imagen de trabajo con Python 3.12 Alpine y las dependencias.
- `docs/capturas/`: imágenes del README.
- `.github/workflows/tests.yml`: CI de pruebas.
