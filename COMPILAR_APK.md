# Cómo compilar el APK de Crónica de Eldiron

Este paquete contiene el proyecto **Android (WebView nativo con aceleración por hardware)** listo con la última **Edición de Jugador** (`app/src/main/assets/index.html`).

## Opción 1: Automático sin instalar nada (GitHub Actions)
1. Sube esta carpeta a un repositorio nuevo en GitHub.
2. Ve a la pestaña **Actions** y ejecuta **"Compilar APK - Cronica de Eldiron"**.
3. Al terminar (~2 minutos), descarga el archivo **`cronica-de-eldiron-apk`** (`app-debug.apk`) e instálalo en tu teléfono Android.

## Opción 2: Con Android Studio en tu PC
1. Abre esta carpeta con **Android Studio**.
2. Espera a que Gradle sincronice.
3. Ve al menú **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. El archivo quedará en `app/build/outputs/apk/debug/app-debug.apk`.

## Características incluidas en la app
- Pantalla completa horizontal (`sensorLandscape`) sin barras de sistema.
- Aceleración por hardware (`LAYER_TYPE_HARDWARE`) para mantener 60 FPS.
- `localStorage` activado para **guardar tus personajes**, progreso y tiempos de mazmorras.
- Audio habilitado para habilidades y efectos de combate.
