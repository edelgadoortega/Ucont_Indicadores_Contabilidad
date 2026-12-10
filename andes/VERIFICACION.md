# Verificación de la entrega

## Pruebas automáticas ejecutadas

Comando: `node --test tests/engine.test.mjs`.

16 pruebas aprobadas, 0 fallidas. Se comprobaron:

- Porcentajes de ambos años, ventas +20 %, utilidad −20 %, formato decimal y 34 clientes de la cohorte de 40 para 85 %.
- Saldos A/B; exceso de A+B; C acotada, igualdad al límite, exceso solo de soles o solo de horas, negativos, cero y revisión técnica registrada.
- Contabilidad única y rechazo de IDs de asignación duplicados.
- Recorridos de las seis fases en el motor para A, B y C: mismo máximo de 100 puntos y nota 20.
- Crédito parcial en cada fase; ningún crédito cualitativo automático por texto largo.
- Reconfirmar e importar sin multiplicar puntos; cambiar ruta invalida dependencias y retira el incidente activo anterior.
- Dos alias con respuestas individuales distintas y notas distintas.
- Indicador propio: transferencia de puntos a revisión humana sin reducir el máximo.
- Validación de evaluaciones por partida, versión, alias y máximos; rechazo de entradas inválidas.
- Escape de HTML introducido por participantes en informes.
- Presencia del cuaderno, E1–E8, notas y las cuatro hojas, sin incidentes dentro del expediente.

## Límites de verificación

La construcción del HTML autónomo se ejecutó correctamente. Se comprobó su sintaxis JavaScript, la integración del cuaderno y la ausencia de importaciones o carga de red obligatoria. El paquete de publicación excluye la utilidad docente.

La herramienta de navegador falló al iniciar la vista previa con `unknown or expired node_repl continuation`. No se verificaron visualmente los recorridos completos en escritorio y móvil, el retorno del foco, las descargas ni la interacción con la utilidad docente. Las pruebas de recorridos son del motor, no pruebas de navegador. El CSS y los controles incluyen adaptación móvil, foco visible, etiquetas y retorno de foco, pero queda pendiente la comprobación interactiva.

No se publicó en GitHub ni se ejecutó el flujo remoto de Actions. El proyecto incluye la configuración de despliegue. El entorno dispone de Node, pero no de npm en PATH; se usaron los comandos directos de Node.
