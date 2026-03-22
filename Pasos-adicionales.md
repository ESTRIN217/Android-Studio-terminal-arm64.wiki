# Por si no utilizaste el script automatizado
## Cambiar el jbr por jdk
Android Studio viene con una versión de Java para x86_64 que no funcionará. Debemos vincular el JDK de tu sistema Linux en Termux.

Borra la carpeta interna:

```bash
rm -rf ~/android-studio/jbr
```
Instala un JDK compatible (si no lo tienes):

```bash
sudo apt update && sudo apt install openjdk-21-jdk
```
Crea el enlace simbólico:
Identifica la ruta de tu JDK (comúnmente en /usr/lib/jvm/) y ejecuta:

```bash
ln -s /usr/lib/jvm/java-21-openjdk-arm64 ~/android-studio/jbr
```
## 🚀 Ejecución
Para iniciar el entorno, entra a la carpeta bin de Android Studio y ejecuta el script de inicio:

```bash
cd ~/android-studio/bin
./studio.sh
```