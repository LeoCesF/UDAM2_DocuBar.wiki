🚀 Guía de Despliegue y Distribución

Esta sección detalla los pasos necesarios para generar los paquetes instalables de la aplicación para las diferentes plataformas soportadas.

    ⚠️ Nota sobre el Modo Release:  
    Para distribuir la aplicación a usuarios finales, siempre debemos compilar en modo Release.
    A diferencia del modo Debug, el modo Release utiliza compilación AOT (Ahead Of Time), elimina herramientas de depuración y optimiza tamaño y rendimiento del binario.

🔐 0. Seguridad y Claves de Firma (Importante)

Para generar versiones Release, es necesario firmar la aplicación. Nunca subas archivos de claves o contraseñas al repositorio.
Buenas Prácticas
Archivos Ignorados

Asegúrate de que tu .gitignore incluya:
Código

*.jks
*.keystore
key.properties
ios/Runner/ExportOptions.plist
.env

Configuración Android

Crea un archivo local android/key.properties (no lo subas) con este contenido:
properties

storePassword=tu_password_del_store
keyPassword=tu_password_de_la_llave
keyAlias=tu_alias
storeFile=../ubicacion_de_tu_keystore.jks

🤖 1. Android: APK y AAB
A. APK (Android Package)

    Archivo instalable directamente en el dispositivo.

    Ideal para pruebas internas (QA), distribución manual o descarga directa.

Comando
bash

flutter build apk --release

Ubicación
Código

build/app/outputs/flutter-apk/app-release.apk

B. AAB (Android App Bundle)

    Formato requerido por Google Play Store.

    Obligatorio para subir a la tienda.

    Google genera APKs optimizados desde este archivo.

Comando
bash

flutter build appbundle --release

Ubicación
Código

build/app/outputs/bundle/release/app-release.aab

🍎 2. iOS: IPA (Requiere macOS)

Para generar el archivo .ipa necesario para TestFlight o App Store, debes tener configurado tu Provisioning Profile y Certificate en Xcode.
Pasos de compilación

    Asegúrate de que los certificados de distribución están instalados en el Keychain.

    Ejecuta:

bash

flutter build ipa --release

    Nota: Si no especificas --export-options-plist, el comando generará un archivo .xcarchive.

Ubicación
Código

build/ios/archive/Runner.xcarchive

Validación y Subida

    Abre el archivo generado con Xcode
    o

    Usa la app Transporter para subir el binario a App Store Connect.

🌐 3. Web

La compilación web genera una carpeta con archivos estáticos (HTML, CSS, JS) listos para ser servidos.
Comando
bash

flutter build web --release

Opcional: Renderizado específico
bash

flutter build web --web-renderer html --release       # Menor tamaño
flutter build web --web-renderer canvaskit --release  # Mejor rendimiento gráfico

Despliegue

    Ubicación de salida:

Código

build/web/

    ⚠️ Advertencia:  
    No abras index.html directamente desde el explorador de archivos.
    Debes subir el contenido a un hosting (Firebase Hosting, Vercel, AWS S3) o servirlo mediante un servidor HTTP.

💻 4. Windows (.exe)

Para compilar en Windows, necesitas Visual Studio (no VS Code) con la carga de trabajo "Desarrollo para el escritorio con C++".
Comando
bash

flutter build windows --release

Distribución (Muy Importante)

El archivo .exe no funciona por sí solo. Debes distribuir toda la carpeta de salida.
Ubicación
Código

build/windows/runner/release/

Qué entregar al usuario

    Comprimir (ZIP) todo el contenido de la carpeta release.

    Alternativamente, usar Inno Setup para crear un instalador (setup.exe) que incluya todas las librerías necesarias.