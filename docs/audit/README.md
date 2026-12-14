# Auditoría M7 · Índice de entregables

**Producto:** XploitWorld (antes NULL_PROTOCOL).
**Versión auditada:** M6.6 · `ef7df9c0aa98f105bfec8e0ca786a5042e317cd4`.
**Fecha:** 15/12/2026.
**Rama:** `audit/m7` (diagnóstico; no modifica código del juego).

## Documentos

| # | Documento | Contenido |
| --- | --- | --- |
| 1 | [PRODUCT_VISION.md](PRODUCT_VISION.md) | Visión, pilares, jugadores, bucles, métricas y definición de M7 |
| 2 | [HISTORICAL_COMPARISON.md](HISTORICAL_COMPARISON.md) | Evolución M0 → M6.6, matriz de funcionalidades y contradicciones doc/código |
| 3 | [TECHNICAL_AUDIT.md](TECHNICAL_AUDIT.md) | 19 hallazgos técnicos con evidencia, reproducción, prioridad y aceptación |
| 4 | [GAME_DESIGN_AUDIT.md](GAME_DESIGN_AUDIT.md) | Bucles, claridad, progresión, rejugabilidad y 9 hallazgos de diseño |
| 5 | [LEARNING_GAP_ANALYSIS.md](LEARNING_GAP_ANALYSIS.md) | Mapa de competencias, calidad de la evaluación y 8 brechas de aprendizaje |
| 6 | [SIMULATION_COMPATIBILITY.md](SIMULATION_COMPATIBILITY.md) | Fidelidad de la terminal, desviaciones y seguridad del simulador |
| 7 | [E2E_TEST_REPORT.md](E2E_TEST_REPORT.md) | 155 pruebas automatizadas, 102 comprobaciones funcionales y recorrido de navegador |
| 8 | [ECONOMY_AND_BALANCE.md](ECONOMY_AND_BALANCE.md) | Fuentes, sumideros, precios, curva de ingreso y 8 hallazgos de balance |
| 9 | [PRIORITIZED_BACKLOG.md](PRIORITIZED_BACKLOG.md) | 34 ítems priorizados con esfuerzo, dependencias y criterios de salida |
| 10 | [IMPLEMENTATION_ROADMAP.md](IMPLEMENTATION_ROADMAP.md) | Fases M7.0–M7.6, dependencias, riesgos y definición de terminado |

## Cómo leer esta auditoría

1. Empezar por [PRODUCT_VISION.md](PRODUCT_VISION.md) para entender qué debería ser el producto.
2. Continuar por [HISTORICAL_COMPARISON.md](HISTORICAL_COMPARISON.md) para ver qué se construyó y qué se perdió.
3. Revisar [TECHNICAL_AUDIT.md](TECHNICAL_AUDIT.md) y [E2E_TEST_REPORT.md](E2E_TEST_REPORT.md) para ver qué funciona y qué no.
4. Usar [GAME_DESIGN_AUDIT.md](GAME_DESIGN_AUDIT.md), [LEARNING_GAP_ANALYSIS.md](LEARNING_GAP_ANALYSIS.md) y [ECONOMY_AND_BALANCE.md](ECONOMY_AND_BALANCE.md) para decidir qué cambiar.
5. Ejecutar [PRIORITIZED_BACKLOG.md](PRIORITIZED_BACKLOG.md) e [IMPLEMENTATION_ROADMAP.md](IMPLEMENTATION_ROADMAP.md).

## Clasificación de hallazgos

- **Confirmado:** observado en código, prueba o recorrido.
- **Probable:** inferido del código, sin ejecución directa.
- **Pendiente de ejecución:** requiere entorno o dato no disponible en la auditoría.
- **Descartado:** se investigó y no es un defecto.

## Limitaciones de la auditoría

- No se ejecutó Docker Compose (`pnpm jugar`) porque el entorno no tenía Docker; se usó PostgreSQL 16.2 embebido con las mismas migraciones y seed.
- No se ejecutó la migración desde una base M6.4 real.
- No se ejecutó el despliegue con HTTPS/Caddy.
- No se ejecutó una prueba de carga ni una prueba multiinstancia.
- No se reprodujo el audio de la cinemática.
- La entrada de texto en xterm se verificó con pulsaciones reales; no hay suite automatizada de navegador en el repositorio.
