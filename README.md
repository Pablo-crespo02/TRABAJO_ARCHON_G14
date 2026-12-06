# ARCHON: Warhammer 40K

Videojuego de estrategia para dos jugadores en C++ y SFML, inspirado en el clásico *Archon* (1983) y ambientado en el universo de Warhammer 40K. Cada partida combina dos fases: un **tablero táctico por turnos** y una **arena de combate en tiempo real** que se abre cada vez que dos piezas se disputan una casilla.

Proyecto académico desarrollado en la Universidad Politécnica de Madrid para la asignatura de Infromática Industrial y de Comunicaciones (ETSIDI).

<img width="1920" height="1080" alt="Captura de pantalla (3)" src="https://github.com/user-attachments/assets/c623390c-b4d2-4dd4-8915-9223d82d07dc" />

## Características

- **Tablero de 9×9** con dos bandos (Ultramarines contra Tiránidos) y casillas especiales (*power points*).
- **Combate en arena en tiempo real**: movimiento, disparo de proyectiles con *hitboxes*, hechizos con tiempo de recarga, barras de vida y *minions* controlados por IA.
- **10 tipos de unidad**, cada una con sus estadísticas y su patrón de movimiento (ortogonal, diagonal o ambos).
- **Guardado y carga de partidas** en 3 ranuras y **ranking de jugadores** persistente en fichero.
- Menús de inicio, pausa, instrucciones, créditos y victoria, con animaciones por sprites, música y efectos de sonido.

## Arquitectura

El diseño es orientado a objetos y separa responsabilidades:

| Componente | Responsabilidad |
|---|---|
| `Coordinador` | Bucle principal y máquina de estados del juego (`Estado`: menú, tablero, arena, pausa…) |
| `Motor` | Lógica de partida: turnos, movimientos e input de la arena |
| `Tablero` / `Casilla` | Representación y dibujado del tablero 9×9 |
| `Arena` / `GeneradorArena` | Escenario de combate y generación de obstáculos |
| `Pieza` | Clase base abstracta de todas las unidades |
| `GestorSonido`, `AnimadorSprites`, `InterfazHUD` | Audio, animación e interfaz |

**Jerarquía de piezas:** herencia en tres niveles con polimorfismo dinámico.

```
Pieza  (abstracta: poderMover, procesarMovimientoArena, dibujar, clonar)
├── PiezaTerrestre      → Knight, Archer, Golem, Unicornio
├── PiezaVoladora       → Fénix, Valkyria, Helicóptero
└── PiezaTeletransporte → Líder, Djinn
```

El método virtual `clonar()` aplica el patrón **Prototype** para copiar el estado completo de las piezas al guardar una partida.

## Controles (arena)

| Acción | Jugador Luz | Jugador Oscuridad |
|---|---|---|
| Moverse | `W` `A` `S` `D` | Flechas |
| Disparar | `Espacio` | `Enter` |
| Hechizo | `Q` | `M` |

En los menús: flechas para navegar, `Enter` para seleccionar y `Esc` para pausa o volver.

<img width="1920" height="1080" alt="Captura de pantalla (4)" src="https://github.com/user-attachments/assets/a07f396a-5056-4057-af8f-ca3c85d76a47" />


## Compilación

**Requisitos:** Windows, Visual Studio 2022 o posterior (C++20) y [SFML 2.6.1](https://www.sfml-dev.org/download/sfml/2.6.1/).

1. Descarga SFML 2.6.1 para Visual C++ y descomprímelo en `C:\SFML-2.6.1`.
2. Abre `ARCHON_WARHAMMER 40K/ARCHON_WARHAMMER 40K.slnx`.
3. Compila y ejecuta en configuración **Debug x64**. Las DLL de SFML y las carpetas `imagenes/`, `sonidos/` y `fuentes/` ya están junto al proyecto.

## Equipo

| Integrante | GitHub |
|---|---|
| Javier Monrió | [@javiermonrio](https://github.com/javiermonrio) |
| Pablo Crespo | [@Pablo-crespo02](https://github.com/Pablo-crespo02) |
| Gonzalo Castro | — |
| Javier Lerín Alonso | [@JavierLerinAlonso](https://github.com/https://github.com/JavierLerinAlonso)  |
| Cecilia Barrio | — |

## Aviso

Proyecto académico sin ánimo de lucro. Warhammer 40,000 y sus elementos asociados son marcas de Games Workshop Ltd. *Archon* es una obra original de Free Fall Associates (1983).
