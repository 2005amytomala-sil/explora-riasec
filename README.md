# Explora RIASEC: prototipo de plataforma de exploración vocacional

Prototipo navegable del trabajo de integración curricular **«Plataforma web de exploración vocacional con perfiles progresivos y recomendación de experiencias basadas en RIASEC»** (Carrera de Software, UPSE).

Autora: Amy Damaris Tomalá Silvestre

## Qué hace

- Ingreso solo con alias, sin datos personales.
- Seis experiencias de unos 5 minutos, una por tipología RIASEC. En cada una, el estudiante asume un rol profesional relacionado con varias carreras.
- Registro de eventos de interacción: inicio, clic, decisión, finalización y salida.
- Perfil progresivo mostrado en un hexágono R-I-A-S-E-C.
- Hasta dos recomendaciones por cercanía en el hexágono, cada una con su explicación.
- Modo revisión con:
  - los 7 casos de prueba de la Tabla 3 del anteproyecto,
  - 4 casos complementarios,
  - un simulador para armar casos propios.

## Reglas implementadas

| Regla | Valor |
|---|---|
| Experiencia completada | 3 puntos |
| Permanencia ≥ 60 % de la duración planificada | +1 punto |
| Visita menor a 5 s | Se descarta; la experiencia sigue pendiente |
| Experiencia abandonada | 0 puntos; no se recomienda |
| Recomendación | Máximo 2 pendientes, por cercanía a la(s) predominante(s) |
| Desempate | Orden base R-I-A-S-E-C |

> En el modo demostración, la duración planificada se reduce a 30 s para poder probar la regla del 60 %. Los casos de prueba usan la duración real de 300 s.

## Cómo abrirlo

- En línea: ver el enlace de GitHub Pages en la descripción del repositorio.
- En local: descargar `index.html` y abrirlo en Chrome o Firefox. No necesita instalación.

## Alcance

Prototipo académico con datos ficticios. Es un recurso complementario: no realiza diagnósticos, no evalúa aptitudes y no decide la carrera del estudiante.
