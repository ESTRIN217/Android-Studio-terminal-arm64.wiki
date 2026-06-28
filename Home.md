Welcome to the Android-Studio-en-termux wiki!
## [🚀 Instalación y Configuración](https://github.com/ESTRIN217/Android-Studio-in-termux/blob/main/Instalaci%C3%B3n%20y%20Configuraci%C3%B3n.md)

### ⏬ 1. Obtención de binarios
Necesitaremos ambos paquetes para realizar un "híbrido" funcional:

1.  **Android Studio (Linux 64-bit):** [Descargar aquí](https://developer.android.com/studio?hl=es-419)
2.  **IntelliJ IDEA Community (Linux ARM64):** [Descargar aquí](https://www.jetbrains.com/idea/download/?section=linux)

> [!IMPORTANT]
> Asegúrate de descargar la versión **Linux ARM64** de IntelliJ IDEA. Los archivos para Windows o Linux x86 no funcionarán en esta arquitectura.

---


### 📂 2. Preparación del sistema

Puedes usar un gestor gráfico o la terminal dentro de tu entorno Linux:

```bash
# Extraer Android Studio
tar -xzvf android-studio-*-linux.tar.gz

# Extraer IntelliJ IDEA
tar -xzvf ideaIC-*-aarch64.tar.gz
```

### 💉 3. Aplicación del parche ARM64
Android Studio no incluye por defecto binarios nativos para ARM64 en Linux. Vamos a mover los de IntelliJ (que sí los tiene) hacia la carpeta de Android Studio.

Acción: Reemplaza el contenido de las siguientes carpetas en android-studio/lib/ con las carpetas correspondientes de idea/lib/:

android-studio/lib/jna/ ⬅️ (Reemplazar con) ⬅️ idea/lib/jna/

android-studio/lib/native/ ⬅️ (Reemplazar con) ⬅️ idea/lib/native/

android-studio/lib/pty4j/ ⬅️ (Reemplazar con) ⬅️ idea/lib/pty4j/

android-studio/lib/skiko-awt-runtime-all/ ⬅️ (Reemplazar con) ⬅️ idea/lib/skiko-awt-runtime-all/