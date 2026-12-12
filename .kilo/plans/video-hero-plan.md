# Plan: Video Hero Background Implementation

## Contexto
- Hero actual usa imágenes WebP responsivas (480/768/1200/1920)
- Usuario quiere reemplazar con video MP4
- Dos archivos listos: `1280_hero_src.mp4` (720p) y `1920_hero_src.mp4` (1080p), ~21 MB c/u
- WebM descartado por peso excesivo
- Hosting: IIS/Ferozo (shared hosting, FTP deploy)

## Decisiones resueltas

| Decisión | Elección | Justificación |
|----------|----------|---------------|
| **Ubicación archivos** | `public/videos/` | Servidos estáticamente en `/videos/...`, no pasan por Vite, ideales para archivos >10 MB |
| **Resoluciones** | 2 (1080p desktop, 720p móvil) | Balance calidad/peso; 21 MB cada uno es aceptable para shared hosting |
| **Formato** | Solo MP4 (H.264) | Compatibilidad universal; WebM descartado |
| **Comportamiento** | Autoplay + mute + loop + playsinline | Estándar hero video |
| **Poster** | Frame inicial como WebP (~50 KB) | Evita flash de contenido mientras carga video |
| **Accesibilidad** | `prefers-reduced-motion` → mostrar poster estático | WCAG 2.3.3 |
| **Mobile/desktop switch** | Media query en `<source media="">` | Navegador elige automáticamente |

## Estructura de archivos

```
public/
├── videos/
│   ├── 1280_hero_src.mp4    (720p, móvil)
│   └── 1920_hero_src.mp4    (1080p, desktop)
├── hero-poster.webp         (poster frame, ~50 KB)
```

## Cambios en código

### 1. Home.jsx - Reemplazar `<picture>` por `<video>`
```jsx
<video
  autoPlay
  muted
  loop
  playsInline
  poster="/hero-poster.webp"
  sx={{
    position: 'absolute',
    inset: 0,
    width: '100%',
    height: '100%',
    objectFit: 'cover',
  }}
>
  <source src="/videos/1280_hero_src.mp4" type="video/mp4" media="(max-width: 767px)" />
  <source src="/videos/1920_hero_src.mp4" type="video/mp4" />
</video>
```

### 2. Generar poster
- Extraer frame 0s del video 1920 → convertir a WebP 1920x1080 quality 80
- Guardar en `public/hero-poster.webp`

### 3. Limpieza
- Eliminar imports de hero WebP antiguos (`hero480`, `hero768`, `hero1200`, `hero1920`)
- Eliminar `<picture>` y `<Box component="img">` del hero

## Validación
- [ ] Video autoplay/mute/loop funciona en Chrome/Firefox/Safari/Edge
- [ ] Mobile (<768px) carga 1280_hero_src.mp4
- [ ] Desktop (≥768px) carga 1920_hero_src.mp4
- [ ] Poster visible mientras carga
- [ ] `prefers-reduced-motion: reduce` → muestra solo poster (sin video)
- [ ] Build + deploy FTP → videos accesibles en `/videos/*.mp4`

## Rollback
- Git revert Home.jsx + restaurar imports + volver a `<picture>` con WebP

## Próximos pasos (implementación)
1. Copiar MP4s a `public/videos/`
2. Generar `public/hero-poster.webp`
3. Editar `Home.jsx` según spec arriba
4. `npm run build` → verificar `dist/videos/` y `dist/hero-poster.webp`
5. Deploy FTP completo