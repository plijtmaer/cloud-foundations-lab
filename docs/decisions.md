# Decision log

## Formato

```text
Decision:
Contexto:
Alternativas:
Tradeoff:
Resultado:
```

## Decisiones

### 001 - Laboratorios locales

Decision: usar Docker Compose, MinIO y LocalStack en lugar de cuentas AWS personales.

Contexto: evitar costos accidentales y reducir friccion de setup.

Tradeoff: no se practica consola AWS real en profundidad.

Resultado: los labs son reproducibles y reutilizables.

### 003 - Formato de eventos crudos

Decision: JSONL (JSON Lines) para data/raw/events.jsonl.

Contexto: los eventos se generan uno por vez. JSONL permite procesar con streaming
sin cargar todo el archivo en memoria, y es fácil de appender.

Alternativas: JSON array, CSV, Parquet.

Tradeoff: JSONL no es legible de un vistazo como un JSON array formateado.
Parquet sería más eficiente a escala, pero requiere dependencias externas.

Resultado: JSONL para raw. CSV para processed (compatibilidad analítica máxima).

### 004 - Pipeline de procesamiento

Decision: script Python (process_events.py) lee JSONL y escribe JSON filtrado.

Contexto: necesitamos filtrar un subconjunto de eventos GitHub Archive para análisis.
El script es reproducible: misma entrada, misma salida, sin efectos secundarios.

Tradeoff: un script por transformación vs una sola función general.
Elegimos un script por transformación: más legible, más fácil de testear.

Resultado: process_events.py → data/processed/push_events.json (filtra PushEvent)

### 002 - Entorno de desarrollo

Decision: GitHub Codespaces.

Contexto: el grupo no tiene instalaciones homogéneas (mix de macOS, Windows y Linux).
Codespaces ofrece el mismo entorno para todos sin configuración local.

Alternativas: Docker Desktop local, WSL2, máquina virtual.

Tradeoff: depende de conectividad y de los free-tier hours disponibles (60 hs/mes por cuenta).
Con Docker local se trabaja offline y sin límite de tiempo.

Resultado: Codespaces para las clases, Docker local como fallback documentado en el README.



### 005 - Identidad y credenciales en el lab

Decision: usar roles con STS en lugar de access keys de larga duración para acceso entre servicios.

Contexto: las access keys no expiran y si se filtran en un repo, logs o variables de entorno mal protegidas pueden dar acceso indefinido. En cambio, STS permite asumir un rol y generar credenciales temporales con vencimiento explícito.

Alternativas: access keys de larga duración rotadas manualmente, credenciales compartidas en variables de entorno, vault o secret manager.

Tradeoff: usar roles con STS requiere más configuración inicial: definir una trust policy, adjuntar policies de privilegio mínimo y ejecutar `sts:AssumeRole`. A cambio, se reduce el riesgo operativo porque las credenciales expiran y el acceso queda asociado a un rol/sesión.

Resultado: se creó `app-role` con una inline policy de lectura mínima sobre `course-data-raw`, y se validó el uso de credenciales temporales mediante `sts assume-role` con `Expiration` visible.
