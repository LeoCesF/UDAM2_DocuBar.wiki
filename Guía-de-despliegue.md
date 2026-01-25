# 🚀 Guía de Despliegue y Distribución

Esta sección detalla los pasos necesarios para generar los paquetes instalables de la aplicación.

> **⚠️ Nota sobre el Modo Release:**
> [cite_start]Para distribuir la aplicación a usuarios finales, siempre debemos compilar en modo **Release**[cite: 104]. [cite_start]A diferencia del modo *Debug*, el modo Release utiliza compilación AOT (Ahead Of Time), elimina las herramientas de depuración y optimiza el tamaño y rendimiento del binario[cite: 106, 107, 108].

---

## 🤖 Android: APK y AAB

### 1. APK (Android Package)
[cite_start] Es el archivo instalable directamente en el dispositivo [cite: 28].
* [cite_start]**Uso:** Ideal para instalar en móviles de prueba o descarga directa desde una web interna[cite: 31, 32].
* **Comando:**
  ```bash
  flutter build apk --release