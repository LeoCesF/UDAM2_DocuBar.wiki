🚀 Guía de Despliegue y Distribución

Esta sección detalla los pasos necesarios para generar los paquetes instalables de la aplicación para las diferentes plataformas soportadas.

    ⚠️ Nota sobre el Modo Release: Para distribuir la aplicación a usuarios finales, siempre debemos compilar en modo Release. A diferencia del modo Debug, el modo Release utiliza compilación AOT (Ahead Of Time), elimina las herramientas de depuración y optimiza el tamaño y rendimiento del binario.

🔐 0. Seguridad y Claves de Firma (Importante)

Para generar versiones Release, es necesario firmar la aplicación. Nunca subas archivos de claves o contraseñas al repositorio.
Buenas Prácticas:

    Archivos Ignorados: Asegúrate de que tu .gitignore incluya:

        *.jks o *.keystore

        key.properties

        ios/Runner/ExportOptions.plist

        .env (si usas variables de entorno)

    Configuración Android: Crea un archivo android/key.properties localmente (no lo subas) con este formato:
    Properties

    storePassword=tu_password_del_store
    keyPassword=tu_password_de_la_llave
    keyAlias=tu_alias
    storeFile=../ubicacion_de_tu_keystore.jks

🤖 1. Android: APK y AAB
A. APK (Android Package)

    Es el archivo instalable directamente en el dispositivo.

    Uso: Ideal para pruebas internas (QA), distribución manual o descarga directa desde una web corporativa.

    Comando:
    Bash

    flutter build apk --release

    Ubicación del archivo: build/app/outputs/flutter-apk/app-release.apk

B. AAB (Android App Bundle)

    Es el formato requerido por Google Play Store.

    Uso: Obligatorio para subir a la tienda. Google usa este archivo para generar APKs optimizados para cada dispositivo (Play Feature Delivery).

    Comando:
    Bash

    flutter build appbundle --release

    Ubicación del archivo: build/app/outputs/bundle/release/app-release.aab

🍎 2. iOS: IPA (Requiere macOS)

Para generar el archivo .ipa necesario para TestFlight o la App Store, debes tener configurado tu Provisioning Profile y Certificate en Xcode.
Pasos de compilación:

    Asegúrate de que los certificados de distribución están instalados en el Keychain.

    Ejecuta el comando de construcción:
    Bash

    flutter build ipa --release

        Nota: Si no especificas --export-options-plist, el comando generará un archivo .xcarchive.

    Ubicación: build/ios/archive/Runner.xcarchive

    Validación y Subida:

        Abre el archivo generado con Xcode o utiliza la app Transporter para subir el binario a App Store Connect.

🌐 3. Web

La compilación web genera una carpeta con archivos estáticos (HTML, CSS, JS) listos para ser servidos.
Comando:
Bash

flutter build web --release

    Opcional: Si necesitas un renderizado específico (mejor rendimiento vs compatibilidad): flutter build web --web-renderer html --release (Menor tamaño) flutter build web --web-renderer canvaskit --release (Mejor rendimiento gráfico)

Despliegue:

    Ubicación: Todo el contenido se genera en build/web/.

    Advertencia: No intentes abrir el index.html directamente desde el explorador de archivos. Debes subir el contenido de la carpeta a un servicio de hosting (Firebase Hosting, Vercel, AWS S3) o servirlo mediante un servidor HTTP local.

💻 4. Windows (.exe)

Para compilar en Windows, necesitas tener instalado Visual Studio (no VS Code) con la carga de trabajo "Desarrollo para el escritorio con C++".
Comando:
Bash

flutter build windows --release

Distribución (¡Muy Importante!):

El archivo .exe no funciona por sí solo. Para que la aplicación funcione en otro ordenador, debes distribuir toda la carpeta de salida.

    Ubicación: build/windows/runner/release/

    Qué entregar al usuario:

        Debes comprimir (ZIP) todo el contenido de la carpeta release.

        Alternativamente, usa una herramienta como Inno Setup para crear un instalador único (setup.exe) que empaquete todos los archivos y librerías (.dll) necesarios.