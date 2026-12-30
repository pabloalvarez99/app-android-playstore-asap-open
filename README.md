# Simple App

Aplicación Android mínima en Kotlin: una pantalla de bienvenida lista para compilar y firmar. Sirve como base para una app nueva.

## Cómo compilarla

Necesitas JDK 17 y el SDK de Android.

```bash
sh gradlew assembleDebug
```

Para firmar la versión de publicación usa tu propio almacén de claves y define estas variables de entorno: `ANDROID_KEYSTORE` (ruta absoluta del archivo), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` y `ANDROID_KEY_PASSWORD`. Después ejecuta `sh gradlew bundleRelease`. Sin ellas, la versión de publicación queda sin firmar.

## Licencia

MIT. Ver [LICENSE](LICENSE).
