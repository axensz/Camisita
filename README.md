# Camisita 👕

Closet virtual privado para dos personas: cada usuario sube fotos de sus prendas, las clasifica y arma outfits visuales. Funciona como web app y APK con la misma base de código.

La primera versión usa render **2D/2.5D** (canvas tipo "collage inteligente" sobre maniquí/lienzo). La visualización 3D avanzada (Three.js, avatares, try-on con IA) queda para fases posteriores.

## MVP (Fase 1)

- Registro/login para dos usuarios.
- Subir imagen de prenda y quitar fondo (automático o recorte manual).
- Clasificar por tipo: camiseta, pantalón, zapatos, chaqueta, accesorios.
- Guardar color, ocasión, temporada, marca, estado y notas.
- Armar outfits combinando prendas en canvas (arriba, abajo, zapatos, accesorios).
- Guardar outfits y marcar como usados (historial).
- Web + APK desde el mismo código.

## Stack

| Necesidad     | Herramienta                         |
| ------------- | ----------------------------------- |
| Web app       | React + Vite                        |
| APK           | Capacitor                           |
| UI            | Tailwind CSS + shadcn/ui            |
| Estado        | Zustand                             |
| Formularios   | React Hook Form + Zod               |
| DB / Auth     | Supabase (PostgreSQL + Auth)        |
| Imágenes      | Supabase Storage                    |
| Canvas 2D     | Konva.js                            |
| Quitar fondo  | Photoroom API / remove.bg / MediaPipe |
| Offline/cache | IndexedDB                           |
| Deploy web    | Vercel o Netlify                    |
| 3D (futuro)   | Three.js + React Three Fiber, model-viewer (GLB/glTF) |

## Arquitectura

```txt
Usuario
  ↓
Web / APK (React + Capacitor)
  ↓
Supabase Auth
  ↓
Supabase Database (PostgreSQL)
  ↓
Supabase Storage (imágenes)
  ↓
Canvas (Konva.js) para visualización
```

Flujo del editor visual:

```txt
Prenda subida → Remover fondo → PNG transparente → Canvas → Usuario acomoda capas → Guardar outfit
```

## Modelo de datos

```sql
users
- id
- name
- email
- avatar_url
- created_at

garments
- id
- user_id
- name
- category
- subcategory
- color
- brand
- size
- season
- occasion
- image_url
- image_no_bg_url
- model_3d_url
- notes
- created_at

outfits
- id
- user_id
- name
- occasion
- weather
- preview_image_url
- created_at

outfit_items
- id
- outfit_id
- garment_id
- layer_order
- position_x
- position_y
- scale
- rotation

wear_logs
- id
- user_id
- outfit_id
- worn_date
- notes
```

### Categorías iniciales

```txt
Parte superior: camiseta, camisa, hoodie, chaqueta, blazer
Parte inferior: jean, pantalón, short, falda
Calzado:        tenis, botas, sandalias, formales
Accesorios:     gorra, bolso, reloj, gafas, correa
Otros:          vestido, enterizo, ropa deportiva
```

## Roadmap por fases

### Fase 1 — MVP funcional
Login, crear closet, subir prendas, quitar fondo, categorizar, crear outfit visual 2D, guardar outfits, ver historial.

### Fase 2 — Experiencia inteligente
Recomendaciones por color, filtros por ocasión, outfits por clima, favoritos, estadísticas de uso (prendas más/menos usadas), calendario de outfits.

### Fase 3 — Visualización avanzada
Avatar base (masculino/femenino/neutral), modelos 3D genéricos `.glb`, visualizador con Three.js / React Three Fiber, AR con model-viewer.

### Fase 4 — IA
Detección automática de tipo de prenda y color dominante, remoción de fondo automática, sugerencia de outfits, virtual try-on con imagen personal (investigación: Dress Code, ClothFit, Gaussian Wardrobe).

## Referentes

- [Whering](https://whering.co.uk/) — closet digital social, outfits, combinar prendas.
- [Acloset](https://apps.apple.com/us/app/acloset-ai-fashion-assistant/id1542311809) — closet con IA, recomendaciones diarias, virtual try-on.
- [OpenWardrobe](https://apps.apple.com/us/app/openwardrobe/id1549029468) — outfits, costo por uso, IA estilista, closets compartidos.
- [Stylebook](https://www.stylebookapp.com/) — outfits, packing lists, calendario, estadísticas.
- Google Photos está lanzando funciones tipo ["AI wardrobe"](https://www.theverge.com/tech/920420/google-photos-ai-try-on-wardrobe) — mercado activo.

## Recursos técnicos

- [Capacitor](https://capacitorjs.com/) — apps Android/iOS/PWA con tecnología web.
- [Supabase Storage](https://supabase.com/docs/guides/storage) — archivos generados por usuarios.
- [Konva.js](https://konvajs.org/) — canvas 2D con capas, mover/escalar/rotar.
- [Three.js](https://threejs.org/) / [React Three Fiber](https://r3f.docs.pmnd.rs/) — render 3D.
- [model-viewer](https://modelviewer.dev/) — modelos GLB/glTF y AR.
- [MediaPipe Image Segmenter](https://developers.google.com/edge/mediapipe/solutions/vision/image_segmenter) — segmentación de persona/ropa/accesorios.
- [Google Drive API](https://developers.google.com/workspace/drive/api/guides/about-sdk) — opción de backup/exportación.
