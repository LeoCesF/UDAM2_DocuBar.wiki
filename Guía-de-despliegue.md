# 🚀 Guía de Despliegue y Distribución

***

## 🤖 1. Android: APK y AAB
APK (Android Package)

* Archivo instalable directamente en el dispositivo.

▶️ Comando
bash flutter build apk --release

📦 Ubicación

build/app/outputs/flutter-apk/app-release.apk

AAB (Android App Bundle)

* Formato requerido por Google Play Store.

▶️ Comando
bash flutter build appbundle --release

📦 Ubicación

build/app/outputs/bundle/release/app-release.aab

🍎 2. iOS: IPA (Requiere macOS)

Para generar el archivo .ipa necesario para TestFlight o App Store, debes tener configurado tu Provisioning Profile y Certificate en Xcode.
🔧 Pasos de compilación

    Verifica que los certificados de distribución están instalados en el Keychain.

    Ejecuta:

bash

flutter build ipa --release

    💡 Nota:  
    Si no especificas --export-options-plist, se generará un archivo .xcarchive.

📦 Ubicación
Código

build/ios/archive/Runner.xcarchive

☁️ Validación y Subida

    Abre el archivo generado con Xcode,
    o

    Usa la app Transporter para subir el binario a App Store Connect.

🌐 3. Web

La compilación web genera una carpeta con archivos estáticos listos para ser servidos.
▶️ Comando
bash

flutter build web --release

🔧 Opcional: Renderizado específico
bash

flutter build web --web-renderer html --release       # Menor tamaño
flutter build web --web-renderer canvaskit --release  # Mejor rendimiento gráfico

🚀 Despliegue
📦 Ubicación
Código

build/web/

    ⚠️ Advertencia:  
    No abras index.html directamente desde el explorador.
    Debes subir la carpeta a un hosting (Firebase Hosting, Vercel, AWS S3) o servirla con un servidor HTTP.

💻 4. Windows (.exe)

Para compilar en Windows, necesitas Visual Studio con la carga de trabajo "Desarrollo para el escritorio con C++".
▶️ Comando
bash

flutter build windows --release

📦 Distribución (Muy Importante)

El archivo .exe no funciona por sí solo.
Debes distribuir toda la carpeta de salida.
📁 Ubicación
Código

build/windows/runner/release/

📤 Qué entregar al usuario

    Comprimir (ZIP) todo el contenido de la carpeta release.

    O crear un instalador con Inno Setup (setup.exe) que incluya todas las librerías necesarias.