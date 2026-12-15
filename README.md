# Palotear defectos

Dos páginas estáticas conectadas a Firebase (proyecto `paloteo-b10`, colección `palotes`).

- `index.html`: app para palotear defectos sobre el plano (pantalla táctil, horizontal).
- `resumen.html`: resumen por turno y fecha con mapa de calor. Se abre en `/resumen`.
- `firestore.rules`: reglas provisionales de Firestore (leer y añadir, sin modificar ni borrar).
- `vercel.json`: activa las URLs limpias (`/resumen` en vez de `/resumen.html`).

## Publicar

1. Sube esta carpeta a un repositorio de GitHub.
2. En Vercel: Add New, Project, importa el repositorio. Framework: Other. Sin comando de build. Deploy.
3. Cada cambio que subas a GitHub se publica solo.

## Después de publicar

En Firebase, Authentication, Settings, Authorized domains: añade el dominio de Vercel si en el futuro activas autenticación.
