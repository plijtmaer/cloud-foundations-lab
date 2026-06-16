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


### 006 - Instance profile en lugar de access keys en la instancia

Decision: usar instance profile con `app-role` en lugar de access keys hardcodeadas dentro de la instancia EC2.

Contexto: una instancia EC2 que necesita leer objetos de S3 puede hacerlo de dos formas principales: guardando access keys dentro de la VM, por ejemplo en `/home/ec2-user/.aws/credentials`, o usando un IAM Role asociado a la instancia mediante un instance profile. La primera opción deja credenciales de larga duración dentro del servidor. La segunda permite que la instancia obtenga credenciales temporales mediante IMDSv2.

Alternativas: access keys guardadas en disco, variables de entorno con credenciales, secret manager, o instance profile con IAM Role.

Tradeoff: usar access keys es más simple al principio, pero aumenta el riesgo si la instancia se compromete, si se genera una imagen con esas claves o si quedan expuestas en logs/configuración. Usar instance profile requiere configurar previamente un rol, una trust policy y el profile, pero reduce el riesgo porque las credenciales son temporales, rotan automáticamente y no quedan hardcodeadas.

Resultado: se creó `app-instance-profile`, se le adjuntó el rol `app-role` del lab 04 y se lanzó una instancia EC2 con `--iam-instance-profile Name=app-instance-profile`. La instancia quedó asociada a permisos de lectura sobre S3 sin necesidad de guardar access keys en disco.
