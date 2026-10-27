# Soluciones a Problemas comunes

La guía detallada de resolución vive en el repo principal:

👉 **[Problemas comunes](https://github.com/ESTRIN217/Android-Studio-terminal-arm64/blob/main/Problemas%20comunes.md)**

Resumen rápido:

1. **Splash con `RenderException: Cannot create surface`** → falta el parche skiko (obligatorio con AS ≥ 2026): sustituye `libskiko-linux-arm64.so` por la versión exacta de [Maven Central](https://repo1.maven.org/maven2/org/jetbrains/skiko/skiko-awt-runtime-linux-arm64/).
2. **Permission denied al ejecutar `studio.sh`** → `chmod +x ~/android-studio/bin/*.sh`.
3. **Flash/glitches de renderizado** → `export _JAVA_OPTIONS="-Dsun.java2d.xrender=false"`.
4. **Cierres por memoria** → `-Xmx2048m` (o menos) en `~/android-studio/bin/studio.vmoptions`; `gradle --stop` para liberar JVMs.
5. **Avisos del arranque (CDS, dbind)** → informativos, se ignoran.
6. **Emulador** → no disponible (no KVM): prueba en dispositivo físico con ADB.
