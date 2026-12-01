# Páramo: El Guardián del Frailejón

Proyecto de **Técnicas de Programación** de la Universidad Autónoma de Manizales. Es un videojuego de escritorio desarrollado en Java con Swing. Controlas un oso de anteojos que recorre el páramo, esquiva obstáculos y recoge gotas de agua para descontaminar zonas.

## Cómo ejecutar el juego

1. Abre la carpeta raíz del repositorio en IntelliJ IDEA.
2. En **File → Project Structure → Project**, selecciona **JDK 26** como SDK del proyecto.
3. Abre [Main.java](src/Vistas/Main.java) y ejecuta `Vistas.Main` con el botón verde junto al método `main`.
4. En la bienvenida, pulsa **Iniciar** para jugar, **Instrucciones** para consultar los controles o **Zonas contaminadas** para usar las gotas acumuladas.

El proyecto usa bibliotecas estándar de Java y los recursos incluidos en el repositorio.

## Controles

| Tecla | Acción |
| --- | --- |
| `W`, `↑` o `Espacio` | Saltar. Pulsa de nuevo en el aire para hacer un doble salto. En modo cóndor, sirve para subir. |
| `S` o `↓` | Agacharse. En modo cóndor, sirve para bajar. |
| `M` | Activar o desactivar la música. |

## Cómo se juega

- Empiezas con **tres vidas**. Esquiva bolsas, trampas y nubes de humo. Las bolsas reducen temporalmente la velocidad.
- Recoge gotas para sumar puntos y acumular saldo. La distancia recorrida también aporta al puntaje.
- El frailejón recupera una vida, la pluma transforma temporalmente al oso en cóndor y el escudo de niebla protege de trampas y nubes de humo.
- Al perder todas las vidas, ingresa tu nombre para guardar el resultado. En la pantalla final puedes consultar el **Top 3** e iniciar otra partida.
- Usa las gotas acumuladas en **Zonas contaminadas** para descontaminar lugares del páramo.

## Técnicas aplicadas

| Técnica | Aplicación en el juego |
| --- | --- |
| Recursividad | `GestorZonas` recorre las zonas y cuenta las descontaminadas mediante `contarZonasLimpias()`. El resultado aparece en la pantalla de zonas. |
| Ordenamiento | `Historial` usa `Stream.sorted()` para ordenar los resultados de mayor a menor puntaje y mostrar los tres mejores. |
| Hilos | `GestorAudio` ejecuta tareas de música y efectos sonoros en hilos de Java. |
| Temporización | Un `Timer` de Swing actualiza el estado y las animaciones de la partida. |
| Persistencia | El historial se guarda localmente en `puntajes.txt` y el progreso de descontaminación en `zonas.txt`. |

## Estructura del proyecto

| Ruta | Contenido |
| --- | --- |
| [`src/Modelo`](src/Modelo) | Jugadores, sprites, obstáculos, objetos recolectables y zonas contaminadas. |
| [`src/Vistas`](src/Vistas) | Ventana principal, paneles, controles y animaciones del protagonista. |
| [`src/Controlador`](src/Controlador) | Audio, historial de puntajes y gestión de las zonas. |
| [`src/resources`](src/resources) | Imágenes, fuentes y archivos de sonido. |

El [diagrama UML de clases](UML-TECNICAS.drawio) se puede abrir y editar en draw.io. El código incluye comentarios Javadoc en las clases principales.

## Integrantes

- Michel Dahiana Rivera Cardona
- Diego Alejandro Quiceno Hernandez
