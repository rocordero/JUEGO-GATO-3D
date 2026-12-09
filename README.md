# Gato Polinomial — Teoremas de Cordero

Juego de estrategia por turnos en cuadrícula de **3×3** hasta **6×6** con condición de victoria por **línea completa** (fila, columna o diagonal), impulsado por los **Teoremas Polinomiales de Cordero** (formas cuadráticas binarias $u^2 - uv + pv^2$ y $2u^2 + pv^2$).

## Características principales
- **Tamaños seleccionables:** Tableros de **3×3**, **4×4**, **5×5** y **6×6**, con meta de línea completa de $N$ casillas.
- **Modos de juego:** **1 Jugador (X) vs. CPU (O)** o **2 Jugadores (X vs. O)**.
- **Identidad visual por jugador:** **X** en **rojo** y **O** en **azul**.
- **Pase de acceso:** Acceso de **48 horas (2 días)** por **$4.00 USD** mediante PayPal.
- **Despliegue directo:** Diseñado como archivo único (`index.html`) responsivo para computadora y teléfono en **GitHub Pages**.

## Reglas del juego
1. Selecciona el tamaño del tablero (**3×3** a **6×6**) y el modo de juego.
2. En tu turno, ingresa un número entero $k$ y pulsa **Evaluar k** para calcular $F_1(k)$ y $F_2(k)$ con el motor polinomial activo.
3. **Al menos un primo:** Si $F_1(k)$ o $F_2(k)$ (o ambos) resultan primos, obtienes el derecho de hacer clic o tocar un cuadrito libre para colocar tu marca (**X** o **O**).
4. **Dos compuestos:** Si ambos valores son compuestos, no marcas casilla y pasa el turno.
5. **Victoria:** Gana quien complete primero una fila, columna o diagonal entera con su símbolo.

## Autor y marco teórico
Desarrollado por **Ronald Cordero Méndez** como parte de su serie de juegos matemáticos basados en los **Teoremas Polinomiales de Cordero**.
