# Arcana Forge 1.20.1: base 0.1.0 (SIN COMPILAR NI PROBAR)

## Compilar
1. Instala JDK 17.
2. Descarga el MDK de Forge 1.20.1 (47.4.x) desde files.minecraftforge.net.
3. Copia del MDK a esta carpeta: gradlew, gradlew.bat y la carpeta gradle/.
4. Ejecuta `gradlew build` (Windows) o `./gradlew build`. El JAR sale en build/libs/.
5. Para probar: `gradlew runClient`.

## Servidor dedicado
Pon el JAR en mods/. Arranca una vez, detén, escribe tu UUID en
world/serverconfig/arcana-server.toml (ownerUuid) y vuelve a arrancar.

## Pruebas
- [ ] Compila
- [ ] El creador recibe el Grimorio del Demonio al entrar, una sola vez
- [ ] Otro jugador obtiene uno aleatorio con /arcana ceremonia
- [ ] Clic derecho muestra nivel y XP; otro jugador no puede usarlo
- [ ] Matar hostiles sube XP
- [ ] Al morir se conserva el inventario
- [ ] El progreso sigue tras reiniciar

## Pendiente
Menú gráfico, hechizos, maná, cambio de grimorio, transformaciones, Espada de
Antimagia y todo el mundo, órdenes, criaturas, jefes y torres. Textura provisional.
