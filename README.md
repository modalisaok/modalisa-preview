# MODALISA — Versión de prueba (GitHub Pages)

Esta es la **versión de prueba del rediseño 2026**, con la última versión aprobada, incluido el hero móvil optimizado.
No toca `www.modalisa.com.ar` ni el repositorio original (**3PACKS**).

Va a quedar publicada en: **https://USUARIO.github.io/modalisa-preview/**

---

## Cómo publicarla (unos 10 minutos, sin instalar nada)

1. En GitHub tocá **+ → New repository**.
   - Nombre: `modalisa-preview`.
   - Marcalo **Public**, porque GitHub Pages gratis lo necesita.
   - Tocá **Create repository**.
2. Descomprimí el ZIP en tu computadora.
3. En el repo nuevo, tocá **uploading an existing file**. GitHub acepta hasta 100 archivos por vez, así que son **3 tandas**:

   | Tanda | Qué arrastrar | Archivos |
   |---|---|---|
   | 1 | la carpeta `img` **solo con** `productos` adentro (`img/productos`) | 86 |
   | 2 | `index.html`, `guia.html`, `robots.txt`, `README.md`, `.nojekyll`, `assets/`, `productos/`, `img/opiniones`, `img/campana` e `img/marca` | 63 |
   | 3 | `combos/` y `packs/` | 40 |

   Después de cada tanda, tocá **Commit changes**.
4. Andá a **Settings → Pages**. En "Branch" elegí `main` y la carpeta `/ (root)`, y tocá **Save**.
5. Esperá 1 o 2 minutos y recargá esa página. Arriba aparece el link. Abrilo en la computadora y en el celular.

> En Mac, `.nojekyll` es un archivo oculto y puede no aparecer al arrastrar. No pasa nada: la web funciona igual sin él.

**No agregues un archivo `CNAME`.** Si lo agregás, la prueba intenta usar tu dominio real.

Para borrar la prueba cuando termines: **Settings → (abajo de todo) Delete this repository**.

---

## Qué incluye

```
index.html            Home nueva (hero móvil optimizado, catálogo, opiniones, FAQ)
productos/            20 fichas de producto (galería, precios por cantidad, talles, colores, WhatsApp)
assets/site.css       Estilos
assets/site.js        Funciones (filtros, galería, formulario +200/+500/marca, mensajes de WhatsApp)
img/productos/        Fotos reales de los 20 productos + tablas de talles + tarjetas de colores (WebP)
img/opiniones/        Las 21 opiniones de clientes (capturas originales)
img/campana/          Fotos de campaña (perchas, detalles de cuello y costuras, colores)
img/marca/            Logo MODALISA (negro y blanco) e imagen para compartir
guia.html             Guía para emprendedores (original, sin cambios de contenido)
packs/                Página de Packs (original, sin cambios de contenido)
combos/               Página de Combos (original, con sus 38 fotos)
robots.txt            Bloquea buscadores
.nojekyll             Le indica a GitHub que publique los archivos tal cual
```

Todas las rutas son relativas, así que funciona dentro de `/modalisa-preview/` sin servidor, sin comandos y sin instalar nada.
La revisé en una ruta igual a la de GitHub Pages: 24 páginas, 0 errores, 0 imágenes rotas y ningún link que lleve a la web vieja.

## Diferencias con la versión final (solo en esta prueba)
- **Franja amarilla "VERSIÓN DE PRUEBA"** arriba de todas las páginas.
- **Sin Meta Pixel**, para que las pruebas no cuenten como visitas. La versión final lo conserva.
- **`noindex` en todas las páginas y `robots.txt` bloqueado:** Google no la indexa.
- En Packs, "Volver al inicio" lleva a la home de la prueba, no a la web vieja.
- Las etiquetas `canonical` apuntan a modalisa.com.ar a propósito, para que Google nunca tome esta copia como la oficial. No son links que alguien pueda tocar.

## Funciona de verdad
- **Los botones de WhatsApp envían mensajes reales** al 11 2849-2979. Ahora todos usan el formato `wa.me/5491128492979`, el mismo que ya usaban la guía, packs y combos.
- El formulario +200 / +500 / marca propia abre WhatsApp con los datos completados.

## Pendientes conocidos
1. **Mínimo de compra:** la FAQ dice 12 unidades (texto de la web actual), pero las escalas de precio arrancan en 6. Falta confirmar.
2. **Tablas de talles faltantes:** los 9 productos SPUN (sublimación) no tienen tabla. La ficha invita a pedirla por WhatsApp.
3. **Tablas compartidas:** Morelia AcidWash usa la tabla Oversize y Buzo Felipe usa la tabla de buzos ("c/bolsillo o cuello redondo"), igual que en la web actual.
4. **Fotos sin modelo:** el Conjunto Chaleco + Bermuda y las Sudaderas tienen fotos de producto sin modelo, igual que en la web actual.
5. **Sección "Somos fabricantes":** faltan fotos o videos del taller (corte, confección).
6. **Repo público:** como el repo es público, cualquiera que tenga el link puede verla, aunque no aparece en Google.
