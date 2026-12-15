# App Almi

App Android para el centro Almi Ikastetxea, hecha en Java.

## Qué tiene

- **Menú lateral** para moverse entre secciones, con animaciones al cambiar de pantalla.
- **Inicio:** logo del centro y lista de cursos.
- **Mapa:** Google Maps centrado en el centro Almi, con su marcador.
- **Galería:** fotos del interior y del exterior en pestañas, cargadas desde internet con Glide. Al tocar una foto se ve en grande.

El código incluye además ejemplos de base de datos local con Room, sensores, cámara y reconocimiento de voz, que están desactivados por defecto.

## Tecnologías

Java · Android SDK (mínimo Android 7.0, API 24) · Room · Google Maps · Glide · ViewPager2 · Material Design

## Cómo ejecutarlo

1. Abre el proyecto en Android Studio.
2. Pon tu clave de Google Maps en `app/src/main/AndroidManifest.xml` (`com.google.android.geo.API_KEY`).
3. Ejecuta la app en un emulador o en tu móvil.
