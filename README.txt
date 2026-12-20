=== ALASTOR RADIAL POWERS (PROYECTO FABRIC) ===

Este archivo .zip contiene el codigo fuente de un mod de Fabric que añade
una rueda circular de poderes en el centro de la pantalla al pulsar la tecla R.

IMPORTANTE:
- Este mod ejecuta las funciones del datapack "Alastor_Powers_Datapack.zip"
  que ya tienes (para que no tengas que duplicar logica de particulas y sonidos).
- Si lo prefieres en otra version de Minecraft (ej. 1.21.1), solo cambia
  "minecraft_version" y "fabric_version" en gradle.properties.

COMO COMPILARLO A .JAR:
1. Descomprime este .zip en una carpeta de tu PC.
2. Abre la carpeta con IntelliJ IDEA (o usa Gradle desde la terminal).
3. Ejecuta el comando:
     ./gradlew build   (en Mac/Linux)
     gradlew.bat build (en Windows)
4. Cuando termine, el archivo .jar listo para meter en CurseForge estara en:
     build/libs/alastor-radial-1.0.0.jar
