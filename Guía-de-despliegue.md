# 🚀 Guía de Despliegue y Distribución

Esta sección detalla cómo preparar y generar los ejecutables finales de la aplicación para las distintas plataformas soportadas.

> **⚠️ Nota Importante sobre Modos de Compilación:**
> Para distribuir la aplicación, siempre debemos usar el modo **Release**. [cite_start]A diferencia del modo *Debug* (usado para desarrollar), el modo Release compila el código "Ahead of Time" (AOT), elimina las herramientas de depuración y optimiza el rendimiento y tamaño del binario[cite: 104, 105, 106].

---

## 🤖 Android

En el ecosistema Android existen dos formatos principales de empaquetado. [cite_start]Es fundamental firmar la aplicación con un **Keystore de producción** para garantizar su autenticidad[cite: 240, 245].

### 1. Preparación
[cite_start]Asegúrate de configurar la versión en el `pubspec.yaml` (ej: `1.0.0+1`), donde el primer número es la versión visible y el `+1` es el código de versión interno[cite: 211, 212].

### 2. Generación del Ejecutable

#### Opción A: APK (Instalación Directa)
Es un archivo instalable directamente en el dispositivo. [cite_start]Ideal para pruebas internas o distribución en la web de la empresa[cite: 28, 30].

```bash
flutter build apk --release