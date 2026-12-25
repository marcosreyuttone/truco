# Posibles mejoras de la IA

Notas para más adelante. Nada de esto está implementado.

## 1. Usar el mismo ajuste por canto al querer y al subir

- **Dónde:** `decideTrucoResponse`, `rolloutEV` y `sampleOppHands` en `src/ai.js`.
- **Problema:** cuando el rival canta truco, el EV de querer pondera sus manos
  suponiendo que son más fuertes (`callerStrong`, `center`). El EV de subir sale
  de `rolloutEV`, que sortea las manos sin ese peso. Se comparan dos rivales
  distintos, y subir puede parecer mejor de lo que es.
- **Tamaño del ajuste** (400 repartos al azar, antes de jugar cartas): P(ganar)
  baja en promedio ~2 puntos con truco, ~7 con retruco y ~16 con vale cuatro.
  No se midió cuántas decisiones cambia.
- **Arreglo:** sortear las manos de la simulación con los pesos de
  `oppBeliefWeight`, y medir antes y después la frecuencia de retruco y vale cuatro.
- **Relacionado:** que el rival haya *querido* un truco tampoco se usa después
  como información sobre sus cartas.

## 2. Enumerar todas las manos en vez de sortear 300

- **Dónde:** `handWinProbability` y `winProbAfterPlaying` en `src/ai.js`.
- **Problema:** con 300 muestras, P(ganar) tiene un error típico de ~3 puntos.
- **Arreglo:** recorrer las 7.770 manos posibles. Medido con 7.770 muestras al
  inicio de la mano: ~45 ms contra ~2 ms (en Node, no en un celular). Mantener
  el sorteo dentro de los rollouts, donde enumerar sería demasiado lento.

## 3. Tener en cuenta el marcador

- **Dónde:** `rolloutEV` y las decisiones de `src/ai.js`.
- **Problema:** se maximizan los puntos de la mano, no la chance de ganar el
  partido. Salvo casos puntuales cerca del final, arriesga casi igual 28 a 15
  abajo que 0 a 0.
- **Arreglo:** estimar P(ganar el partido) para cada marcador y decidir con eso.

## 4. Curva de cantar: dejarla como está hasta probarla

- **Dónde:** `cantaProbFor` en `src/ai.js`.
- **Decisión:** por ahora no se cambia. Una curva suave hace que el rival saque
  menos información de las cartas de la máquina cuando canta o se calla.
- **Duda abierta:** puede estar pagando de más por esconderse. Con 0,5 puntos de
  EV en contra todavía canta ~22% de las veces, y cada una cuesta medio punto
  según su propia cuenta. Mezclar cuando las opciones están parejas es casi gratis.
- **Cómo probarlo:** comparar la curva actual con una más empinada contra un
  rival que se adapte a la frecuencia con que cantan. Enfrentarlas entre sí no
  alcanza, porque ninguna aprende de la otra.
