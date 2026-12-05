# Mi Credencial Demo (Android)

Proyecto Android nativo (Java) que muestra la interfaz de demostración dentro de un WebView local. No requiere conexión a internet al ejecutarse.

## Compilar
Requisitos: Android Studio, JDK 17 y Android SDK Platform 35.
1. Abrir esta carpeta desde Android Studio.
2. Esperar la sincronización de Gradle.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK debug: `app/build/outputs/apk/debug/app-debug.apk`.

## Compilación en GitHub Actions
Subir el contenido del ZIP a un repositorio GitHub y ejecutar Actions > Build Android APK > Run workflow. El APK quedará en Artifacts como `MiCredencialDemo-debug`.

## Alcance
Aplicación de demostración visual. Frente/dorso, cambio de color, detalle ficticio y activar/desactivar son interacciones locales. No representa una credencial oficial ni valida identidad, afiliación o cobertura.
