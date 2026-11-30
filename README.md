# Portafolio — José Antonio Finato Padrón

Sitio web estático (una sola página) del portafolio de José Finato Padrón, ingeniero industrial y jefe de obra. Sin framework ni build: HTML + CSS + JavaScript puro, listo para desplegar en Vercel.
Publicado: V4 Fusión.
Actualizado: 30/11/2026 19:06

## Estructura

```
index.html      · página principal (8 secciones + overlays)
styles.css      · estilos y tokens del diseño V4 «Fusión» (estética V2 crema · naranja · madera + estructura simple V3)
main.js         · interacciones (nav, flip de competencias, galerías, menú, toast)
404.html        · página de error
assets/img/     · imágenes optimizadas (WebP) + favicon
assets/cv/      · CV en PDF (pendiente de añadir: CV-ES.pdf / CV-EN.pdf)
```

## Ver en local

No necesita build. Con cualquier servidor estático:

```bash
python -m http.server 8080
# abrir http://localhost:8080
```

(Abrir `index.html` con doble clic también funciona.)

## Desplegar en Vercel

El sitio está desplegado en la cuenta de Vercel de José y conectado a este repo (rama `main`, Framework **Other**, sin build).

Vercel (plan Hobby) solo despliega commits cuyo autor es José. Si sube cambios otra persona, José tiene que hacer después un commit propio (por ejemplo, editar este README en GitHub → **Commit changes** en `main`) para que se publique.

## Pendientes

- Dominio propio (josefinatopadron.com) apuntado a Vercel.
- Confirmar las fechas de Swing Stage y Forklift (hoy «—»).
- Versión en inglés de la web.

Contenido y decisiones: ver `../contenido-portafolio.md` y `../bitacora.md`.
