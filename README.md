# Copias ia-server

Sitio estático con la página de presentación y la política de privacidad de **Copias ia-server**, una herramienta personal que guarda las copias de seguridad de un servidor doméstico en Google Drive usando [rclone](https://rclone.org).

Este repositorio contiene solo las páginas públicas. No incluye el programa que sube las copias ni su configuración.

## Publicación

Se sirve con GitHub Pages desde la rama `main` (carpeta raíz): https://franzawc.github.io/copias-ia-server/

Un cambio en `main` se publica solo, sin paso de compilación.

## Contenido

| Archivo | Descripción |
|---|---|
| `index.html` | Qué es la herramienta y qué hace: sube las copias nuevas cada noche, revisa cuáles ya subió y borra las que ella misma subió hace más de 30 días. |
| `privacidad.html` | Política de privacidad: qué datos usa, para qué, con quién los comparte y cómo revocar el acceso. |
| `estilo.css` | Estilos compartidos por ambas páginas, con tema claro y oscuro según el sistema. |

Ambas páginas explican que la herramienta solo pide el permiso `drive.file` de Google Drive, es decir, que solo ve los archivos que ella misma creó.

## Ver en local

No hay dependencias ni build. Basta con abrir `index.html` en el navegador, o servir la carpeta:

```bash
python3 -m http.server 8000
```

y abrir http://localhost:8000.

## Mantenerlo al día

El texto de las dos páginas debe coincidir con lo que la herramienta hace de verdad (permisos, retención de 30 días, quién tiene acceso). Si cambia alguno de esos datos, actualiza `index.html` y `privacidad.html` y la fecha de "Última actualización" al pie de cada una.
