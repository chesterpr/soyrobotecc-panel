# SoyRobotecc — Panel

Panel SoyRobotecc en Node.js, sin dependencias: crea usuarios con token, acceso por enlace que caduca y redirige a Plex ya logueado.

## Arranque

```
node server.js
```

El servidor escucha en el puerto de la variable `PORT` o en el `3000` si no está definida. En Render, `render.yaml` define `PORT=10000` y el comando de arranque `node server.js`.

## Rutas

- `GET /` — panel web (`public/index.html`)
- `POST /api/login` — inicio de sesión del administrador
- `GET /api/users` y `POST /api/users` — listar y crear usuarios
- `GET /api/settings` y `POST /api/settings` — configuración del servidor Plex
- `GET /api/access/:username` — enlace de acceso de un usuario
- `GET /access?token=...` — puerta de acceso que redirige a Plex

Los usuarios se guardan en `db.json`, que el servidor crea solo al arrancar. No publiques ese archivo.

## Seguridad

Antes de usar el panel en público, cambia la contraseña de admin: en `server.js`, sustituye el marcador `REEMPLAZAR_POR_HASH_SHA256_DE_TU_NUEVA_CONTRASENA` por el hash SHA-256 de tu nueva contraseña. No compartas contraseñas ni tokens en el repositorio.
