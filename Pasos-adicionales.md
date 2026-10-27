# Por si no utilizaste el script automatizado
## Cambiar el jbr por el JDK del guest
Android Studio trae un JBR propio para x86_64 que no funcionará: hay que reemplazarlo por el JDK del guest Debian (el 25 ya viene instalado).

Borra la carpeta interna (o el enlace anterior):

```bash
rm -rf ~/android-studio/jbr
```

Instala un JDK compatible (si no lo tienes):

```bash
apt update && apt install openjdk-25-jdk
```

Crea el enlace simbólico:

```bash
JDK_ARM64=$(ls -d /usr/lib/jvm/java-2*-openjdk-arm64 | sort -V | tail -n1)
ln -s "$JDK_ARM64" ~/android-studio/jbr
```

> [!NOTE]
> La guía antigua indicaba `openjdk-21` porque Termux no ofrecía otro: con el JDK 25 del guest funciona (verificado).

## 🚀 Ejecución
1. Abre la pestaña X11 de la app y pulsa *Iniciar el servidor X* (el display `DISPLAY=:0` ya viene exportado en la sesión Debian).
2. En la sesión Debian:

```bash
cd ~/android-studio/bin
./studio.sh
```

La primera ejecución muestra el asistente de configuración y tarda varios minutos — es lo normal en un móvil.
