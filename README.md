# Jugador 2 Romántico

Aplicación web estática con creador de aventuras y enlaces privados para compartir.

## Publicar en Netlify

1. Descomprime el ZIP.
2. Crea un repositorio privado en GitHub y sube el contenido de esta carpeta (recomendado), o usa Netlify CLI desde tu computadora.
3. En Netlify, importa el repositorio. El directorio de publicación es `public`; las funciones están en `netlify/functions`.
4. En **Site configuration → Environment variables**, crea `ADMIN_KEY` con una contraseña larga y única.
5. Despliega el sitio. Las funciones de Netlify y Netlify Blobs guardan los juegos.
6. Abre tu dominio Netlify y crea el juego. Introduce el mismo `ADMIN_KEY` para publicar.
7. Copia el enlace privado generado y envíalo a tu novia.

## Desarrollo local

Requiere Node.js 18+.

```bash
npm install
npx netlify dev
```

Configura `ADMIN_KEY` en un archivo `.env` local antes de ejecutar `netlify dev`:

```env
ADMIN_KEY=pon-aqui-una-clave-larga
```

## Privacidad y límites

- Cada juego usa un identificador aleatorio y un secreto aleatorio dentro del enlace.
- La función almacena el hash del secreto y verifica el enlace al leer.
- `ADMIN_KEY` evita que terceros publiquen juegos en tu sitio.
- Quien tenga el enlace puede abrir el juego; no lo publiques en redes abiertas.
- El prototipo limita el JSON a 450 KB. Las fotos todavía no están implementadas como carga persistente; se pueden añadir con almacenamiento de objetos y compresión.
- El creador y el juego están en español y son adaptables a móviles.

## Personalización

Edita `public/styles.css` para colores y diseño, y `public/app.js` para mecánicas, preguntas y niveles.
