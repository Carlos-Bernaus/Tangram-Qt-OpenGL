# Tangram 2D - Interacción y Diseño de Interfaces

Juego interactivo de **Tangram 2D** implementado en C++ utilizando la biblioteca **Qt** y **OpenGL** para la renderización de gráficos en tiempo real. Este proyecto forma parte de los trabajos prácticos evaluados en la asignatura de *Interacción y Diseño de Interfaces* (IDI).

## 🚀 Características del Proyecto
- **Renderizado Gráfico con OpenGL**: Dibujo dinámico de un tablero de juego y las 7 piezas geométricas clásicas del Tangram (triángulos de varios tamaños, cuadrado y romboide).
- **Interacción en Tiempo Real**: Selección y manipulación interactiva de las piezas geométricas individuales.
- **Transformaciones Geométricas**:
  - **Traslación**: Movimiento de las piezas a lo largo del plano bidimensional.
  - **Rotación**: Giro de las piezas sobre su propio centro geométrico para permitir su orientación correcta.
- **Lógica Integrada**: Detección de selección, cálculo automático del centro de gravedad de cada pieza para rotaciones precisas y reinicio del estado del juego.

## 🎮 Controles de la Aplicación
El juego se controla completamente mediante el teclado:
- **Selección de Piezas**: Pulsa los números del **`1` al `7`** para seleccionar la pieza activa que deseas manipular.
- **Movimiento (Traslación)**: Utiliza las **flechas de dirección (`↑`, `↓`, `←`, `→`)** para desplazar la pieza seleccionada por el tablero (en pasos de ±0.1 unidades).
- **Rotación**: 
  - Tecla **`A`**: Rota la pieza seleccionada 45° en sentido antihorario.
  - Tecla **`D`**: Rota la pieza seleccionada 45° en sentido horario.
- **Funciones de Utilidad**:
  - Tecla **`R`**: Reinicia la posición y orientación de todas las piezas a su estado inicial para comenzar de nuevo.
  - Tecla **`H`**: Activa/Desactiva una ayuda visual en pantalla.

## 📂 Estructura del Repositorio
- `Exercici-1-2526Q2.pdf`: Enunciado oficial de la práctica con la especificación de diseño y requerimientos técnicos.
- `escenaInicial.png`: Captura de pantalla que muestra la disposición inicial de las piezas en el tablero.
- `escenaFinal1.png` y `escenaFinal2.png`: Capturas de pantalla que ilustran soluciones y configuraciones logradas con el Tangram.
- `Exercici-1/`: Carpeta con el código fuente C++ (`.cpp`, `.h`, `.ui`) y el archivo de proyecto de Qt (`Exercici-1.pro`).

## 🛠️ Compilación y Ejecución
Este proyecto requiere tener instalado **Qt SDK** (compatible con Qt 5 o Qt 6) junto con las bibliotecas de **OpenGL**.

### Desde Qt Creator:
1. Abre Qt Creator y selecciona **Abrir Proyecto**.
2. Elige el archivo `Exercici-1/Exercici-1.pro`.
3. Configura el Kit de compilación adecuado para tu sistema.
4. Compila y ejecuta el proyecto pulsando `Ctrl+R`.

### Desde Terminal (Linux/macOS):
```bash
cd Exercici-1
qmake Exercici-1.pro
make
./Exercici-1
```
