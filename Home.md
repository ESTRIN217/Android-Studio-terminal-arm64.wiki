Welcome to the Android-Studio-terminal-arm64 wiki!
## [🚀 Instalación y Configuración](https://github.com/ESTRIN217/Android-Studio-terminal-arm64/blob/main/Instalaci%C3%B3n%20y%20Configuraci%C3%B3n.md)

> ✅ **Verificado en octubre de 2026** con el guest Debian de la app [Terminal](https://github.com/ESTRIN217/Terminal):
> Android Studio Rabbit 1 (2026.2.1) + IDEA Community 2025.3 aarch64 + skiko 0.144.5 + OpenJDK 25, en 5 GB de RAM.

### ⏬ 1. Obtención de binarios
Necesitaremos ambos paquetes para realizar un "híbrido" funcional:

1.  **Android Studio (Linux):** [Descargar aquí](https://developer.android.com/studio?hl=es-419) — el tarball `*-linux.tar.gz`
2.  **IntelliJ IDEA Community (aarch64):** [Descargar aquí](https://www.jetbrains.com/idea/download/?section=linux) — el artefacto **Linux ARM64**

> [!IMPORTANT]
> Asegúrate de descargar la versión **aarch64/ARM64** de IntelliJ IDEA. Los artefactos x86_64 no traen natives útiles en esta arquitectura. La última Community publicada es la 2025.3 (build 253); con Android Studio ≥ 2026 además hace falta el [Parche skiko](#-3-aplicación-del-parche-arm64--parche-skiko).

---

### 📂 2. Preparación del sistema
Dentro de la sesión Debian de Terminal (o un Linux aarch64 equivalente):

```bash
cd ~
tar -xzf android-studio-*.tar.gz        # → ~/android-studio
tar -xzf idea-*-aarch64.tar.gz          # → ~/idea-IU-253.… (nombre unificado desde 2025.3)
mv idea-IU-* idea-IC
```

### 💉 3. Aplicación del parche ARM64 (+ parche skiko)
Android Studio no incluye binarios nativos para ARM64 en Linux. Se copian los de IDEA (que sí los tiene):

```bash
cp -r ~/idea-IC/lib/jna/*                   ~/android-studio/lib/jna/
cp -r ~/idea-IC/lib/native/*                ~/android-studio/lib/native/
cp -r ~/idea-IC/lib/pty4j/*                 ~/android-studio/lib/pty4j/
cp -r ~/idea-IC/lib/skiko-awt-runtime-all/* ~/android-studio/lib/skiko-awt-runtime-all/
```

**Parche skiko (obligatorio con AS ≥ 2026):** los natives de IDEA Community ya son antiguos para la plataforma de AS; sin este paso el splash muere con `RenderException`/`UnsatisfiedLinkError _nSetFontEdging`:

```bash
SKIKO_DESEADO=$(unzip -p ~/android-studio/lib/intellij.libraries.skiko.jar \
    org/jetbrains/skiko/Version.class | grep -aoE '[0-9]+\.[0-9]+\.[0-9]+' | head -n1)
echo "skiko requerido: $SKIKO_DESEADO"    # Rabbit 1 2026.2.1 → 0.144.5

cd /tmp
curl -LO "https://repo1.maven.org/maven2/org/jetbrains/skiko/skiko-awt-runtime-linux-arm64/${SKIKO_DESEADO}/skiko-awt-runtime-linux-arm64-${SKIKO_DESEADO}.jar"
unzip -j -o "skiko-awt-runtime-linux-arm64-${SKIKO_DESEADO}.jar" libskiko-linux-arm64.so
mv libskiko-linux-arm64.so ~/android-studio/lib/skiko-awt-runtime-all/
```

Todo lo anterior lo automatiza el [script del repositorio](Parcheo-automático.md).

Sigue con [Pasos adicionales](Pasos-adicionales.md) para el `jbr` y el arranque, o resuelve dudas en [Problemas comunes](https://github.com/ESTRIN217/Android-Studio-terminal-arm64/blob/main/Problemas%20comunes.md).
