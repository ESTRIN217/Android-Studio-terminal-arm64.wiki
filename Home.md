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