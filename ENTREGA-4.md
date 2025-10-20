El código implementa un juego tipo “esquiva obstáculos” en una pantalla OLED usando un ESP32. El jugador controla un sprite (calavera) que se mueve verticalmente con botones Up y Down, mientras evita obstáculos (fantasmas) que se desplazan de derecha a izquierda.

El juego cuenta con:

Tres modos de juego: Clásico, Contra-tiempo y Hardcore.

Escalado de dificultad: La velocidad del obstáculo aumenta progresivamente conforme se acumulan puntos.

Sistema de puntaje visible en pantalla (HUD).

Detección de colisiones: Si el jugador choca con el fantasma, el juego termina o penaliza según el modo.

Pausa y menú interactivo: Controlado con el botón StrPs.

Sonidos con buzzer para cada acción (movimiento, colisión, inicio y fin de partida).

Interrupciones y antirrebote: Para detectar los botones sin errores por pulsaciones rápidas.