# Plan de pruebas – Práctica 2 (n8n)

| Nº | Caso | Cómo se prueba | Resultado esperado | Resultado real / Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| T1 | Monitor, ciclo completo | Ejecutar 01 manualmente | 6 filas en checks: 2 OK, 1 DEGRADADO, 3 CAÍDO | ![tests](evidencias/T1-1.png) ![tests](evidencias/T1-2.png) |
| T2 | Reintentos | Revisar Executions de dominio-roto | 3 intentos; el 503 no se reintenta | ![tests](evidencias/T2-1.png) ![tests](evidencias/T2-2.png) |
| T3 | Anti-spam | Activar 01 y esperar 3 ciclos | 4 avisos en el primero, 0 en el segundo y el tercero | ![tests](evidencias/T3-1.png) ![tests](evidencias/T3-2.png) ![tests](evidencias/T3-3.png)|
| T4 | Recuperación | Cambiar la URL de api-503 por una válida | 1 aviso [RECUPERADO] | ![tests](evidencias/T4-1.png) ![tests](evidencias/T4-2.png) |
| T5 | API sin clave | curl sin cabecera X-API-Key | 403 | ![tests](evidencias/T5-1.png)  |
| T6 | API con datos inválidos | Enviar severidad: "urgente" y descripcion: "corta" | 400 con 2 errores en la lista | ![tests](evidencias/T6-1.png) ![tests](evidencias/T6-2.png)|
| T7 | API con usuario inexistente | Enviar reportado_por: 99 | 422 | ![tests](evidencias/T7-1.png) ![tests](evidencias/T7-2.png)  |
| T8 | API válida, severidad media | Petición correcta | 201, vence a 24 h, fila nueva en incidencias, sin correo | ![tests](evidencias/T8-1.png) ![tests](evidencias/T8-2.png) |
| T9 | API válida, severidad crítica | Petición correcta | 201, vence a 4 h, fila nueva y correo de incidencia | ![tests](evidencias/T9-1.png) ![tests](evidencias/T9-2.png) ![tests](evidencias/T9-3.png) ![tests](evidencias/T9-4.png) |
| T10 | Informe con datos | Ejecutar 04 tras varios ciclos | Correo con 6 filas y CSV adjunto con el mismo contenido | ![tests](evidencias/T10-1.png) |
| T11 | Informe sin datos | Ejecutar 04 con hojas vacías | Correo con «Sin datos» y ejecución sin error | ![tests](evidencias/T11-1.png) ![tests](evidencias/T11-2.png) |
| T12 | Error global | Nodo Code con throw new Error | Correo [ERROR n8n] con workflow y nodo | ![tests](evidencias/T12-1.png) ![tests](evidencias/T12-2.png) |
