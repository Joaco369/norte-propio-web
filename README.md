# Norte propio — web

Landing de la app y sus páginas legales. HTML y CSS estáticos, sin dependencias ni build.

| Página | Archivo | URL |
|---|---|---|
| Inicio | `index.html` | `/` |
| Privacidad | `privacidad/index.html` | `/privacidad/` |
| Términos | `terminos/index.html` | `/terminos/` |

Los enlaces son relativos, así que el sitio funciona tanto en `usuario.github.io/norte-propio-web/` como en un dominio propio.

## Ver en local

```bash
python3 -m http.server 4173
```

y abrir http://localhost:4173.

## Publicar en GitHub Pages

1. Crear el repo en GitHub (público: Pages en repos privados requiere plan pago) y subir esto.
2. Settings → Pages → Source: *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. Con dominio propio: escribirlo en *Custom domain* (crea el archivo `CNAME`), cargar en el registrador los registros DNS que indica GitHub y activar *Enforce HTTPS*.

## Pendientes antes de publicar la app

- [ ] **Mail de soporte**: reemplazar el bloque "Contacto" en `privacidad/` y `terminos/` (hay un comentario en cada uno) y sumarlo al pie. En la app va en `AppLinks.supportEmail`.
- [ ] **Enlace a App Store**: cuando haya ID, reemplazar "Muy pronto en App Store" en `index.html` por la insignia oficial (https://developer.apple.com/app-store/marketing/guidelines/).
- [ ] **Dominio**: decidir el nombre y configurarlo (paso 3).
- [ ] **Revisión legal** de los textos.

## Textos legales

Son los mismos que los de la app (`Localizable.strings`, claves `legal.privacy.*` y `legal.terms.*`). Si cambia uno, hay que cambiar el otro y la fecha de actualización. La web agrega una sección, "Este sitio", sobre el propio sitio web.
