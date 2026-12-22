# Dijkstra Visualizer — Camino más corto paso a paso

Aplicación de escritorio en **Java (Swing)** que muestra, con una animación, cómo el algoritmo de
**Dijkstra** encuentra el camino más corto entre dos puntos de una grilla. Tú dibujas los muros; el
programa pinta cada celda que revisa y, al terminar, marca la ruta encontrada.

| Búsqueda en curso | Camino encontrado |
|---|---|
| ![Celdas revisadas durante la búsqueda](docs/capturas/busqueda.png) | ![Camino más corto marcado en amarillo](docs/capturas/camino-encontrado.png) |

## Funcionalidades

- **Grilla de 10 × 10** con un inicio **A** y un destino **B** fijos.
- **Dibujo de muros** con clic o arrastrando el mouse; un segundo clic los quita.
- **Animación en tiempo real** de las celdas revisadas, en el orden en que el algoritmo las visita.
- **Camino más corto** resaltado al terminar, con el resumen en el encabezado: celdas revisadas y pasos del
  camino, o un aviso si B no es alcanzable.
- **Interacción bloqueada durante la animación**, para que la grilla no cambie a mitad de la búsqueda.
- **Tema oscuro** con encabezado, botones y leyenda de colores.

## Tecnologías y versiones

| Pieza | Versión | Propósito |
|---|---|---|
| Java (JDK) | 22 o superior | Lenguaje del proyecto (usa variables sin nombre `_` en las lambdas). |
| Swing / AWT | incluido en el JDK | Ventana, grilla de botones, eventos del mouse y `javax.swing.Timer` para la animación. |
| IntelliJ IDEA | opcional | Configuración del proyecto incluida en `.idea/`. |

## Requisitos previos

- **JDK 22 o superior** (`java -version`).
- **Git** (opcional, para clonar).

## Instalación y ejecución

```bash
git clone https://github.com/SantiagoSierraA/Dijkstra-visualizer.git
cd Dijkstra-visualizer
javac -d out src/*.java
java -cp out Main
```

También se puede abrir la carpeta en IntelliJ IDEA y ejecutar `Main`.

## Uso

1. Haz clic en una celda para poner un muro, o arrastra para dibujar varios. Haz clic otra vez para quitarlo.
2. Presiona **Run Dijkstra** para iniciar la búsqueda.
3. Presiona **Clear all** para limpiar la grilla.

<p align="center"><img src="docs/capturas/grilla-muros.png" alt="Grilla con muros dibujados antes de la búsqueda" width="420"></p>

| Color | Significado |
|---|---|
| 🟩 Verde | Inicio (A) |
| 🟥 Rojo | Destino (B) |
| ⬜ Gris claro | Muro |
| 🟪 Morado | Celda revisada |
| 🟨 Amarillo | Camino más corto |

## Estructura del proyecto

```text
Dijkstra-visualizer/
├── src/
│   ├── Main.java                 # Punto de entrada
│   └── DijkstraVisualizer.java   # Ventana, grilla, algoritmo y animación
├── docs/capturas/                # Capturas de este README
└── .idea/                        # Configuración de IntelliJ IDEA
```

## Cómo funciona el algoritmo

Cada celda está conectada con sus cuatro vecinas (arriba, abajo, izquierda y derecha) y moverse a una de
ellas cuesta 1 paso.

1. A tiene distancia 0 y todas las demás celdas empiezan con distancia infinita.
2. Se toma la celda no revisada con la menor distancia y se marca como revisada.
3. Si llegar a una vecina por esta celda es más corto que lo conocido, se actualiza su distancia y se
   recuerda de dónde vino.
4. Se repite hasta revisar todo lo alcanzable. Luego, desde B se sigue hacia atrás el rastro de "de dónde
   vino" hasta A: ese es el camino más corto.

## Decisiones técnicas

- **Cálculo y animación separados:** primero se ejecuta el algoritmo completo y se guarda el orden de visita;
  después un `javax.swing.Timer` (40 ms por celda) reproduce ese orden en el hilo de eventos de Swing, sin
  congelar la ventana.
- **Estado de la grilla en los colores de las celdas:** los muros se detectan por el color del botón, lo que
  mantiene el modelo simple para una grilla pequeña.
- **Estado visible del sistema:** el encabezado muestra "Searching…" durante la animación y el resultado al
  terminar.

## Resolución de problemas frecuentes

| Problema | Solución |
|---|---|
| Error de compilación con `_` en las lambdas | Usa un JDK 22 o superior. |
| `Could not find or load main class Main` | Compila con `-d out` y ejecuta con `-cp out`, desde la raíz del proyecto. |
| "No path found" | Los muros encierran a A o a B: quita alguno o usa **Clear all**. |
