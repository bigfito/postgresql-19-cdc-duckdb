# 📚 Decisiones y validaciones del laboratorio ElastiFlix

Este documento acompaña a [LAB-DESIGN.md](LAB-DESIGN.md). Aquel describe el diseño vigente; este explica por qué es así, qué quedó descartado, qué sigue abierto y qué se probó para sostenerlo.

Las secciones que se citan por número pertenecen a `LAB-DESIGN.md`.

Este documento registra qué se decidió y qué se probó. Las decisiones abiertas y las validaciones pendientes, cuando las hay, se planifican en el [plan de trabajo](../planning/PLAN.md). Hoy no queda ninguna de las dos.

| Parte | Contenido |
|---|---|
| [1. Decisiones](#1-decisiones) | Vigentes, de versiones, abiertas y descartadas |
| [2. Validaciones](#2-validaciones) | Qué se probó, con qué resultado y qué quedó sin cubrir |
| [3. Registro de cambios](#3-registro-de-cambios) | Qué cambió en cada revisión del diseño |

## 1. Decisiones

### 1.1 Decisiones vigentes

Cada fila es una decisión que el diseño ya refleja. «Origen» indica la revisión o la validación que la produjo.

| # | Decisión | Motivo | Sección del diseño | Origen |
|---:|---|---|---|---|
| 1 | Cada componente usa la versión estable más reciente que el resto admite | Las versiones más nuevas de Flink, Spark y DuckDB no son compatibles entre sí todavía | 3 | Revisión 3 |
| 2 | Toda imagen base existe en Docker Hub, con etiqueta exacta y para `amd64` y `arm64` | Reproducibilidad y un único registro | 3.1, 3.2 | Revisión 3 |
| 3 | Iceberg 1.10.2 en Flink, 1.12.0 en Spark | Último parche de la línea contra la que compila Flink CDC; la convivencia se probó | 3 | Validaciones 2 y 5 |
| 4 | Python 3.12 en Airflow, Spark y Superset; en Spark se instala con `uv` | PySpark exige la misma versión menor en driver y ejecutores | 3, 18 | Validación 8 |
| 5 | PostgreSQL 19.0, sin respaldo a la 18 | Flink CDC 3.7.0 lee su WAL; Airflow y Superset operan sobre ella | 10 | Validaciones 1 y 9 |
| 6 | El dataset son 20 CSV, uno por tabla, con datos sintéticos | El simulador deja de normalizar y de arbitrar datos sucios | 8 | Revisión 4 |
| 7 | Las claves de `genre`, `person`, `production_company`, `production_country` y `spoken_language` las asigna el dataset | Un identificador significa lo mismo en el CSV, en PostgreSQL y en Bronze | 8.4, 12 | Revisión 4 |
| 8 | Finales de línea LF forzados por `.gitattributes` | Los scripts se ejecutan en contenedores Linux | 7 | Revisión 3 |
| 9 | Compose con nombre de proyecto explícito, sin `container_name` y con puertos configurables | Convivir con otros proyectos Docker de la misma máquina | 39 | Revisión 3 |
| 10 | Las credenciales S3 llegan por las variables `AWS_*` | No hay claves en el YAML del pipeline ni en el SQL | 14, 34 | Validación 2 |
| 11 | El catálogo guarda su SQLite en `iceberg/data/` mediante `CATALOG_URI` | El valor por defecto se pierde al recrear el contenedor | 16 | Validación 4 |
| 12 | `rustfs-init` usa la imagen de RustFS con `curl --aws-sigv4` | No hace falta una imagen de cliente S3 | 15 | Validación 2 |
| 13 | DuckDB instala `httpfs`, `iceberg` y `avro` en el build, en un directorio propio | Sin `avro`, `iceberg` falla cuando no hay Internet | 34 | Validación 7 |
| 14 | Los datasets de Superset van sobre vistas de la base en memoria | En la validación 7, Superset no leía las columnas de una tabla Iceberg adjunta. Ese motivo quedó superado en la fase F10, donde sí las leyó; las vistas se mantienen por la decisión 68 | 34, 35 | Validación 7 |
| 15 | Superset conserva el `NullPool`; no hace falta un archivo DuckDB de solo lectura | Inicializar DuckDB en cada consulta cuesta decenas de milisegundos | 35 | Validación 7 |
| 16 | La imagen de Superset incluye `psycopg2-binary` | La imagen base de la serie 6.1 no trae ningún driver | 35 | Validación 7 |
| 17 | La imagen de Airflow lleva Java 21, PySpark y los JAR de Iceberg; los jobs se montan también en Airflow | En modo cliente el driver corre en Airflow | 18 | Validación 8 |
| 18 | `iceberg_maintenance` corre en cada ejecución del DAG, siempre al final y aunque falle una validación (decisión 52), y Gold también expira snapshots | Bronze acumula deletes desde el primer cambio; leerlo sin compactar pasó de 1.4 s a más de 180 s | 18, 38 | Validaciones 5 y de volumen |
| 19 | Los checkpoints de Flink se retienen en un directorio compartido por JobManager y TaskManager | El job no sobrevive a un reinicio del JobManager | 14 | Validación de volumen |
| 20 | `flink-cdc-submit` detecta un job en ejecución y reanuda desde el checkpoint retenido | Un segundo envío repite el snapshot completo | 14 | Validación de volumen |
| 21 | El origen de un `MERGE INTO` es una vista temporal o una tabla de trabajo, nunca un DataFrame en caché | Con caché, Spark 4.1.4 falla al planificar | 19 | Validación de Silver |
| 22 | El simulador tiene una interfaz de consola enriquecida | Elegida frente a una interfaz web y a una de escritorio | 9 | Revisión 5 |
| 23 | Desde la interfaz se observa, se controla, se lanzan operaciones a mano y se sigue el cambio hasta Bronze | Permite demostrar un cambio concreto de extremo a extremo | 9.1, 9.3 | Revisión 5 |
| 24 | Una cuenta administradora por herramienta; cuentas técnicas con el mínimo privilegio | Suficiente para un laboratorio local, sin renunciar a un despliegue realista | 45 | Revisión 5 |
| 25 | El job `volumes-init` ajusta la propiedad de los directorios de datos | Casi todos los servicios corren con un usuario que no puede hacerlo por sí mismo | 39, 45.2 | Revisión 5 |
| 26 | `effective_from` sale de `updated_at` en las filas vivas; `cdc_op_ts` queda para los DELETE y para las tablas sin `updated_at` | `cdc_op_ts` no vale `0` en el snapshot inicial: daría la hora en que Flink leyó la fila, no la del cambio | 21 | Validaciones 1 y de Silver; Revisión 6 |
| 27 | Si se pierden los checkpoints, Bronze se reconstruye desde cero y Silver trata como borrada toda clave vigente que ya no aparece en Bronze | Repetir el snapshot sobre Bronze deja vivas las filas borradas durante la parada. Reconstruir es más simple que reconciliar por fecha, a cambio de perder los tombstones acumulados | 14, 19, 38 | Validaciones de pérdida de checkpoints y de reconstrucción de Bronze; Revisión 6 |
| 28 | Una sola clave de RustFS para todos los clientes | Una segunda clave de solo lectura para DuckDB añade piezas sin reducir un riesgo real en un laboratorio local | 45.3 | Revisión 6 |
| 29 | En el diagrama de linaje, la leyenda de las flechas grises dice «Movimiento de datos» | Dos de esas flechas no son cargas PySpark: la carga del simulador a PostgreSQL y la consulta SQL sobre Gold. Cada flecha ya lleva su propia etiqueta | 6 | Revisión 6 |
| 30 | Airflow autentica con el gestor de Flask AppBuilder; `airflow-init` crea el administrador con `airflow users create` | La contraseña queda cifrada en `metadata-db`, como en Superset. El gestor simple la guarda en texto plano en un archivo que habría que compartir entre contenedores | 18, 45.4 | Validación 12; Revisión 6 |
| 31 | El dataset definitivo es el regenerado: mismas tablas, filas y catálogos que el primero, con medidas correlacionadas como en un catálogo real y textos y nombres legibles | El primero cumplía el formato, pero sus medidas crecían con `movie_id` y solo tenía 847 títulos distintos, lo que habría dejado los dashboards sin sentido | 8 | Validación del dataset regenerado; Revisión 6 |
| 32 | El simulador arranca en modo de líneas y abre la interfaz con la primera tecla; atrapa `Ctrl-C` y repinta la pantalla completa cada 2 segundos | El contenedor tiene terminal aunque nadie esté conectado; `Ctrl-C` sin atrapar detiene el contenedor; quien se reconecta ve la pantalla a medias | 9.4, 9.8 | Validación 10; Revisión 6 |
| 33 | El UPDATE de relaciones actualiza también `updated_at` de la película | Sin eso no toca `movie`, el seguimiento aguas abajo no lo ve nunca y Silver no tiene fecha para el nuevo conteo | 9.3, 9.5, 31 | Validación 11; Revisión 6 |
| 34 | El seguimiento usa una conexión DuckDB de larga vida con un hilo dueño, `threads=2` y `memory_limit=128MB`; el instante de referencia se toma con `floor`; sondea cada 5 s y avisa a los 120 s | La conexión ve los snapshots nuevos sin reconectar; los valores por defecto de DuckDB no caben en el contenedor; un umbral redondeado pierde transacciones; una parada de Flink debe distinguirse de un retraso normal | 9.3, 9.6, 9.8 | Validación 11; Revisión 6 |
| 35 | Los 3 GB de Airflow se reparten 0.5 GB a `airflow-apiserver`, 2 GB a `airflow-scheduler` y 0.5 GB a `airflow-dag-processor`. La decisión 74 sube después el scheduler a 3 GB | En modo cliente el driver de Spark corre dentro del scheduler, que llegó a 1.41 GB | 39 | Medición de memoria; Revisión 6 |
| 36 | El DAG pasa a los jobs `dag_run.run_after` como timestamp de la corrida | En Airflow 3 una corrida lanzada a mano no tiene `logical_date` y la plantilla falla | 21 | Medición de memoria; Revisión 6 |
| 37 | La ruta canónica de las imágenes de una colección es el primer valor no nulo observado, y se conserva | Regla determinística y simple para las colecciones cuyas películas traen rutas distintas | 23 | Revisión 6 |
| 38 | `flink-cdc-submit` se detiene con error, sin borrar nada, si no hay checkpoint y Bronze ya tiene tablas | Un job de arranque no debe eliminar datos por su cuenta; la reconstrucción es un procedimiento explícito | 14, 38 | Revisión 6 |
| 39 | El DAG de Airflow se pausa mientras se reconstruye Bronze | Una corrida que lea Bronze a medio cargar cerraría versiones de filas que siguen existiendo | 38 | Revisión 6 |
| 40 | Checkpoint de Flink cada 30 s; el mantenimiento conserva los 5 últimos snapshots de cada tabla | El checkpoint de 30 s es el de la validación de volumen y las posteriores (las validaciones 2 a 4 usaron 10 s). Los 5 snapshots son un valor elegido, con margen frente a la cadencia del DAG; las pruebas de mantenimiento conservaron solo 1 | 14, 38 | Revisión 6 |
| 41 | El laboratorio se construye y se valida en un solo equipo `amd64`; ARM64 y Linux nativo quedan documentados como no probados | Es donde va a ejecutarse | 2.2 | Revisión 6 |
| 42 | Cada actividad se hace con su skill: `/java-developer`, `/python-developer` o `/solution-architect`; `AGENTS.md` es la entrada común de los cinco agentes | Mismo criterio de trabajo sea cual sea el agente que tome la actividad | Plan y `AGENTS.md` | Revisión 6 |
| 43 | No se conserva material del proyecto fuera del repositorio: cada servicio guarda su `Dockerfile` en su directorio y el Compose de la raíz los integra | Una sola fuente de verdad; los arneses de las validaciones eran desechables | 7, 39 | Revisión 6 |
| 44 | Gold se recarga completo en cada corrida, sin `MERGE` incremental | Con unos miles de películas es más simple y deja archivos sin deletes, que es lo que mejor lee DuckDB | 32 | Revisión 2 |
| 45 | Airflow usa `LocalExecutor` | Un solo equipo; no hace falta un broker ni ejecutores distribuidos | 18 | Diseño; registrada en la Revisión 6 |
| 46 | Hadoop 3.3.6 en la imagen de Flink, aunque existe la 3.5.0 | Es la versión que lista la guía oficial de Flink CDC, parte del conjunto probado con el conector | 14 | Diseño; registrada en la Revisión 6 |
| 47 | `max_slot_wal_keep_size = 2GB` en el PostgreSQL operacional | Acota el WAL que el slot retiene si Flink está detenido; sin él, un Flink caído llena el disco | 10 | Revisión 2 |
| 48 | Las vistas de DuckDB sobre Gold solo se crean para las tablas que existen | Gold no existe hasta la primera corrida del DAG, y una vista sobre una tabla inexistente haría fallar toda conexión de Superset | 34, 35 | D-8; Revisión 6 |
| 49 | `record_hash` usa las claves de negocio de las dimensiones, no las sustitutas | Un cambio descriptivo crea una versión de `dim_movie` y una `movie_sk` nueva, pero no debe crear snapshot | 27 | D-9; Revisión 6 |
| 50 | El simulador tiene un cuarto tipo de UPDATE, de catálogo: renombra una colección o una keyword y actualiza `updated_at` de la película | Sin él, el SCD2 de `dim_collection` y `dim_keyword` no se ejercita nunca | 9.5, 31 | D-10; Revisión 6 |
| 51 | El UPDATE de relaciones cambia géneros y keywords, no el reparto | Coherencia entre las secciones 9.5 y 31 | 9.5, 31 | D-11; Revisión 6 |
| 52 | `validate_bronze` comprueba que existen las 20 tablas y que el job de Flink está en `RUNNING`; no exige actividad reciente. `iceberg_maintenance` corre siempre al final (`trigger_rule = all_done`) | Con el simulador en pausa Bronze puede estar quieto; el mantenimiento hace más falta precisamente cuando algo falla | 18 | D-12 y D-13; Revisión 6 |
| 53 | Los siete productos Gold y las columnas de Silver son definitivos | Se quita la redacción provisional; el plan ya los trataba así | 22 a 29, 33 | D-14; Revisión 6 |
| 54 | El SQL de DuckDB va en dos archivos de `duckdb/init/`, montados en solo lectura en Superset, el simulador y el contenedor de línea de comandos | Una sola copia; el simulador usa solo el que adjunta el catálogo | 7, 34 | D-15; Revisión 6 |
| 55 | En el plan, F6 depende de F1 y F5, F10 de F8 y F9, `metadata-db` pasa a F2 y la comprobación de DuckDB sobre Gold pasa a F10 | Las actividades de cada fase necesitan lo que construyen esas fases | Plan | D-16; Revisión 6 |
| 56 | El camino más largo del plan pasa a incluir F10 | F10 depende ahora de F9 | Plan | D-16; Revisión 6 |
| 57 | Las fases anteriores al simulador se desarrollan con el dataset cargado a mano por `postgresql/scripts/load_dev_data.sql`; el diseño documenta cómo volver el laboratorio a cero | Permite avanzar con el volumen real sin esperar al simulador, y la prueba de extremo a extremo debe partir de un laboratorio limpio | 7, 39 | Segunda revisión; Revisión 6 |
| 58 | El DAG corre cada 10 minutos, activo desde que se crea, con `catchup=False` y `max_active_runs=1`; también se puede lanzar a mano | Gold se mantiene al día sin lanzar nada a mano, y con él los gráficos que se creen en Superset | 18 | Segunda revisión; Revisión 6 |
| 59 | Superset se entrega vacío: quien usa el laboratorio conecta la base DuckDB y crea sus datasets, gráficos y dashboards a mano, con la guía de la sección 35. No hay tarea `superset_import` ni paquete de dashboards versionado | Los dashboards los diseña el usuario final; el laboratorio lleva el dato hasta Gold y deja la herramienta lista | 18, 35 | Responsable; Revisión 6 |
| 60 | Ningún servicio declara reinicio automático; tras reiniciar el equipo se repite `docker compose up -d` | Con reinicio automático, Flink volvería sin su job y la captura quedaría parada sin aviso | 39, 40 | Segunda revisión; Revisión 6 |
| 61 | Al arrancar, el simulador lee de PostgreSQL lo ya insertado y continúa con la primera película pendiente (RF-13). La reproducibilidad por semilla vale para una ejecución continua desde una base vacía | Sin eso, reiniciar el contenedor repetiría las altas desde el principio y cada una fallaría por clave duplicada | 9.1, 9.5 | Segunda revisión; Revisión 6 |
| 62 | `dim_enrichment_code` se deriva del código con reglas fijas, sin archivo de referencia; se añaden las columnas `qualifier` y `quality_status` | Las columnas existían sin regla que las llenara. Un código que no encaja queda `unmapped`, como en las demás dimensiones | 29 | Segunda revisión; Revisión 6 |
| 63 | El tipo de UPDATE se elige con la semilla, con la misma probabilidad entre los que la película admite; el sufijo de renombrado sustituye al anterior; la reinserción automática solo ocurre cuando un INSERT ya no tiene películas pendientes | Es simple, reproducible y no añade variables de configuración | 9.5 | Segunda revisión; Revisión 6 |
| 64 | El snapshot de un borrado detectado por ausencia lleva como fecha el timestamp lógico de la corrida | Es la fecha que ya recibe `effective_to` en ese caso; la real no se conoce | 27, 31, 38 | Segunda revisión; Revisión 6 |
| 65 | La tecla `Q` solo cierra la interfaz; el simulador se detiene con `docker compose stop java-simulator` | Detenerlo desde la interfaz terminaría el contenedor, y es lo que se probó en la validación 10 | 9.3 | Segunda revisión; Revisión 6 |
| 66 | `.env.example` se versiona con valores de laboratorio, generados al azar, para todas las credenciales y secretos; es la única excepción a la regla de no versionar contraseñas ni claves | El entorno debe arrancar tal cual tras copiar la plantilla, y los puertos solo se publican en `127.0.0.1`. Quien exponga el laboratorio fuera de su máquina debe cambiarlos | 45.5 | Responsable; F2-01 |
| 67 | Los datos de RustFS se guardan en el volumen con nombre `rustfs-data`; es la única excepción a la regla de un directorio por servicio | Sobre un directorio compartido desde Windows, RustFS deja de responder bajo carga y devuelve 503, lo que termina el TaskManager de Flink y detiene el pipeline. Con el volumen, el mantenimiento completo termina sin errores. Se evaluó sustituir RustFS por SeaweedFS 4.55, que permitiría volver a un directorio y pasó sus pruebas; se descartó porque el volumen ya estaba hecho y probado y es el cambio menor | 7, 15, 39 | Responsable; F9-08 |
| 68 | Las vistas de `memory.main` se mantienen como base de los datasets de Superset, aunque un dataset físico sobre `lake.gold` también funciona | Es el camino que sigue la guía y el que se probó de principio a fin en las fases F10 a F12. Cada vista cuesta entre 5 y 9 ms por conexión | 34, 35 | Responsable; F12-05 |
| 69 | `rustfs/data/` se retira del repositorio: RustFS no tiene directorio propio | No se usa desde la decisión 67, y vacío invitaba a buscar ahí los datos | 7, 15 | Responsable; F12-05 |
| 70 | `flink-taskmanager` no lleva reinicio automático | Se mantiene la regla de que ningún servicio se reinicia solo. Si el pipeline se detiene, el DAG lo detecta en `validate_bronze` y `docker compose up -d` lo reanuda desde su último checkpoint | 14, 39 | Responsable; F12-05 |
| 71 | Las columnas de los siete productos Gold quedan como están en la sección 33 | Las definió la implementación de la fase F8 y la persona responsable las acepta sin cambios | 33 | Responsable; F12-05 |
| 72 | La regla de reanudación del simulador (RF-13) queda como está diseñada | Da por borradas las películas anteriores a la última presente. Solo se nota si alguien inserta a mano la última película del CSV, y está documentado | 9.5 | Responsable; F12-05 |
| 73 | Los jobs de `pyspark/` no llevan una suite de pruebas versionada | Sus comprobaciones son las tareas `validate_*` de cada corrida del DAG; las pruebas de cada fase se hicieron con scripts que no forman parte del repositorio. Lo mismo vale para las mediciones de tiempo y de memoria y para el seguimiento de cambios de las fases F5 a F12; la sección 44 del diseño separa lo que se puede repetir con el repositorio de lo que no | 7, 18, 44 | Responsable; F12-05 |
| 74 | El límite de `airflow-scheduler` sube de 2 a 3 GB. Airflow pasa a 4 GB (0.5, 3 y 0.5) y los límites de todos los servicios suman 16 GB | Con el dataset completo el contenedor pide 2.06 GiB de memoria propia y un pico de 2.47. Con 2 GB solo aguantó porque el equipo de pruebas tenía memoria de intercambio. Con 3 GB y sin intercambio, dos corridas completas terminaron bien | 18, 39 | Responsable; pruebas en Linux |
| 75 | Todo el laboratorio trabaja en UTC. Ningún servicio declara otra zona horaria y las pantallas muestran la hora en UTC | Una sola zona en todas las piezas. Los datos guardan instantes, así que la zona solo afecta a cómo se muestran. Se valoró mostrar la hora de Ciudad de México en las pantallas y se descartó | 5, 39 | Responsable; después de la `v1.0.2` |

### 1.2 Decisiones de versiones

ℹ️ **Criterio: la versión estable más reciente que el resto del stack admite.** Revisión inicial el 2026-11-22 y actualización de parches el 2026-12-24 contra Docker Hub, Maven Central y PyPI. Están en su última versión estable publicada (o último parche de su rama cuando se decidió no dar un salto menor): PostgreSQL 19.0, Flink CDC 3.7.0, Airflow 3.4.1 y su proveedor Spark 6.3.5 (existe el salto menor 6.4.0), Superset 6.1.0, RustFS 1.0.7 (existe el salto menor 1.1.0), `duckdb-engine` 0.17.0, JDBC 42.7.15, Commons CSV 1.14.1, Maven 3.10.3, `debian:trixie-20261218-slim`, `uv` 0.13.17 (existe 0.14.0) e Iceberg 1.12.0 en Spark. Los que quedan por debajo de la última publicada tienen un motivo de compatibilidad comprobado:

- **Flink 2.2.2 y no 2.3.1.** Flink 2.3.x ya está en Docker Hub, pero Flink CDC 3.7 solo soporta Flink 1.20 y 2.2: su tabla de compatibilidad lo declara y sus conectores se publican únicamente con los sufijos `-1.20` y `-2.2`. La 2.2.2 es el último parche de la línea 2.2.
- **Spark 4.1.4 y no 4.3.0.** Iceberg publica un runtime por cada versión menor de Spark. Iceberg 1.12.0 (la más reciente) cubre Spark 3.5, 4.0 y 4.1; en Maven Central no existe `iceberg-spark-runtime-4.2` ni `-4.3`, así que con 4.3.0 los jobs no podrían leer ni escribir Iceberg. La 4.1.4 es el último parche de la línea 4.1.
- **Iceberg 1.10.2 dentro de Flink y no 1.12.0.** Flink CDC 3.7.0 se compila contra Iceberg 1.10.1 y, en su perfil para Flink 2.x, usa el artefacto `iceberg-flink-runtime-2.0`. La guía oficial de Flink CDC «Real-time PostgreSQL Ingestion into Iceberg» lista ese conjunto para Flink 2.2.1: «Iceberg Flink runtime 1.10.1 (2.0)». Se adopta el último parche de esa misma línea, 1.10.2. No se salta a 1.11.0 (cambio de versión menor respecto a lo que compila el conector) ni al runtime 1.12.0 para Flink 2.2 (otro artefacto). Si el parche diera problemas, el respaldo es 1.10.1; ver [parte 2](#2-validaciones).
- **Dos versiones de Iceberg conviven.** Flink escribe Bronze con 1.10.2 y Spark lee Bronze y escribe Silver y Gold con 1.12.0. Las tablas se crean en formato v2, que ambas versiones y DuckDB leen.
- **Iceberg REST Catalog 1.10.1.** Es la etiqueta versionada más reciente de `apache/iceberg-rest-fixture` en Docker Hub; las versiones 1.10.2, 1.11.0 y 1.12.0 de Iceberg no publicaron imagen. Solo `latest` es más nueva, y la política de versiones la excluye.
- **DuckDB 1.5.6 y no 2.0.1.** Superset 6.1.0 declara `duckdb<2,>=1.4.2` en su extra `duckdb`, de modo que DuckDB 2.x queda fuera hasta que Superset lo admita. La 1.5.6 es la última versión de la serie 1.x.
- **Superset 6.1.0 y no 7.0.0.** De la 7.0.0 solo existen candidatas (`7.0.0rc3`).
- **DuckDB JDBC 1.5.6.0 y no 2.0.1.0.** El simulador usa la misma versión de DuckDB que Superset, que no admite la 2.x.
- **Lanterna 3.1.5.** Es la última estable; la 3.2.0 solo existe como `alpha1`.
- **Java 25 y no 27.** La 25 es la LTS vigente; 26 y 27 son versiones de soporte corto. Se fija la etiqueta exacta `25.0.5.1_2-jre` en lugar de la móvil `25-jre`.
- **Python 3.12 en las tres imágenes que lo usan.** PySpark exige la misma versión menor de Python en el driver y en los ejecutores. El driver corre dentro de Airflow (`SparkSubmitOperator` en modo cliente) y los ejecutores dentro de Spark. Las imágenes por defecto no coinciden: `apache/airflow:3.4.0` trae Python 3.13, `apache/spark:4.1.4-…-python3-ubuntu` trae el 3.10 de Ubuntu 22.04 y `apache/superset:6.1.0` trae 3.10, que dejó de tener soporte en octubre de 2026. Se toma 3.12 porque es la versión más alta común a las dos: Superset publica imagen hasta `-py312` y Airflow también ofrece `-python3.12`; la imagen de Spark la instala en su build. La validación 8 reprodujo el fallo con las imágenes por defecto y confirmó la solución. Ver «Despliegue de Airflow» en la sección 18.
- **PostgreSQL 19.0** se publicó el 2026-11-19, después de Flink CDC 3.7.0 (2026-10-10). Su compatibilidad con el conector se comprobó en la validación 1 de la [parte 2](#2-validaciones).

### 1.3 Decisiones abiertas

No queda ninguna decisión abierta.

Los números que faltan se cerraron en la Revisión 6: D-1, D-2, D-4, D-6 y D-3 son hoy, en ese orden, las decisiones vigentes 26 a 30, y D-5 es la 31. D-8 a D-16, abiertas en la revisión de coherencia de la documentación, son las vigentes 48 a 56. Los ocho puntos que dejó la segunda revisión de coherencia, más el del arranque del simulador tras un reinicio, son las vigentes 57 a 65. D-7 no era una decisión sino trabajo pendiente, y está hecho: los diagramas de arquitectura y de orden de arranque ya recogen la consulta del simulador a Bronze y el job `volumes-init`.

### 1.4 Decisiones descartadas

No se utilizará:

- BigQuery para este laboratorio local;
- carga exclusivamente batch de los CSV hacia PostgreSQL;
- DuckDB como sustituto del Iceberg REST Catalog;
- almacenamiento directo de Iceberg en carpetas manipuladas independientemente por cada motor;
- vectores o embeddings;
- JSON/arrays como sustitutos de la normalización operacional;
- Airflow como controlador evento-a-evento de Flink CDC;
- Superset accediendo directamente a Bronze o PostgreSQL para los dashboards finales;
- DELETE lógico como sustituto general del DELETE físico en el simulador operacional;
- `money` para montos;
- tipos PostgreSQL especializados que dificulten la interoperabilidad del CDC;
- DuckDB como servicio de red al que Superset se conecta;
- Spark 4.2 o 4.3 mientras Iceberg no publique un runtime para esas versiones;
- el Iceberg REST Catalog integrado de RustFS mientras siga en *preview*;
- SCD Type 2 en dimensiones cuyo único atributo es su propia clave o nombre;
- `movie_sk` como ancla de los bridges;
- la base operacional como almacén de metadatos de Airflow o Superset;
- pasos manuales de preparación fuera de Docker Compose;
- `cdc_op_ts` como primer origen de `effective_from`;
- reconciliar Bronze por fecha tras perder los checkpoints: conserva los tombstones, pero exige registrar cuándo empezó el snapshot y añade un job de reconciliación;
- una clave de RustFS de solo lectura para DuckDB;
- un estilo de flecha propio para la carga JDBC y la consulta SQL en el diagrama de linaje;
- el gestor de autenticación simple de Airflow 3;
- un `MERGE` incremental para Gold;
- una interfaz web o de escritorio para el simulador, en lugar de la consola;
- consultar la tabla de relación, o marcar la transacción como no seguible, para seguir un UPDATE de relaciones;
- la opción `MAX_TABLE_STALENESS` al adjuntar el catálogo desde el simulador;
- probar el simulador con el catálogo o RustFS caídos: el laboratorio corre en un entorno local controlado y no se contempla que un servicio deje de responder;
- poblar la base con el simulador para desarrollar las fases anteriores a él: obliga a terminar el simulador antes de Silver y alarga el camino más largo;
- un DAG que solo se lanza a mano;
- `restart: unless-stopped` en los servicios de larga duración, con algo que reenvíe el pipeline cuando vuelva el JobManager;
- un archivo de referencia para descomponer los códigos de enrichment: un código nuevo quedaría sin interpretar;
- un peso configurable por cada tipo de UPDATE;
- no crear snapshot cuando un borrado se detecta por ausencia: Gold perdería la marca `is_deleted` de esas películas;
- detener el simulador desde su interfaz;
- entregar datasets y dashboards ya construidos, importados por `superset-init` o por una tarea del DAG: los diseña quien usa el laboratorio;
- registrar la base de datos DuckDB en `superset-init`: la conecta quien usa el laboratorio, siguiendo la guía.

## 2. Validaciones

Antes de implementar el laboratorio completo conviene probar, con el mínimo de piezas, las uniones entre componentes que no están garantizadas por documentación. Cada una es una prueba de pocas horas.

| # | Qué se valida | Piezas mínimas | Si falla |
|---:|---|---|---|
| 1 | Flink CDC 3.7.0 lee el WAL de PostgreSQL 19.0 con `pgoutput` (snapshot inicial, INSERT, UPDATE, DELETE) | PostgreSQL, Flink, sink de consola | Usar PostgreSQL 18 |
| 2 | El sink Iceberg de Flink CDC escribe a través de un catálogo REST sobre RustFS, con el runtime Iceberg 1.10.2 | + RustFS, `iceberg-rest` | Volver a Iceberg 1.10.1, la versión de la guía; probar `catalog.properties.type: rest`; como último recurso, otro catálogo REST |
| 3 | `SOFT_DELETE` más `__data_event_type__` y `op_ts` producen tombstones con la fila completa, y qué valores toma `cdc_op_type` | las de la prueba 2 | Rediseñar la detección de DELETE en Silver |
| 4 | El catálogo conserva las tablas tras reiniciar el contenedor `iceberg-rest` | las de la prueba 2 | Cambiar el backend del catálogo |
| 5 | Spark 4.1.4 con Iceberg 1.12.0 lee las tablas Bronze escritas por Flink con Iceberg 1.10.2, incluidos los deletes de igualdad, y puede compactarlas | + Spark | Alinear la versión de Iceberg de Spark con la de Flink |
| 6 | DuckDB 1.5.6 adjunta el catálogo REST y lee una tabla Gold escrita por Spark | + DuckDB | Ajustar el formato de escritura de Gold |
| 7 | Superset 6.1.0 ejecuta el SQL de inicialización en cada conexión DuckDB, consulta Gold con varios workers y el coste de repetir la inicialización por consulta es aceptable | + Superset | Usar un archivo DuckDB de solo lectura generado por un job |
| 8 | Un job PySpark lanzado desde la imagen de Airflow (Python 3.12, modo cliente) corre en los ejecutores de la imagen de Spark con Python 3.12 instalado en el build | Spark, imagen de Airflow | Cambiar la forma de instalar Python en la imagen de Spark; como último recurso, lanzar `spark-submit` dentro del contenedor de Spark |
| 9 | Airflow 3.4.0 y Superset 6.1.0 migran y operan sus metadatos sobre PostgreSQL 19.0 | `metadata-db`, `airflow-init`, `superset-init` | Usar PostgreSQL 18 solo en `metadata-db` |
| 10 | Una interfaz Lanterna 3.1.5 funciona dentro del contenedor del simulador a través de `docker compose attach`, también desde una terminal de Windows | Imagen del simulador | Usar JLine, o reducir la interfaz a una salida de texto que se refresca |
| 11 | DuckDB JDBC 1.5.6.0 adjunta el catálogo REST y lee `bronze.movie` desde Java 25, con las extensiones instaladas en el build | Las de la prueba 2 + simulador | Consultar Bronze desde el simulador con el cliente Java de Iceberg, o quitar el seguimiento aguas abajo |
| 12 | Inicio de sesión en la interfaz de Airflow 3.4.0 con un administrador creado por `airflow-init` | Airflow, `metadata-db` | Cambiar de gestor de autenticación |

Estado de verificación de las versiones al 2026-11-22:

| Afirmación | Cómo se verificó |
|---|---|
| Existen, para `linux/amd64` y `linux/arm64`, las diez imágenes que tenía entonces la sección 3.2 del diseño; la undécima, `debian:trixie-20261104-slim`, se comprobó igual el 2026-11-23 | `docker manifest inspect` y API de etiquetas de Docker Hub |
| No hay versión estable más nueva de PostgreSQL (19.0), Airflow (3.4.0), Superset (6.1.0; la 7.0.0 está en `rc3`) ni RustFS (1.0.6). `apache/iceberg-rest-fixture` no tiene etiqueta versionada posterior a 1.10.1 | API de etiquetas de Docker Hub |
| Existen Flink 2.3.0 y Spark 4.3.0 en Docker Hub, y no se adoptan | API de etiquetas de Docker Hub |
| Flink CDC 3.7 soporta solo Flink 1.20 y 2.2 | Tabla de compatibilidad de Flink CDC (Context7); sufijos `-1.20` y `-2.2` de los artefactos en Maven Central |
| Existen los conectores Flink CDC `3.7.0-2.2`, `iceberg-flink-runtime-2.0` 1.10.2, `iceberg-spark-runtime-4.1_2.13` 1.12.0 e `iceberg-aws-bundle` en ambas versiones. 3.7.0 es la última versión de Flink CDC y 1.12.0 la última de Iceberg | `maven-metadata.xml` en Maven Central |
| No existe `iceberg-spark-runtime-4.2_2.13` ni `-4.3_2.13`; `iceberg-flink-runtime-2.0` llega hasta 1.11.0 | Listado de `org/apache/iceberg` en Maven Central |
| DuckDB 1.5.6 es la última 1.x (la última publicada es 2.0.1); `duckdb-engine` 0.17.0, el proveedor Spark de Airflow 6.3.4, JDBC 42.7.14 y Commons CSV 1.14.1 son las últimas versiones | PyPI y Maven Central |
| Superset 6.1.0 declara `duckdb<2,>=1.4.2` y `duckdb-engine>=0.17.0` en su extra `duckdb` | Metadatos de `apache-superset` 6.1.0 en PyPI |
| El proveedor Spark 6.3.4 depende de `pyspark-client>=4.0.0`; PySpark 4.1.4 declara soporte para Python 3.10 a 3.14 | Metadatos en PyPI |
| `apache/airflow:3.4.0` trae Python 3.13, `apache/superset:6.1.0` Python 3.10 y la imagen de Spark 4.1.4 se basa en Ubuntu 22.04; las variantes `-python3.12` y `-py312` traen Python 3.12 | Configuración de cada imagen (`docker buildx imagetools inspect`) |
| Las extensiones `httpfs` e `iceberg` de DuckDB 1.5.6 están publicadas para `linux_amd64` | Repositorio de extensiones de DuckDB |
| Flink CDC 3.7.0 se compila contra Iceberg 1.10.1 y usa `iceberg-flink-runtime-2.0` en su perfil Flink 2.x; incluye Debezium 1.9.8 | `pom.xml` del tag `release-3.7.0` |
| Iceberg soporta Spark 3.5, 4.0 y 4.1, y Flink 2.2 desde 1.12.0 | Tabla de soporte multi-motor de Iceberg |
| Opciones `metadata.list`, `SOFT_DELETE`, `route`, `table-id.include-database` y tipos de catálogo del sink | Documentación de Flink CDC 3.7.0 |
| Forma del pipeline PostgreSQL → Iceberg, dependencias para Flink 2.2.1 y creación automática de namespace y tablas | Guía oficial de Flink CDC (Context7; está en la rama principal, no en la documentación publicada de 3.7.0) |
| Sintaxis de `ATTACH ... (TYPE iceberg, ENDPOINT, AUTHORIZATION_TYPE 'none')` y del secreto S3 en DuckDB | Documentación de DuckDB (Context7) |
| Variables `CATALOG_*` del catálogo REST de referencia y uso de RustFS como object store | Quickstart de Spark de Iceberg (Context7) |
| Airflow corre como UID 50000 con GID 0 | Documentación de Airflow (Context7) |
| Superset abre conexiones analíticas con `NullPool` y expone `DB_CONNECTION_MUTATOR` | Código fuente de Superset (Context7) |
| La imagen `postgres` 18+ usa el volumen `/var/lib/postgresql` | README de la imagen oficial |
| RustFS corre como UID 10001 y su catálogo Iceberg integrado es *preview* | README de RustFS |
| La imagen del catálogo REST de referencia usa por defecto un archivo SQLite en `/tmp` del contenedor y declara un healthcheck | Configuración de la imagen `apache/iceberg-rest-fixture:1.10.1` |

Lo que **no** está verificado y por eso figura en la tabla de validaciones: el comportamiento conjunto de las piezas. Las nueve primeras pruebas se han ejecutado y superado. Las pruebas 10, 11 y 12 se añadieron en la Revisión 5; las tres se han superado. Abajo están los resultados y lo que cada una dejó sin cubrir.

### Resultados

| # | Fecha | Resultado |
|---:|---|---|
| 1 | 2026-11-22 | ✅ Superada |
| 2 | 2026-11-22 | ✅ Superada, con Iceberg 1.10.2 |
| 3 | 2026-11-22 | ✅ Superada |
| 4 | 2026-11-22 | ✅ Superada |
| 5 | 2026-11-22 | ✅ Superada |
| 6 | 2026-11-22 | ✅ Superada |
| 7 | 2026-11-22 | ✅ Superada, con tres ajustes al diseño |
| 8 | 2026-11-22 | ✅ Superada |
| 9 | 2026-11-22 | ✅ Superada |
| 10 | 2026-11-22 | ✅ Superada desde una terminal de Linux y otra de Windows, con cuatro ajustes al diseño |
| 11 | 2026-11-22 | ✅ Superada, con ajustes al diseño y dos decisiones nuevas |
| 12 | 2026-11-22 | ✅ Superada con los dos gestores de autenticación; se elige el de Flask AppBuilder |
| Volumen | 2026-11-22 | ✅ Superada, con dos requisitos nuevos para `flink-cdc-submit` |
| Silver y mantenimiento | 2026-11-22 | ✅ Superadas, con una restricción en el `MERGE` |
| Pérdida de checkpoints | 2026-11-22 | ❌ Bronze queda desalineado al repetir el snapshot. Se decidió reconstruir Bronze (decisión 27) |
| Reconstrucción de Bronze | 2026-11-22 | ✅ Superada: Bronze vuelve a coincidir con PostgreSQL y Silver cierra las claves ausentes |
| Dataset regenerado | 2026-11-22 | ✅ Superada, con observaciones menores; queda como dataset definitivo |
| Lectura de los CSV con Commons CSV | 2026-11-22 | ✅ Superada: los 20 archivos se leen igual que con una lectura de referencia |
| Memoria con todo el stack | 2026-11-22 | ✅ Superada: 7.9 GB de máximo bajo carga, sin ningún contenedor detenido por memoria |

#### Validación 1: Flink CDC 3.7.0 lee el WAL de PostgreSQL 19.0

Entorno: `postgres:19.0` con `wal_level=logical`, y `flink:2.2.1-java21` con la distribución de Flink CDC `3.7.0-2.2`, el conector `postgres` y el sink `values`, que imprime cada evento. El bloque `source` fue el de la sección 14, sin cambios. Se usaron tres tablas del esquema `catalog` (`movie`, `genre`, `movie_genre`) que cubren todos los tipos de la sección 11, una clave `IDENTITY`, una clave compuesta y un `ON DELETE CASCADE`. La clave `IDENTITY` era la del DDL de entonces; la decisión 7, en la Revisión 4, la sustituyó por claves asignadas por el dataset.

| Qué se comprobó | Resultado |
|---|---|
| Envío del pipeline | Aceptado; el job queda en `RUNNING` y completa checkpoints |
| Rol `elastiflix_cdc` con `REPLICATION` y `SELECT`, sin superusuario | Suficiente |
| Publicación creada por el DDL y `autocreate.mode: disabled` | El conector la reutiliza y crea él mismo el slot `elastiflix_cdc` con `pgoutput` |
| `tables: elastiflix.catalog.\.*` con `table-id.include-database: false` | Captura las tres tablas; el identificador que emite es `catalog.<tabla>` |
| Snapshot inicial | 10 de 10 filas previas, con sus claves primarias |
| Tipos | `bigint`→`BIGINT`, `integer`→`INT`, `text`→`STRING`, `date`→`DATE`, `boolean`→`BOOLEAN`, `numeric(p,s)`→`DECIMAL(p,s)` con la misma precisión y escala, `timestamp(6) with time zone`→`TIMESTAMP_LTZ(6)`; los `NULL` llegan como nulos |
| INSERT | Una transacción sobre tres tablas produce un evento por fila, todos con el mismo `op_ts` |
| UPDATE | Trae la fila anterior y la nueva completas |
| Columna larga (12 800 caracteres, almacenada en TOAST) no modificada por el UPDATE | Llega completa en la fila anterior y en la nueva, gracias a `REPLICA IDENTITY FULL` |
| DELETE con cascada | Un evento por la película y uno por cada relación, cada uno con la fila completa; primero llega el de la película y después los de sus relaciones |
| Reinserción de una clave borrada | Llega como INSERT normal |
| Caída del TaskManager con escrituras durante la caída | El slot se conserva inactivo en PostgreSQL; al volver, el job se restaura del último checkpoint y entrega los cuatro cambios pendientes |
| Pérdidas y duplicados | Ninguno: 24 eventos de datos, todos distintos, y los conteos por tabla coinciden con las filas finales de PostgreSQL |
| Avance del slot | `confirmed_flush_lsn` avanza tras los checkpoints; WAL retenido al final: 896 bytes |

Observaciones que afectan al diseño:

- **`op_ts` no vale `0` en el snapshot.** Las filas del snapshot traen el instante en que el conector las leyó. Se corrigieron las secciones 14 y 17, y la regla de `effective_from` de la sección 21 quedó marcada para revisión; la decisión 26 la resolvió después.
- **Ruido esperado en los logs.** Durante el snapshot PostgreSQL registra `replication slot "elastiflix_cdc_0" does not exist`, una vez por tabla. Todo indica que el conector intenta borrar un slot auxiliar de la fase de snapshot que no llegó a crear; no se investigó más. No afecta al resultado y no debe tratarse como fallo en los healthchecks.

Lo que esta prueba no cubre: las 20 tablas reales, el volumen del dataset completo y el reinicio del JobManager, porque los checkpoints se guardaron en memoria. El sink Iceberg y las columnas `cdc_op_type` y `cdc_op_ts` corresponden a las validaciones 2 y 3.

#### Validaciones 2, 3 y 4: sink Iceberg, tombstones y persistencia del catálogo

Entorno: el de la validación 1 más `rustfs/rustfs:1.0.6`, `apache/iceberg-rest-fixture:1.10.1` y, en la imagen de Flink, el conector `iceberg` `3.7.0-2.2`, `iceberg-flink-runtime-2.0` 1.10.2, `iceberg-aws-bundle` 1.10.2, Hadoop client 3.3.6 y Commons Logging 1.2. El pipeline fue el borrador completo de la sección 14, sin cambios. Los datos se leyeron con `duckdb/duckdb:1.5.6` usando el SQL de la sección 34.

| # | Qué se comprobó | Resultado |
|---:|---|---|
| 2 | Catálogo REST por `catalog-impl`, con `S3FileIO` sobre RustFS | El pipeline arranca a la primera y completa checkpoints sin errores |
| 2 | Runtime Iceberg 1.10.2 con el conector compilado contra 1.10.1 | Funciona; no hizo falta volver a 1.10.1 |
| 2 | Creación automática de namespace y tablas | El conector crea `bronze` y sus tres tablas; en `bronze.movie` se comprobó que queda sin particionar, en formato v2 y con la clave primaria como campo identificador |
| 2 | Bucket creado por `rustfs-init` con `curl --aws-sigv4` | Correcto |
| 2 | Tipos en Iceberg | `DECIMAL` con su precisión y escala, `DATE`, `TIMESTAMP WITH TIME ZONE`; `cdc_op_type` es texto y `cdc_op_ts` es `BIGINT` |
| 2 | Columna de 12 800 caracteres | Llega completa |
| 3 | Valores de `cdc_op_type` | `+I` para el snapshot y los INSERT, `+U` para los UPDATE, `-D` para los DELETE |
| 3 | Tombstone | La fila borrada permanece con `-D`, todos sus valores y el `cdc_op_ts` del borrado; lo mismo cada relación borrada por la cascada |
| 3 | Una fila por clave primaria | Sí: cada UPDATE o DELETE sustituye a la fila anterior |
| 3 | Reinserción de una clave borrada | Sustituye al tombstone por una fila `+I`; las relaciones borradas siguen como `-D` |
| 3 | UPDATE y DELETE de la misma fila dentro de un checkpoint | Queda `-D` con los valores del UPDATE; el `+U` intermedio no se ve, como anticipa la sección 17 |
| 3 | INSERT y DELETE de una clave nueva dentro de un checkpoint | Queda un tombstone de una fila que Bronze nunca mostró viva |
| 4 | Reinicio del contenedor `iceberg-rest` | Tablas y snapshots intactos |
| 4 | Recreación del contenedor con `CATALOG_URI` apuntando a `/catalog` | Tablas y snapshots intactos; SQLite funciona sobre el bind mount en NTFS |
| 4 | Flink tras recrear el catálogo | Sigue publicando snapshots sin reiniciar el job |

Observaciones que afectan al diseño:

- **Las credenciales S3 no estaban en el borrador.** Se resuelven con las variables `AWS_*` en los dos contenedores de Flink (sección 14).
- **El catálogo no es en memoria por defecto**, sino un archivo en `/tmp` del contenedor; la conclusión sobre la persistencia no cambia (sección 16).
- **Bronze acumula deletes desde el primer cambio.** Tras cuatro commits, `bronze.movie` tenía 5 filas (dos de ellas tombstones) repartidas en 4 archivos de datos con 11 registros, más 4 archivos de deletes de igualdad y 1 de deletes posicionales. Confirma que la compactación de la sección 38 hace falta desde el inicio.
- **Silver debe aceptar tombstones sin fila previa.** Una clave insertada y borrada entre dos corridas llega solo como `-D`; `bronze_to_silver.py` no debe suponer que antes hubo una versión vigente.
- **DuckDB ya lee Bronze.** El SQL de la sección 34 adjuntó el catálogo y leyó tablas con deletes de igualdad sin ajustes. Adelantó parte de la validación 6, que entonces seguía pendiente porque se refiere a tablas Gold escritas por Spark; se superó después.

Lo que estas pruebas no cubren: las 20 tablas, el volumen real, el intervalo de checkpoint de 30 s previsto (se usó 10 s), los checkpoints persistidos en `flink/data/` y la lectura desde Spark, que es la validación 5.

#### Validaciones 5 y 6: Spark sobre Bronze y DuckDB sobre Gold

Entorno: el de las validaciones 2 a 4, con Flink escribiendo Bronze, más un clúster Spark standalone (`apache/spark:4.1.4-scala2.13-java21-python3-ubuntu`, un master y un worker) con `iceberg-spark-runtime-4.1_2.13` 1.12.0 e `iceberg-aws-bundle` 1.12.0 en `/opt/spark/jars`. Los jobs PySpark se lanzaron con `spark-submit` en modo cliente contra el master.

Configuración del catálogo en Spark, la misma para leer Bronze y escribir Gold:

```properties
spark.sql.extensions                        org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions
spark.sql.catalog.lake                      org.apache.iceberg.spark.SparkCatalog
spark.sql.catalog.lake.type                 rest
spark.sql.catalog.lake.uri                  http://iceberg-rest:8181
spark.sql.catalog.lake.warehouse            s3://warehouse/
spark.sql.catalog.lake.io-impl              org.apache.iceberg.aws.s3.S3FileIO
spark.sql.catalog.lake.s3.endpoint          http://rustfs:9000
spark.sql.catalog.lake.s3.path-style-access true
spark.sql.session.timeZone                  UTC
```

Las credenciales S3 llegan, igual que en Flink, por las variables `AWS_*` del master, del worker y del contenedor que lanza el job.

| # | Qué se comprobó | Resultado |
|---:|---|---|
| 5 | Spark 4.1.4 con Iceberg 1.12.0 lee tablas escritas por Flink con Iceberg 1.10.2 | Lee las tres tablas; las filas vivas y los tombstones coinciden con PostgreSQL |
| 5 | Deletes de igualdad | Se aplican: con 8 registros en archivos de datos, `bronze.movie` devuelve sus 4 filas |
| 5 | Esquema visto por Spark | Tipos correctos, `NOT NULL` conservado y `timestamp` con zona UTC |
| 5 | Compactación con `rewrite_data_files`, `rewrite_position_delete_files` y `expire_snapshots` | Termina bien en las tres tablas; `movie_genre` y `genre` quedan en 1 archivo de datos y 0 de deletes |
| 5 | Compactación con Flink escribiendo un UPDATE cada 2 s | Sin conflictos de commit; el job de Flink sigue en `RUNNING`, sin reinicios ni checkpoints fallidos |
| 5 | Contenido tras compactar | Idéntico: misma huella en `movie_genre` y `genre`, y `movie` coincide con PostgreSQL tras los 30 UPDATE concurrentes |
| 5 | Lectura con DuckDB después de la compactación | Mismo resultado que Spark |
| 6 | Spark crea el namespace `gold` y una tabla con `CREATE OR REPLACE TABLE ... USING iceberg`, formato v2 | Correcto |
| 6 | DuckDB 1.5.6 lee la tabla Gold escrita por Spark | Mismas filas y tipos: `DECIMAL(19,2)`, `DATE`, `TIMESTAMP WITH TIME ZONE`, `BIGINT`, texto |
| 6 | Agregaciones en DuckDB sobre Gold | Correctas |
| 6 | Segunda corrida de recarga completa tras un DELETE y un UPDATE en origen | DuckDB ve el contenido nuevo: la película borrada desaparece y la medida cambia |

Observaciones que afectan al diseño:

- **Bronze se ensucia muy rápido.** Recién compactada, `bronze.movie` acumuló en un minuto 9 archivos de datos, 8 de deletes de igualdad y 8 de deletes posicionales para 4 filas, por los 30 UPDATE de la prueba. Con el checkpoint de 30 s previsto serán menos commits, pero la tarea `iceberg_maintenance` debe correr en cada ejecución del DAG, no de forma ocasional.
- **Gold conserva un snapshot por recarga.** `CREATE OR REPLACE TABLE` no borra el historial; tras dos corridas la tabla tenía 2 snapshots. La expiración de snapshots de la sección 38 aplica también a Gold.
- **El SQL de DuckDB de la sección 34 no necesita cambios.** Funcionó igual contra tablas de Flink, tablas compactadas y tablas de Spark.

Lo que estas pruebas no cubren: los jobs corrieron con el Python 3.10 de la imagen de Spark tanto en el driver como en los ejecutores, así que no dicen nada del desajuste con Airflow, que es la validación 8. Tampoco cubren el `MERGE` de Silver, tablas particionadas, lectores concurrentes durante una recarga de Gold ni el volumen real.

#### Validación 7: Superset sobre DuckDB, y la mitad de la 9

Entorno: `rustfs/rustfs:1.0.6`, `apache/iceberg-rest-fixture:1.10.1`, la imagen de Spark de la validación 5 para escribir dos tablas Gold (6,899 y 120 filas), `postgres:19.0` como `metadata-db` y una imagen propia sobre `apache/superset:6.1.0-py312` con `psycopg2-binary`, `duckdb` 1.5.6 y `duckdb-engine` 0.17.0. Superset corrió con cuatro workers de Gunicorn. **La red del Compose se declaró interna, sin salida a Internet**, para que cualquier descarga en runtime fallara a la vista. Las consultas se lanzaron por la API REST de Superset, que es el camino de SQL Lab y de los gráficos.

| Qué se comprobó | Resultado |
|---|---|
| `superset db upgrade`, creación del administrador y `superset init` sobre PostgreSQL 19.0 | Correcto: 344 migraciones aplicadas, sin errores |
| Registro de la base con `superset set-database-uri` y la URI `duckdb:///:memory:` | Correcto; Superset la reconoce como `duckdb` |
| El hook ejecuta el SQL de inicialización en cada conexión | Sí: una inicialización por consulta, lo que confirma el `NullPool` |
| Extensiones precargadas, sin red | **Falló con el diseño original:** `iceberg` intenta descargar `avro`. Con `avro` instalada en el build, correcto |
| Extensiones fuera de `/app/superset_home`, con un volumen montado en esa ruta | Correcto con `extension_directory` |
| SQL Lab sobre `lake.gold.<tabla>`: conteos, agregaciones, tipos y un join entre dos tablas Gold | Correcto |
| DML desde SQL Lab | Rechazado por Superset (`DML_NOT_ALLOWED_ERROR`) |
| Dataset físico sobre una tabla Iceberg adjunta | **No sirve:** Superset detecta una sola columna sin tipo y el gráfico falla |
| Dataset físico sobre una vista de `memory.main` | Correcto: las 12 columnas con su tipo, y la consulta de gráfico funciona |
| Dataset virtual con SQL sobre `lake.gold` | Funciona, pero las columnas `DECIMAL` quedan sin tipo |
| Varios workers | Las consultas se reparten entre los cuatro; cada uno inicializa su propio DuckDB |
| Fiabilidad | 729 de 730 consultas correctas. La fallida fue un error interno de Superset (`'NoneType' object has no attribute 'push'`) que no se reprodujo en cinco rondas más |
| Metadatos de Superset en PostgreSQL 19 tras las pruebas | 759 consultas y 3 datasets registrados, sin errores |

Coste de repetir la inicialización en cada consulta:

| Medida | Sin vistas | 2 vistas | 7 vistas |
|---|---:|---:|---:|
| Inicialización, mediana en secuencia | 42 ms | 60 ms | 79 ms |
| Inicialización, mediana con 8 consultas simultáneas | 102 ms | 115 ms | 162 ms |
| Consulta completa por la API, mediana en secuencia | 137 ms | 158 ms | 170 ms |
| Consulta completa por la API, P95 con 8 simultáneas | 399 ms | 414 ms | 440 ms |
| Consultas por segundo con 8 simultáneas | 24.6 | 22.9 | 21.0 |

La misma consulta sobre una conexión ya inicializada tarda 7 ms: la inicialización pesa más que la consulta, pero el total es aceptable.

Observaciones que afectan al diseño, ya incorporadas en las secciones 34 y 35:

- **Hay que instalar `avro`** además de `httpfs` e `iceberg`. Es el fallo más serio que encontró esta prueba: con Internet pasa inadvertido, porque DuckDB la descarga sola, y sin Internet rompe todas las consultas.
- **Los datasets van sobre vistas**, no sobre las tablas Iceberg. Lo que el diseño daba como opcional pasa a ser necesario.
- **La imagen de Superset necesita `psycopg2-binary`**: la base de la serie 6.1 no trae ningún driver.
- Los datasets se crean con esquema `main`. Con `memory.main` el gráfico funciona, pero una tarea interna de Superset que detecta formatos de fecha falla al citar ese nombre como si fuera un solo identificador.
- **Actualización, fase F10.** Dos de estas observaciones no se reprodujeron en el laboratorio ya construido, con las mismas versiones. Un dataset físico sobre `lake.gold.financial_performance` trajo sus 18 columnas con tipo y su consulta de gráfico funcionó. Y un dataset creado desde la interfaz, que solo ofrece el esquema como `memory.main`, funcionó sin que apareciera el fallo de la detección de formatos de fecha. No se ha investigado qué cambió. Las vistas se mantienen (decisión 68).

Lo que esta prueba no cubre: la interfaz web en un navegador, la importación de dashboards, la caché de resultados de Superset y el volumen real de Gold. La opción `READ_ONLY` al adjuntar el catálogo no se probó. La parte de Airflow de la validación 9 se comprobó después, junto con la 8.

#### Validaciones 8 y 9: Python de Airflow y Spark, y metadatos sobre PostgreSQL 19

Entorno: `postgres:19.0` como `metadata-db`, `rustfs/rustfs:1.0.6`, `apache/iceberg-rest-fixture:1.10.1`, un clúster Spark standalone y los tres servicios de Airflow 3 (`airflow-apiserver`, `airflow-scheduler` y `airflow-dag-processor`) con `LocalExecutor`. La imagen de Airflow parte de `apache/airflow:3.4.0-python3.12` y añade Java 21, `pyspark` 4.1.4, `pyspark-client` 4.1.4, el proveedor Spark 6.3.4 y los JAR de Iceberg 1.12.0. La de Spark es la de la validación 5 más Python 3.12 instalado con `uv`. La red del Compose fue interna, sin salida a Internet.

Se usaron dos jobs: uno solo con la API de DataFrame y otro con una UDF de Python, una operación sobre RDD y una escritura en Iceberg.

Primero, el fallo que motivó el cambio de diseño, con los ejecutores todavía en el Python 3.10 de la imagen base:

| Caso | Driver | Ejecutores | Resultado |
|---|---|---|---|
| Job solo con DataFrame | 3.12 | 3.10 | Termina bien: no ejecuta Python en los ejecutores |
| Job con UDF de Python | 3.12 | 3.10 | **Falla:** `PYTHON_VERSION_MISMATCH`, «Python in worker has different version: 3.10 than that in driver: 3.12» |
| Job con UDF, pidiendo `python3.12` | 3.12 | 3.10, sin `python3.12` | **Falla:** `Cannot run program "python3.12"` |

Después, con Python 3.12 en los dos lados y el DAG lanzado por el scheduler:

| Qué se comprobó | Resultado |
|---|---|
| Python 3.12 instalado con `uv` en la imagen de Spark | Correcto: 3.12.16, el mismo parche que trae la imagen de Airflow |
| `pyspark` y `pyspark-client` en la misma versión | Correcto: ambos 4.1.4; el paquete importado reporta 4.1.4 |
| Airflow detecta el DAG | Sí, sin errores de importación |
| DAG con dos `SparkSubmitOperator` encadenados, disparado a mano | `success` al primer intento, 29 s en total |
| Modo cliente contra el clúster standalone | El driver corre en `airflow-scheduler` y los ejecutores se conectan de vuelta a él |
| UDF de Python y operación sobre RDD en los ejecutores | Corren con Python 3.12.16 |
| Escritura y lectura de una tabla Iceberg desde el job lanzado por Airflow | Correcto, con los JAR de Iceberg en la imagen de Airflow |
| `airflow db migrate` sobre PostgreSQL 19.0 | Correcto: 73 tablas creadas, sin errores |
| `airflow-apiserver`, `airflow-scheduler` y `airflow-dag-processor` sobre PostgreSQL 19.0 | Arrancan y operan; ningún error ni traza en sus logs durante la prueba |
| Sin salida a Internet | Nada intentó descargar en runtime |

La validación 9 queda completa: Superset se comprobó en la validación 7 y Airflow aquí.

Decisión que quedaba abierta y se cierra: Python 3.12 se instala en la imagen de Spark con `uv`. Los detalles de las dos imágenes están en la sección 18.

Lo que estas pruebas no cubren: los jobs reales `bronze_to_silver.py` y `silver_to_gold.py`, la programación periódica del DAG, los reintentos, el `MERGE` de Silver y la arquitectura `arm64`. El DAG se disparó por línea de comandos; no se usó la interfaz web de Airflow.

#### Validación de volumen: las 20 tablas y el dataset completo

Las validaciones 1 a 6, 8 y 9 usaron tres tablas y unas decenas de filas, y la 7, dos tablas Gold de prueba. Esta repite el camino PostgreSQL 19 → Flink CDC → Bronze con el esquema completo de la sección 12 y el dataset de `raw_data/`, y cubre lo que aquellas dejaron fuera: volumen, checkpoint de 30 s, checkpoints persistidos y reinicio del JobManager.

Entorno: el de las validaciones 2 a 4, con el pipeline de la sección 14 sin cambios, checkpoint cada 30 s, checkpoints en un volumen compartido por JobManager y TaskManager, y los límites de memoria de la sección 39 (PostgreSQL 1 GB, JobManager 1 GB, TaskManager 2 GB, RustFS 1 GB, catálogo 0.5 GB). El dataset se cargó con `COPY`, solo como forma de poblar la base para la prueba. Los conteos de Bronze se leyeron con DuckDB.

| Qué se comprobó | Resultado |
|---|---|
| DDL de las 20 tablas, con sus claves, `CHECK`, cascadas y `REPLICA IDENTITY FULL` | Se aplica sin errores; las 20 tablas entran en la publicación |
| Carga de los 20 CSV | 438,925 filas en 6 s, sin violar ninguna restricción |
| Snapshot inicial de las 20 tablas | Completo en unos 70 s; el conector crea las 20 tablas Bronze |
| Bronze frente a PostgreSQL tras el snapshot | Las 20 tablas coinciden fila por fila en número: 438,925 |
| 2,000 UPDATE, 300 DELETE con cascada y 150 reinserciones, en streaming | Bronze coincide con PostgreSQL en las 20 tablas (431,884 filas vivas) y conserva 7,041 tombstones |
| Marcas de operación | 1,700 películas en `+U`, 150 en `-D` y las reinsertadas en `+I`, como corresponde |
| Memoria bajo carga | TaskManager 1.1 de 2 GB, JobManager 0.58 de 1 GB, PostgreSQL 0.25 de 1 GB, catálogo 0.2 de 0.5 GB, RustFS 0.09 de 1 GB |
| Checkpoints de 30 s | Todos completados, en menos de 1 s cada uno; ninguno fallido |
| Retención de WAL | El slot confirma con un retraso de unos tres checkpoints; llegó a retener 31 MB y bajó a menos de 1 MB |
| Reinicio de JobManager y TaskManager | El job se pierde: el clúster arranca sin jobs. El slot queda inactivo en PostgreSQL |
| Reenvío con `--from-savepoint` al checkpoint retenido | Retoma sin repetir el snapshot: solo cambiaron en Bronze las 196 filas afectadas por los cambios hechos durante la parada, y los conteos vuelven a coincidir |
| Segundo envío con el job ya en ejecución | **Dañino:** Flink lo acepta y un segundo job repite el snapshot completo. Las filas cuadran, pero todas vuelven a `+I` con un `cdc_op_ts` nuevo |
| Lectura de Bronze sin compactar | 1.4 s tras el snapshot, 13 s tras los cambios en streaming y 192 s tras el snapshot duplicado, para contar las 20 tablas |

Consecuencias para el diseño, ya incorporadas en la sección 14:

- **El job no sobrevive a un reinicio del JobManager.** El diseño decía que el pipeline retomaba solo desde su último checkpoint; eso vale para una caída del TaskManager, no para el JobManager.
- **`flink-cdc-submit` necesita lógica**, no solo un envío: detectar un job ya en ejecución y, si no lo hay, reanudar desde el checkpoint retenido.
- **Los checkpoints deben retenerse** y vivir en un directorio compartido por JobManager y TaskManager, propiedad del usuario `flink`.

Otras observaciones:

- El presupuesto de memoria de la sección 39 es holgado para Flink y PostgreSQL con este volumen.
- La degradación de lectura confirma con cifras lo que ya indicaba la validación 5: sin compactación, el coste de leer Bronze crece con cada cambio.
- El DDL usado es un borrador escrito a partir de la sección 12; todavía no está en `postgresql/init/`.

Lo que esta prueba no cubre: el simulador Java (los datos se cargaron con `COPY` y con SQL), la compactación a este volumen, Silver y Gold, y la pérdida de los checkpoints.

#### Validación de Silver, mantenimiento a volumen y pérdida de checkpoints

Entorno: el de la validación de volumen, con las 20 tablas y el dataset completo en Bronze, más un clúster Spark standalone con los límites de la sección 39 y un contenedor que hace de driver en modo cliente.

**`MERGE` SCD2 de `dim_movie`.** Un prototipo de `bronze_to_silver` para esa dimensión, con un único `MERGE INTO` que cierra versiones e inserta las nuevas, claves sustitutas por `max + row_number` y las filas especiales 0 y -1. Para `effective_from` usó la variante propuesta en la sección 21: `updated_at` en las filas vivas y `cdc_op_ts` en los tombstones.

| Corrida | Cambios en origen | Resultado |
|---|---|---|
| 1 | Primera carga | Una versión vigente por película viva; 10 s |
| 2 | 500 UPDATE descriptivos, 500 UPDATE solo de medidas, 100 DELETE | 600 versiones cerradas y 500 nuevas; los UPDATE de medidas no generan versión |
| 3 | Reinserción de 50 películas borradas | 50 versiones nuevas con `version_number` 2; ninguna cerrada |
| 4 | Ninguno | No se ejecuta el `MERGE` ni se crea snapshot: idempotente |

En las cuatro corridas se cumplieron las comprobaciones de `validate_silver`: una sola versión vigente por película, rangos sin solapes, claves sustitutas sin repetir y versiones vigentes iguales al estado de Bronze. Cada corrida tardó unos 10 s.

- **Restricción encontrada:** con un DataFrame en caché como origen, el `MERGE` falla con un error interno de Spark. Con una vista temporal o una tabla de trabajo funciona (sección 19).
- **Lo que no cubre:** el resto de dimensiones, los hechos y los bridges.

**Mantenimiento de las 20 tablas Bronze**, con Flink recibiendo 20 UPDATE cada 3 s:

| Medida | Resultado |
|---|---|
| Duración total | 62 s para las 20 tablas, entre 2 y 4 s por tabla |
| Archivos de datos | De 51 a 20 |
| Archivos de deletes eliminados | 51 de igualdad y 3 posicionales |
| Conflictos con Flink | Ninguno; el job siguió en `RUNNING` sin checkpoints fallidos |
| Bronze frente a PostgreSQL después | Las 20 tablas coinciden |
| Lectura de las 20 tablas con DuckDB | De 9.3 s a 0.2 s |

**Pérdida de los checkpoints.** Con Flink detenido se borraron los checkpoints, se hicieron 30 UPDATE y 3 DELETE en PostgreSQL y se envió el pipeline de nuevo, sin checkpoint.

| Qué se observó | Resultado |
|---|---|
| Envío nuevo con el slot ya existente | Aceptado; el job reutiliza el slot y queda en `RUNNING` |
| Snapshot repetido | Todas las filas existentes vuelven a escribirse, con `cdc_op_ts` nuevo |
| UPDATE hechos durante la parada | Llegan, porque el snapshot lee el estado actual |
| **DELETE hechos durante la parada** | **No llegan:** las 3 películas y 89 filas de sus relaciones siguen vivas en Bronze, sin tombstone |
| Bronze frente a PostgreSQL | **No coinciden:** 434,323 filas vivas frente a 434,231 |
| Silver después | Ninguna versión nueva, porque el contenido no cambió; pero conserva como vigentes las 3 películas borradas |
| Lectura de Bronze | 189 s, por los deletes de igualdad del snapshot repetido |

El diseño afirmaba que repetir el snapshot era seguro porque la escritura es un upsert por clave. Vale para inserciones y actualizaciones, no para borrados. Se decidió reconstruir Bronze (decisión 27, procedimiento en la sección 38). La comprobación está más abajo.

#### Validación de la reconstrucción de Bronze

Entorno: el de la validación de Silver, con las 20 tablas y el dataset completo, y el prototipo de `bronze_to_silver` para `dim_movie` ampliado con la regla nueva: una versión vigente cuya clave no aparece en Bronze se cierra con el timestamp lógico de la corrida.

Antes de la pérdida, con el pipeline en marcha, se hicieron 500 UPDATE descriptivos, 500 de medidas y 100 DELETE, y Silver los procesó: quedaron 4,587 tombstones en Bronze. Después se detuvo Flink, se borraron los checkpoints y, sin job, se hicieron 30 UPDATE descriptivos, 20 de medidas y 3 DELETE con su cascada.

| Paso | Resultado |
|---|---|
| Eliminar las 20 tablas Bronze por la API del catálogo, con `purgeRequested=true` | 5 s. No queda ninguna tabla ni ningún objeto bajo `bronze/` en RustFS |
| `bronze_to_silver` mientras las tablas no existen, antes del envío y 12 s después | Falla con `TABLE_OR_VIEW_NOT_FOUND`; no escribe nada |
| Envío nuevo, sin checkpoint y con el slot de replicación ya existente | Aceptado; el job queda en `RUNNING`, sin fallos, y el slot pasa a activo |
| Snapshot | Completo unos 48 s después del envío |
| Bronze frente a PostgreSQL | **Coinciden las 20 tablas:** 434,246 filas vivas en ambos. Ningún tombstone; todas las filas con `+I` |
| Primera corrida de Silver | 33 versiones cerradas y 30 nuevas: las 30 de los UPDATE descriptivos y las 3 películas borradas durante la parada, estas con `effective_to` igual al timestamp lógico |
| Efecto de la recarga completa en Silver | Ninguno: ni los 20 UPDATE de medidas ni las 6,746 películas sin cambios generan versión |
| Las 100 películas borradas antes de la pérdida | Sin cambios en Silver: su versión ya estaba cerrada y sigue cerrada, aunque su tombstone ya no exista en Bronze |
| Segunda corrida de Silver, sin cambios | No ejecuta el `MERGE` ni crea snapshot |
| Reinserción posterior de 50 de las películas borradas | Llega a Bronze por streaming; Silver crea 50 versiones con `version_number` 2 |
| Comprobaciones de `validate_silver` en cada corrida | Una sola versión vigente por película, sin solapes, claves sustitutas sin repetir y versiones vigentes iguales al estado de Bronze |

- **Lo que confirma:** el procedimiento de la sección 38 y la regla de la sección 19. La reconstrucción completa, de eliminar las tablas a tener Bronze alineado, tarda cerca de un minuto.
- **Lo que no cubre:** una corrida de Silver que encuentre unas tablas Bronze ya recreadas y otras todavía no, que es el motivo de pausar el DAG; la pausa en sí, porque no había Airflow en la prueba; el resto de dimensiones, los hechos y los bridges; y el paso del script de envío que se detiene cuando no hay checkpoint y Bronze ya tiene tablas.
- **Un dato para el mantenimiento:** tras la reconstrucción, leer las 20 tablas con DuckDB tardó 57 s, igual que tras el primer snapshot. El snapshot escribe un delete de igualdad por fila; hay que compactar después (sección 38).

#### Validación del dataset regenerado

El dataset de `raw_data/` se regeneró para corregir los defectos del primero. La entrega cambió 8 de los 20 CSV (`movie`, `movie_cast`, `movie_keyword`, `movie_enrichment`, `person`, `keyword`, `production_company` y `collection`), el generador y su README; los otros 12 CSV son idénticos byte a byte. Se comprobó con dos validadores propios, que no usan nada del generador, y con una carga real.

| Qué se comprobó | Resultado |
|---|---|
| Formato, cabeceras, claves, integridad referencial, volúmenes, nulos, rangos, catálogos y defectos intencionales (el validador de la primera versión) | 81 comprobaciones superadas y 4 con observaciones, descritas abajo |
| Filas por tabla | Las mismas: 438,925 en total y 6,899 películas |
| Ninguna medida crece de forma monótona con `movie_id` | Correcto |
| 13 correlaciones de Spearman con `movie_id` y 11 entre pares de medidas, con tolerancia ±0.15 | Las 24 dentro de la tolerancia; la mayor desviación es de 0.06 |
| `user_score` igual a `vote_average` redondeado | 39.9 % de las películas (se pedía un 40 %) |
| Títulos | 6,899 distintos de 6,899, con mayúsculas de título; mediana de 3 palabras |
| `plot`, `overview` y `tagline` | Todos distintos; prosa en inglés con 2,158 palabras distintas |
| Celdas con coma, comilla doble y salto de línea en `title`, `tagline`, `overview` y `plot` | Los 16 recuentos coinciden exactamente con los medidos en el catálogo original |
| Personas | Todas en alfabeto latino; 89 % de dos palabras; 5 % con diacríticos; ningún nombre repetido |
| Keywords homónimas | Siguen los 18 nombres compartidos por dos `keyword_id`, y ya ninguna película lleva los dos |
| `imdb_id` | Únicos, en el rango pedido, 15 % de ocho dígitos y solo 7 pares consecutivos |
| `homepage` | 99.2 % distintas; todas en dominios reservados `.example` |
| Determinismo | Dos ejecuciones del generador con `--out` producen los mismos 20 CSV que están versionados (SHA-256) |
| Carga en PostgreSQL 19.0 con el DDL de la sección 12 y `COPY` | Sin errores: 438,925 filas, con todas las claves y restricciones activas |

Observaciones, ninguna bloqueante:

- **Coincidencias con nombres reales.** Contra listas propias de unos 200 nombres de cada tipo: 3 personas (`Julia Roberts`, `Paul Walker`, `James Stewart`), 2 títulos (`Misery`, `Rope`) y 4 compañías (`Fox Studios`, `Fox Entertainment`, `Fox Productions`, `Summit`). Son combinaciones al azar de nombres y palabras corrientes; el generador lleva listas de bloqueo, pero ninguna lista puede garantizar cero. Habrá más coincidencias que estas.
- **Más variedad de la pedida.** 6,898 valores distintos de `popularity` (se pedían unos 6,250), 4,015 de `vote_count` (unos 2,880) y 1,337 de `budget_usd` (unos 620).
- **Reparto de títulos.** 1,641 de una sola palabra (se pedían unos 1,375) y 794 con dígitos (unos 530); 419 terminan en un número, como una secuela.
- **`original_title` en alfabeto no latino:** 666 películas, no las 770 pedidas. Es el tope que permiten las frecuencias de idioma original, que no debían cambiar; la entrega lo declaró.
- **Una keyword se llama `none`.** No afecta a `COPY` ni a un lector RFC 4180, que distinguen el texto del campo vacío; conviene recordarlo si alguna herramienta interpreta ese texto como nulo.
- **Variantes de nombre de compañía.** Siguen los 18 pares «X» / «X Ltd.» del defecto intencional. Con nombres legibles hay además cientos de compañías que comparten palabra (`Summit`, `Summit Films`), que no son variantes sino compañías distintas.

Lo que no se comprobó: las dos excepciones de longitud que declara el README del dataset (mínimo de `homepage` y cola corta de `tagline`), más allá de que el validador de rangos no las señala. La lectura con Apache Commons CSV, que es la que usará el simulador, se comprobó después y está en el apartado siguiente.

#### Lectura de los CSV con Apache Commons CSV

Entorno: una sonda Java 25 con Apache Commons CSV 1.14.1 (`CSVFormat.RFC4180` con cabecera), compilada con `maven:3.10.0-eclipse-temurin-25` y ejecutada en `eclipse-temurin:25.0.5.1_2-jre` con el usuario `simulator`, sin red y con 512 MB de memoria, que es el presupuesto del simulador. Lee los 20 CSV de `raw_data/` y los deja en memoria, como pide el RF-01. La referencia es una lectura independiente con el módulo `csv` de Python.

| Comprobación | Resultado |
|---|---|
| Registros y columnas por archivo | Los mismos que la referencia en los 20 archivos: 438,925 registros |
| Contenido de todas las celdas | Idéntico: el SHA-256 del contenido canónico de cada archivo coincide en los 20 |
| Celdas vacías (nulos) | Las mismas: 8,126 en `movie` y 43 en `original_language` |
| Celdas de `movie` con coma, comilla doble y salto de línea | Los 16 recuentos coinciden con los del dataset; ningún retorno de carro |
| `plot` más largo | 3,000 caracteres, sin truncar |
| Con `setNullString("")` | Mismo resultado |
| Tiempo de lectura de los 20 archivos | 2.5 s |
| Memoria | 98 MB de heap con todas las celdas guardadas como texto, sobre un máximo de 123 MB |

- **Un dato para el diseño:** con 512 MB de contenedor, la JVM toma por defecto un heap máximo de 123 MB, la cuarta parte. Los datos caben, pero con poco margen; el simulador fija su heap de forma explícita (sección 9.8).
- **De dónde salió cada dato.** La forma de construir el formato y recorrer los registros, de la documentación de Commons CSV (Context7); el resto, de la prueba.
- **Lo que no cubre:** la estructura de datos real del simulador, que ocupará menos que guardar todo como texto, y la arquitectura `arm64`.

#### Medición de memoria con todo el stack

Es la primera vez que todas las piezas corren a la vez. Entorno: las imágenes de las validaciones anteriores en un solo Compose, 13 servicios con los límites de la sección 39: PostgreSQL 19, `metadata-db` con las bases de Airflow y Superset, RustFS, el catálogo REST, Flink (JobManager y TaskManager), Spark (master y worker), Airflow con el gestor de Flask AppBuilder (`airflow-apiserver`, `airflow-scheduler` y `airflow-dag-processor`), Superset con cuatro workers y la sonda del simulador de la validación 11. La memoria de cada contenedor se muestreó cada 5 segundos durante unos 12 minutos.

Carga aplicada, por fases: reposo; carga de las 438,925 filas y snapshot inicial de Flink; una corrida de un DAG con tres tareas `SparkSubmitOperator` (el prototipo de `bronze_to_silver` para `dim_movie`, dos productos Gold de prueba y el mantenimiento de las 20 tablas Bronze) con el simulador haciendo un UPDATE por segundo y sondeando Bronze; y la misma corrida con, además, ocho clientes consultando Superset por su API.

| Fase | Memoria total a la vez, máximo |
|---|---:|
| Reposo, con todo arrancado | 3.4 GB |
| Carga inicial y snapshot de Flink | 4.5 GB |
| DAG con el simulador en marcha | 7.4 GB |
| DAG, simulador y ocho clientes de Superset | **7.9 GB** |

| Comprobación | Resultado |
|---|---|
| Arranque de los 13 servicios juntos | 53 s hasta tenerlos sanos |
| Contenedores detenidos por memoria o reiniciados | Ninguno |
| Servicio más cerca de su límite | `airflow-scheduler`: 1.41 GB con un límite de 1.5 GB en la prueba; el diseño pasa a darle 2 GB |
| Resto de servicios | Entre el 11 % y el 72 % de su límite; el detalle está en la sección 39 del diseño |
| Corrida del DAG | Correcta: 132 s sola y 208 s con la carga de Superset a la vez |
| Superset | 4,010 de 4,013 consultas correctas; mediana de 275 ms y percentil 95 de 365 ms con ocho clientes |
| Flink durante toda la prueba | Job en `RUNNING` |
| Simulador | Siguió detectando sus cambios en Bronze durante las corridas del DAG |

Dos hallazgos ajenos a la memoria:

- **`logical_date` no existe en una corrida manual de Airflow 3.** La primera corrida falló al renderizar la plantilla que pasaba esa fecha al job. Con `dag_run.run_after` funciona (decisión 36).
- **Tres consultas de Superset fallaron** con un error interno del motor (`'NoneType' object has no attribute 'push'`), un 0.07 %. Coincidieron con el DAG reemplazando las tablas Gold, pero el mismo error ya apareció una vez en la validación 7 sin ninguna recarga, así que no se puede atribuir a ella. La causa no se investigó, y la lectura durante una recarga sigue sin probarse (sección 32).

- **Lo que no cubre:** los jobs reales, que construyen 14 dimensiones, 2 hechos y 6 bridges en lugar de una dimensión; el simulador real, que además guarda los CSV en memoria (unos 100 MB más); dashboards de Superset abiertos en un navegador; una ejecución de horas; y un host con solo 16 GB, porque la máquina de la prueba tiene 32 GB. La actividad F11-09 del plan repitió la medición con el laboratorio construido: entre 4.71 y 7.41 GiB durante una corrida completa del DAG.

#### Validación 10: consola Lanterna con `docker compose attach`

Entorno: una sonda Java con Lanterna 3.1.5 que dibuja las cinco zonas de la sección 9.3 con datos simulados y responde a las teclas. Se compiló con `maven:3.10.0-eclipse-temurin-25` y corre en `eclipse-temurin:25.0.5.1_2-jre` con el usuario `simulator`, en un servicio con `tty: true` y `stdin_open: true`. Se manejó desde dos terminales reales: `tmux` en Ubuntu (WSL2), que permite enviar teclas y capturar la pantalla, y una terminal PowerShell de Windows.

| Comprobación | Resultado |
|---|---|
| Compilación con Maven 3.10.0 y Java 25 | Correcta, sin configuración especial |
| Lo que Lanterna necesita en la imagen de ejecución | Está: `stty` y el módulo `jdk.unsupported`. Crea un `UnixTerminal` en UTF-8 |
| Arranque sin nadie conectado | Modo de líneas. Lanterna tarda unos 5 s en inicializar y supone 80×24 |
| El mismo programa sin TTY | Modo de líneas, sin intentar dibujar |
| `docker compose attach` y una tecla | La interfaz se abre con las cinco zonas, los caracteres de caja, los símbolos (`▶ █ ░ … ✓ ▸`) y los colores |
| Teclas: espacio, `+`, flechas, `R`, `Q` | Llegan todas y la pantalla responde |
| Cambio de tamaño de la ventana (110×32 → 130×40 → 60×14) | Detectado por la señal de tamaño; la pantalla se redibuja, y por debajo del mínimo muestra un aviso |
| `Ctrl-C` con el comportamiento por defecto de Lanterna | **Detiene el proceso y el contenedor** (código de salida 1) |
| `Ctrl-C` con `CtrlCBehaviour.TRAP` | Llega como una tecla más; el contenedor sigue en marcha |
| Desconexión con `Ctrl-P`, `Ctrl-Q` | El contenedor sigue en marcha. Si la interfaz estaba abierta, la terminal local queda con restos de la pantalla |
| Segunda conexión con la interfaz abierta y refresco incremental | **La pantalla aparece a medias:** solo las celdas que cambian. `R` la repinta |
| Segunda conexión con refresco completo cada 2 s | Pantalla completa sin pulsar nada |
| `Q` | Cierra la interfaz y vuelve al modo de líneas; el contenedor sigue en marcha |
| Terminal PowerShell de Windows | Modo de líneas legible; un `Ctrl-C` enviado desde ella llega al programa y abre la interfaz, que se dibuja completa a 120×30 |
| Cerrar la terminal de Windows con la interfaz abierta | El contenedor sigue en marcha |
| `docker logs` con la interfaz abierta | Acumula las secuencias de dibujo: unos 66 KB en un minuto |
| Memoria de la sonda | 120 MiB |

Ajustes que deja en el diseño (secciones 9.4 y 9.8, decisión 32): la interfaz se abre con una tecla y no al conectarse; `Ctrl-C` se atrapa; la pantalla se repinta completa cada 2 segundos; y el log del servicio se limita en el Compose.

- **De dónde salió cada dato.** El uso de `DefaultTerminalFactory`, `TerminalScreen`, `doResizeIfNecessary` y `pollInput`, de la documentación de Lanterna (Context7). `CtrlCBehaviour.TRAP` y todo el comportamiento con Docker, de la prueba.
- **Lo que no cubre:** teclas pulsadas por una persona en un teclado de Windows (desde Windows solo se envió `Ctrl-C`; el resto de teclas se probó desde Linux); Windows Terminal y `cmd.exe` como aplicaciones, porque la terminal de Windows usada fue la del panel de la aplicación de escritorio de Claude; los diálogos de pesos y de operación manual, que piden texto; el parpadeo que pueda percibirse con el refresco completo; y la arquitectura `arm64`.

#### Validación 11: DuckDB JDBC lee Bronze desde Java 25

La ejecutó un agente con el modelo Opus 5.5; sus cifras se contrastaron después con los registros de las pruebas, y la imagen se volvió a ejecutar de forma independiente (carga sin red, permisos y sistema de archivos de solo lectura).

Entorno: el de la validación de volumen (PostgreSQL 19, Flink CDC, RustFS y el catálogo REST, con las 20 tablas y el dataset completo), en una red de Compose sin salida a Internet, más una sonda Java 25 con `org.duckdb:duckdb_jdbc:1.5.6.0`, compilada con Maven 3.10.0 y ejecutada en `eclipse-temurin:25.0.5.1_2-jre` con el usuario `simulator` y 512 MB.

| Comprobación | Resultado |
|---|---|
| Artefacto | Existe en Maven Central. El JAR sin clasificador pesa 85 MB y lleva las librerías de cuatro plataformas; hay JAR por plataforma de 21 MB |
| Extensiones en el build | `httpfs`, `iceberg` y `avro` instaladas con un `INSTALL` desde el propio driver, en `/opt/duckdb_extensions/v1.5.6/linux_amd64/`, propiedad de root y de solo lectura para `simulator`. Cargan sin red |
| Directorios con escritura | Solo `/tmp`, donde el driver extrae su librería nativa de 60 MB. Con el sistema de archivos de solo lectura hace falta un tmpfs con `exec`; con `noexec` falla al cargarla |
| Adjuntar y leer | El SQL de la sección 34, sin las vistas de Gold, funciona tal cual. JDBC ve `cdc_op_type` como `VARCHAR` y `cdc_op_ts` como `BIGINT` |
| Seguimiento de INSERT, UPDATE, DELETE y reinserción | Los 12 cambios de tres rondas se detectaron. Del commit a verlo en Bronze: entre 21.5 y 31.3 s, mediana 25.6 s |
| Seguimiento con UPDATE continuos (299 en 5 minutos) | 299 de 299 detectados; retraso entre 1.2 y 35.2 s, mediana 18.8 s |
| Instante de referencia redondeado en lugar de truncado | **2 de 298 transacciones no se detectan nunca.** `cdc_op_ts` coincide con el milisegundo de inicio de la transacción en un 29 % de los casos |
| Frescura de una conexión de larga vida | Ve cada cambio a la vez que una conexión nueva (diferencia mediana de 29 ms). Cada consulta hace una petición al catálogo y no relee archivos si no hay snapshot nuevo |
| `MAX_TABLE_STALENESS '2 minutes'` | Ninguna petición al catálogo, pero el cambio se ve a los 120 s en lugar de a los 8 s |
| Conexión adjuntada antes de que exista `bronze` | **No llega a verlo:** siguió fallando 150 s después de que Flink lo creara. Una conexión nueva lee bien |
| Inicializar una conexión | 42 ms de mediana; la primera del proceso, unos 430 ms |
| Consulta de seguimiento recién hecho el snapshot | Unos 10 ms, sea una película o un lote de 200. La tabla completa, 11 ms |
| Consulta de seguimiento tras unos 620 cambios sin compactar | Entre 30 y 50 ms; tras unos 900, entre 60 y 80 ms |
| Valores por defecto de DuckDB en el contenedor | 32 hilos y 410 MB de límite de memoria, que con el heap de Java supera los 512 MB |
| Con `threads=2` y `memory_limit=128MB` | Tiempos casi iguales; unos 150 MB de memoria residente y 17 hilos en lugar de 47 |
| Concurrencia | Un ejecutor de un hilo dueño de la conexión: 20 de 20 consultas correctas, sin bloquear al hilo que dibuja |
| Java 25 | Sin `--enable-native-access=ALL-UNNAMED` avisa en cada arranque de que la carga nativa se bloqueará en una versión futura; con la opción, arranque limpio |
| Tabla ausente | Error inmediato (1 ms) y claro, sin colgar el hilo |
| Solo lectura | Con el seguimiento parado y sin cambios en PostgreSQL, el bucket y el catálogo quedaron idénticos; una consulta hace un único `GET` al catálogo |

Decisiones que deja (33 y 34): el UPDATE de relaciones actualiza `updated_at` de la película; el instante de referencia se toma con `floor`; conexión de larga vida con un hilo dueño y límites de hilos y memoria; sondeo cada 5 s y aviso de demora a los 120 s.

- **De dónde salió cada dato.** La sintaxis del `ATTACH`, la caché de archivos y los ajustes `threads` y `memory_limit`, de la documentación de DuckDB (Context7). La opción `MAX_TABLE_STALENESS` y el uso del cliente Java, de la documentación en línea de DuckDB 1.5. El artefacto, de Maven Central. Todas las cifras, de la prueba.
- **Lo que no cubre:** el simulador con el catálogo o RustFS caídos, que se descartó por decisión, porque el laboratorio corre en un entorno local controlado; `ATTACH … READ_ONLY`; una tabla Bronze borrada y recreada con la conexión abierta, que es el caso de la reconstrucción de Bronze; una prueba de horas (la más larga duró 10 minutos); y la arquitectura `arm64`.
- **Un resultado sin explicar del todo:** en la primera prueba larga, con el instante redondeado, quedaron 11 de 597 UPDATE sin detectar y no se registró cuáles. La prueba dedicada reprodujo el mismo efecto del redondeo, pero para esa corrida no está demostrado.

#### Validación 12: inicio de sesión del administrador de Airflow

Entorno: `apache/airflow:3.4.0-python3.12` sin modificar, con `metadata-db` en `postgres:19.0`, un `airflow-init` que migra la base y crea el administrador, y `airflow-apiserver` publicado en `127.0.0.1`. Se ejecutó dos veces, una por gestor de autenticación, con el mismo usuario y la misma contraseña de prueba.

| Comprobación | Gestor simple | Gestor de Flask AppBuilder |
|---|---|---|
| Cómo crea `airflow-init` al administrador | Usuario en `AIRFLOW__CORE__SIMPLE_AUTH_MANAGER_USERS`; contraseña en un archivo JSON indicado por `AIRFLOW__CORE__SIMPLE_AUTH_MANAGER_PASSWORDS_FILE` | `airflow users create --role Admin` |
| Dónde queda la contraseña | En texto plano, en ese archivo. Tiene que estar en un volumen compartido con `airflow-apiserver` y pertenecer al usuario de Airflow | Cifrada (`scrypt`) en la tabla `ab_user` de `metadata-db` |
| Piezas adicionales | Un volumen y un paso que ajuste su propiedad | Ninguna: el proveedor `apache-airflow-providers-fab` 3.10.2 ya viene en la imagen |
| Inicio de sesión en la interfaz web, desde un navegador | Correcto; llega al panel de control | Correcto; llega al panel de control, que además muestra el menú «Seguridad» |
| `POST /auth/token` con la contraseña correcta | 201, con token | 201, con token |
| `POST /auth/token` con una contraseña errónea | 401 | 401 |
| API sin token y con token | 401 y 200 | 401 y 200 |
| Un recurso solo para administradores (`/api/v2/connections`) | 200 | 200 |
| Segunda ejecución de `airflow-init` | Reescribe el archivo; sin error | Hace falta comprobar antes si el usuario existe; con esa comprobación, sin error |
| Inicio de sesión tras reiniciar `airflow-apiserver` | Correcto | Correcto |
| La contraseña aparece en los logs | No | No |
| Memoria de `airflow-apiserver` en reposo | 229 MiB | 243 MiB |
| Avisos al arrancar | Advierte de que guarda contraseñas en texto plano y de que el despliegue «parece de producción» | Ninguno relacionado |

Los dos funcionan. Se elige el de Flask AppBuilder (decisión 30) porque no deja la contraseña en claro ni exige un volumen compartido, y porque es el mismo mecanismo que usa Superset.

- **De dónde salió cada dato.** Las opciones de configuración de ambos gestores y el comando `airflow users create`, de la documentación de Airflow y de su proveedor FAB (Context7). Todo lo demás, de la prueba.
- **Lo que no cubre:** el resto de servicios de Airflow con el gestor de Flask AppBuilder activo (`scheduler` y `dag-processor`), la ejecución de un DAG desde la interfaz, y los roles distintos de administrador.

## 3. Registro de cambios

### Revisión 7, 2026-11-23: implementación

Recoge lo que concretó o corrigió la implementación, de la fase F5 a la F12, y las decisiones 66 a 75.

| Tema | Antes | Ahora | Sección del diseño |
|---|---|---|---|
| Limpieza de estructura (2026-12-24) | Existían directorios vacíos sin uso (`iceberg/config/`, `airflow/config/`, `airflow/plugins/`), `.gitkeep` sobrantes en `lab-design/` y `raw_data/`, y `.ruff_cache/` no figuraba en `.gitignore` | Retirados los tres directorios vacíos (y los dos montajes de Airflow en el Compose), eliminados los dos `.gitkeep` redundantes y añadido `.ruff_cache/` a `.gitignore` | 7, 39 |
| Actualización de parches del stack (2026-12-24) | Flink 2.2.1, Airflow 3.4.0, proveedor Spark 6.3.4, RustFS 1.0.6, PostgreSQL JDBC 42.7.14, Maven 3.10.0, `debian:trixie-20261104-slim` y `uv` 0.13.9 | Se aplican los ocho parches (sin saltos menores): Flink 2.2.2, Airflow 3.4.1, proveedor Spark 6.3.5, RustFS 1.0.7, PostgreSQL JDBC 42.7.15, Maven 3.10.3, `debian:trixie-20261218-slim` y `uv` 0.13.17. Comprobado extremo a extremo: cinco imágenes reconstruidas (71 pruebas unitarias del simulador en verde), arranque completo con reanudación desde checkpoint de Flink, corrida completa del DAG `elastiflix_medallion` en `success` (4 min 30 s), y lectura de Gold desde la CLI de DuckDB y el hook de Superset | 3, 4, 9.8, 15, 18, 34 |
| Zona horaria | El diseño no decía en qué zona trabaja el laboratorio. Flink y Spark fijaban UTC y el resto lo tomaba por omisión | Queda escrito que todo trabaja en UTC y qué ve quien lo usa (decisión 75). No cambia el Compose ni el código | 5, 39 |
| Pruebas en un segundo equipo, con Linux | Solo probado en Windows; sin medir la memoria con el dataset completo, sin detener en mitad de una corrida y sin provocar el riesgo R8 | Todo comprobado en Ubuntu 24.04. Funciona siguiendo el README, con dos correcciones: la vuelta a cero necesita en Linux una variante en contenedor, y tres jobs dejaban volúmenes anónimos, lo que se evita con `tmpfs`. Tres datos nuevos: `airflow-scheduler` pedía más de sus 2 GiB con el dataset completo, y su límite sube a 3 (decisión 74); reconstruir Bronze con el DAG activo vacía Silver y Gold, y se repara con `rollback_to_timestamp`; y parar en mitad de una corrida no deja nada a medias | 2.2, 18, 38, 39, 44, 45.2 |
| Revisión de coherencia tras la implementación | Sin revisar el conjunto desde la segunda revisión | Un revisor independiente contrastó toda la documentación y los diez diagramas con el código: 35 hallazgos, uno grave, todos corregidos. El grave: si falla `validate_gold`, Superset no muestra la carga anterior, sino la nueva, que no es fiable. Además se documentan las 71 pruebas unitarias del simulador, se corrige una flecha del diagrama de linaje y se separa lo que se puede repetir con el repositorio de lo que no | 7, 9.8, 15, 18, 19, 32, 34, 35, 39, 42, 44 |
| Prueba desde un clon limpio, fase F12 | El criterio de éxito solo se había comprobado sobre el directorio de desarrollo | Comprobado desde un clon en otra carpeta, siguiendo solo el README: construcción sin caché en 2 min 37 s, arranque en 102 s y tres cambios seguidos hasta Superset. Una corrección: `docker compose up -d --build` construye cinco imágenes, no seis; la de la línea de comandos de DuckDB se construye al usarla | 39, 44 |
| Dudas de la implementación, fase F12 | Siete dudas abiertas en la sección 6 del plan | Cerradas por la persona responsable con las decisiones 68 a 73: se mantienen las vistas, se retira `rustfs/data/`, Flink sigue sin reinicio automático, y se aceptan las columnas de Gold, la regla RF-13 y la ausencia de pruebas versionadas. El fallo intermitente de `initdb` deja de seguirse como defecto y queda en el riesgo R10 | 7, 9.5, 14, 15, 18, 33, 34, 35, 39 |
| Cierre de la implementación, fase F12 | La sección 3.2 listaba diez imágenes base y la 42 no tenía guía | Once imágenes base: la línea de comandos de DuckDB termina en `debian:trixie-20261104-slim`, publicada también para `arm64`. La sección 42 gana la guía de la demostración, con sus comandos probados, y el diseño una nota que dice que ya está implementado | 1, 3.2, 7, 42 |
| Prueba de extremo a extremo, fase F11 | Vuelta a cero, arranque completo y criterio de éxito sin comprobar con el laboratorio construido | Comprobados: la vuelta a cero, el arranque completo en 97 s, repetir el comando sin duplicar nada, detener y volver a levantar, y un INSERT, un UPDATE y un DELETE seguidos hasta Superset. Dos correcciones: `flink-jobmanager` declara la dependencia de `postgresql` que dibuja el diagrama, y el mantenimiento nombra las tablas con el catálogo delante para no llenar el log de avisos. Memoria medida: 7.4 GiB de máximo; `airflow-dag-processor` llega al 92 % de su límite | 38, 39, 40, 42, 44 |
| Implementación de la fase F10 | Diseño sin concretar en estos puntos, guía de Superset sin ejecutar y dos datos que la ejecución real corrige | Imagen y servicio de la línea de comandos de DuckDB, que no puede basarse en la imagen oficial porque no trae shell; imagen, configuración y servicios de Superset. La guía de la sección 35 se siguió en un navegador y se corrigió: el esquema de las vistas se llama `memory.main`, no `main`. Se corrigen dos datos: el hook ya está comprobado con Gold vacío y con Gold cargado, y `superset-init` tolera repetirse. Un dataset físico sobre `lake.gold` sí funciona, al contrario que en la validación 7; las vistas se mantienen y la duda queda en el plan | 34, 35, 45.2 |
| Implementación de la fase F9 | Diseño sin concretar en estos puntos, y tres datos que la ejecución real corrige | Imagen y servicios de Airflow; el DAG, con una tarea más, `mark_run_failed`, que deja en error la corrida cuando alguna tarea falla; los tres jobs de validación y el de mantenimiento. Se corrigen tres datos: `expire_snapshots` necesita `older_than`; la compactación sí puede cruzarse con un commit de Flink, y se reintenta; y los datos de RustFS pasan a un volumen con nombre (decisión 67). El catálogo Iceberg usa una sola conexión a SQLite. Se documenta la evaluación de SeaweedFS como sustituto | 7, 15, 16, 18, 38, 39, 45.2 |
| Implementación de la fase F8 | El diseño solo nombraba los siete productos de Gold | Se definen las columnas de cada producto, sus reglas comunes (dinero ausente, ROI de un grupo, cifras repartidas por peso) y qué es una película viva. `silver_to_gold.py` concreta su escritura: crea la tabla la primera vez y después sobrescribe todas sus filas en un snapshot. `has_homepage` de Gold sale de la versión vigente de `dim_movie` | 19, 32, 33 |
| Implementación de la fase F7 | Diseño sin concretar en estos puntos | Imagen de Spark con `uv` 0.13.9 y Python 3.12.16; `spark-defaults.conf` y `log4j2.properties` en `pyspark/conf/`; `spark-master` y `spark-worker` con su memoria de proceso y lo que el worker ofrece; `bronze_to_silver.py` concreta sus argumentos, sus códigos de salida, la lectura de Bronze por snapshot, el contenido de `record_hash` y la identidad de las filas de bridge. `pyspark/reference/` se monta también en Airflow. Se documenta que RustFS se degrada a los 60 minutos de arrancar y que el job no sobrevive a la pérdida del ejecutor | 7, 15, 18, 19, 39 |
| Implementación de la fase F6 | Diseño sin concretar en estos puntos, y dos datos que la ejecución real corrige | El simulador concreta el contenido de cada UPDATE, los escalones de velocidad, el formato del log y los códigos `SIM-0xx`. Se corrigen dos datos: el retraso hasta Bronze medido es de 11 a 50 s, no de 1 a 35; y las tablas de Bronze no existen en el instante en que el pipeline pasa a `RUNNING`, sino unos 15 s después. Se documenta cómo usar la carga de desarrollo con el simulador en el Compose y cómo reconstruir la imagen de un solo servicio | 9.3, 9.5, 9.8, 14, 39, 40 |
| Implementación de la fase F5 | Diseño sin concretar en estos puntos | Configuración de Flink en `flink/config/flink-properties.conf`, aplicada al construir la imagen; scripts `submit-pipeline.sh` y `drop-bronze-tables.sh` en `flink/jobs/`; descargas con suma comprobada; healthchecks de Flink. La carga de desarrollo pasa a una transacción por archivo. Se documenta una limitación de DuckDB 1.5.6 con `UNION ALL` sobre tablas con borrados | 7, 14, 34, 38, 39, 40 |

### Revisión 6, 2026-11-22

| Tema | Antes | Ahora | Sección del diseño |
|---|---|---|---|
| Implementación de la fase F3 | Diseño sin concretar en estos puntos | DDL en nueve archivos numerados; cuentas creadas sin contraseña y un script aparte que se la pone desde variables de entorno; comprobación final de la identidad de réplica; healthcheck de PostgreSQL por TCP; carga de desarrollo en una sola transacción, que se niega si ya hay datos; las rutas de imagen empiezan por `/` | 7, 10, 12.2, 39, 40, 45.5 |
| Implementación de la fase F2 | Diseño sin concretar en estos puntos | Puertos en el campo de extensión `x-host-ports`; `volumes-init` con la imagen de RustFS; script de inicialización de `metadata-db`; aviso sobre `docker compose up --wait` con jobs one-shot | 7, 39, 40, 45.2, 45.3 |
| Secretos en `.env.example` | La definición de terminado del plan prohibía cualquier clave versionada, en contra de §45.5 | Excepción explícita para `.env.example`, con valores de laboratorio (decisión 66) | 45.5 |
| Datos de desarrollo y vuelta a cero | Sin definir; `postgresql/scripts/` sin uso | `load_dev_data.sql` carga el dataset a mano para desarrollar; procedimiento de vuelta a cero | 7, 39 |
| Programación del DAG | A mano y, opcionalmente, cada 10 minutos | Cada 10 minutos, activo desde que se crea; también a mano | 18 |
| Reinicio de los servicios | Sin definir | Sin reinicio automático; se repite `docker compose up -d` | 39, 40 |
| Arranque del simulador sobre una base con datos | Sin definir | Continúa con la primera película pendiente (RF-13) | 9.1, 9.5 |
| `dim_enrichment_code` | Columnas sin regla de derivación | Reglas fijas; columnas nuevas `qualifier` y `quality_status` | 29 |
| Tipo de UPDATE, renombrado y reinserción | «Alterna» cuatro clases; sufijo y reinserción sin regla | Tipo elegido con la semilla; sufijo `(rev N)` que no se acumula; reinserción automática solo sin películas pendientes | 9.5 |
| Snapshot de un borrado detectado por ausencia | Sin fecha definida | Timestamp lógico de la corrida | 27, 31, 38 |
| Tecla `Q` del simulador | Preguntaba si detener el simulador | Solo cierra la interfaz | 9.3 |
| Segunda revisión de coherencia | — | Se corrigieron 23 hallazgos sin decisión pendiente: alcance de Airflow, reanudación del pipeline, expiración de snapshots en las tres capas, slot de replicación invalidado, `iceberg-init`, heap del simulador y referencias menores. Los ocho puntos que quedaban se decidieron después: son las decisiones 57 a 65 | Varias |
| Superset | `superset-init` registraba la base e importaba los dashboards al arrancar | Se entrega vacío: quien usa el laboratorio conecta la base y crea sus gráficos con la guía de la sección 35. Vistas solo para las tablas Gold existentes | 18, 34, 35 |
| SQL de DuckDB | Un archivo con las vistas de Gold | `attach_lakehouse.sql` y `gold_views.sql`, montados en solo lectura | 7, 34 |
| `record_hash` | Sobre las claves foráneas del hecho | Sobre las claves de negocio | 27 |
| Tipos de UPDATE del simulador | Tres; el de relaciones incluía el reparto según la sección 31 | Cuatro, con el de catálogo; relaciones solo con géneros y keywords | 9.5, 31 |
| Tareas del DAG | `validate_bronze` exigía actividad reciente; el mantenimiento solo si todo validaba | Tablas y job de Flink; mantenimiento siempre al final | 18 |
| Productos Gold y columnas de Silver | «Candidatos» y «propuestos» | Definitivos | 22 a 29, 33 |
| Revisión de coherencia de la documentación | — | Se corrigieron restos de revisiones anteriores, huecos entre validaciones y diseño, y trabajo sin actividad en el plan. Los nueve puntos que pedían una decisión se cerraron como decisiones 48 a 56 | Varias |
| Contraseña del pipeline CDC | Escrita en el YAML de ejemplo | Marcador `${ELASTIFLIX_CDC_PASSWORD}`; `flink-cdc-submit` genera la copia con el valor | 14 |
| `flink-cdc-submit` | Terminaba al enviar el pipeline | Espera a que el job esté en `RUNNING` | 14, 40 |
| Tombstone sin versión previa en Silver | Sin regla | No crea versión ni snapshot | 31 |
| `is_lead_cast` | Columna sin regla | Se retira hasta que haya un requisito | 28 |
| Particionamiento de `fact_movie_snapshot` | «Se evaluará» | Sin partición | 37 |
| `quality_status` en las dimensiones de referencia | Solo en países e idiomas hablados, aunque la regla de `unmapped` vale para los seis archivos de referencia | También en `dim_original_language`, `dim_status`, `dim_rating` y `dim_enrichment_field` | 24, 29 |
| Valores por defecto del simulador | Sin definir | Intervalo 250 ms, pesos 70/25/5, semilla 42, modo continuo | 9.6 |
| Dataset | Primera versión: formato correcto, datos degenerados | Versión regenerada, validada y definitiva | 8 |
| Saltos de línea en las celdas | El diseño los atribuía a `plot` y a `overview` | Solo `plot` los lleva | 8.3 |
| `effective_from` | `cdc_op_ts` primero, `updated_at` después; marcada como regla por revisar | `updated_at` en las filas vivas; `cdc_op_ts` en los DELETE y en las tablas sin `updated_at` | 21 |
| Pérdida de checkpoints | Hacía falta reconciliar, sin forma elegida | Bronze se reconstruye; `flink-cdc-submit` se detiene si no hay checkpoint y Bronze ya tiene tablas; Silver cierra las claves ausentes. Comprobado | 14, 19, 31, 38 |
| Diagramas de arquitectura y de orden de arranque | Sin la consulta del simulador a Bronze ni el job `volumes-init` | Los incluyen | 4, 40 |
| Clave de RustFS | Una sola, con la de solo lectura como deseable sin comprobar | Una sola, por decisión | 45.3 |
| Seguimiento aguas abajo | Regla sin detalle: «`cdc_op_ts` igual o posterior», sondeo «cada pocos segundos» | Instante de referencia truncado, sondeo cada 5 s, aviso de demora a los 120 s y conexión DuckDB de larga vida con límites | 9.3, 9.6, 9.8, 34 |
| UPDATE de relaciones | No tocaba la tabla `movie` | Actualiza también `updated_at` de la película | 9.5, 31 |
| Valores marcados como propuesta | Checkpoint de 30 s, 5 snapshots conservados y ruta canónica de colección, sin confirmar | Definitivos | 14, 23, 38 |
| Arquitecturas | «amd64 o ARM64» | Un solo equipo `amd64`; nota para Mac con Apple Silicon y Linux nativo | 2.2 |
| Presupuesto de memoria | Reparto orientativo, sin medir; Airflow con 3 GB sin repartir | Máximos medidos por servicio; Airflow repartido en 0.5, 2 y 0.5 GB | 39 |
| Timestamp de la corrida de Airflow | «Timestamp lógico», sin concretar | `dag_run.run_after` | 21 |
| Memoria del simulador | Sin indicación sobre el heap | La JVM fija su heap de forma explícita | 9.8 |
| Interfaz del simulador | Se abría al conectarse con `docker compose attach`; sin TTY no dibujaba | Arranca en modo de líneas y se abre con una tecla; atrapa `Ctrl-C`; refresco completo cada 2 s; log del servicio limitado | 9.1, 9.4, 9.8 |
| Autenticación de Airflow | Mecanismo por validar | Gestor de Flask AppBuilder; el administrador se crea con `airflow users create` | 18, 45.4 |
| Leyenda del diagrama de linaje | «Carga batch PySpark» para todas las flechas grises | «Movimiento de datos» | 6 |
| Dibujos en texto | Diagrama Mermaid en el plan, boceto de la consola con caracteres y flujos escritos con flechas | Diagramas Archify; las dos listas de correspondencia pasan a tablas | 9.3, 14, 24, 35, 36, 44 |

### Revisión 5, 2026-11-22

| Tema | Antes | Ahora | Sección del diseño |
|---|---|---|---|
| Simulador | Aplicación de consola que solo informa por texto | Interfaz de consola enriquecida: actividad en vivo, control en caliente, operaciones a mano y seguimiento del cambio hasta Bronze. Requisitos numerados | 9 |
| Simulador | Sin relación con el lakehouse | Consulta Bronze en solo lectura con DuckDB embebido, para el seguimiento | 9.3, 9.8 |
| Stack | Tabla con el rol de cada componente | Añade el propósito de cada componente en el laboratorio; entran Lanterna y DuckDB JDBC | 3 |
| Cuentas | Roles de PostgreSQL mencionados en la sección 10; el resto sin definir | Inventario completo: usuarios de los contenedores, cuentas técnicas, cuentas de acceso y variables de `.env` | 45 |
| Job de permisos | Mencionado sin nombre en dos secciones y ausente de la lista de jobs | `volumes-init`, con los directorios y usuarios que ajusta | 39, 45.2 |
| Documentación | Decisiones, validaciones y registro de cambios dentro del diseño (secciones 43, 46 y 47) | En este documento. El diseño conserva una sección 46 que enlaza aquí | 46 |
| Numeración | «Trabajo siguiente» era la sección 44 y «Criterio de éxito» la 45 | Pasan a ser la 43 y la 44 | 43, 44 |
| Validaciones | Nueve validaciones previas | Se añaden las validaciones 10 (consola Lanterna), 11 (DuckDB JDBC desde Java 25) y 12 (inicio de sesión en Airflow) | 9.8, 45.4 |

### Revisión 4, 2026-11-22

El dataset de entrada pasa de un único `raw_data/elastiflix.csv`, con una fila por película y JSON dentro de las celdas, a **un CSV por tabla**.

| Tema | Antes | Ahora | Sección |
|---|---|---|---|
| Dataset | Un CSV derivado del índice original, sin especificar | 20 CSV, uno por tabla, con datos sintéticos que reproducen el perfil del índice original | 8 |
| Contenido de `raw_data/` | `elastiflix.csv` | Los 20 CSV, el script que los genera y su README | 7, 8.1 |
| Simulador | Lee una fila por película, deserializa JSON y resuelve entidades por nombre | Lee archivos ya normalizados; inserta cada fila con la clave del archivo; alta perezosa de catálogos y entidades | 9 |
| Nombres repetidos y conflictos de keyword | Los arbitraba el simulador | Llegan resueltos en el dataset | 8.6, 9, 12 |
| Claves de `genre`, `person`, `production_company`, `production_country`, `spoken_language` | `GENERATED ALWAYS AS IDENTITY` | `bigint` asignado por el dataset, consecutivo desde 1 | 8.4, 12 |
| `NOT NULL` de `movie` | Sujetos a perfilar el CSV | Confirmados por el perfilado del índice original | 12.2 |
| Diagramas de arquitectura y de linaje | Nodo `elastiflix.csv` | Nodo `raw_data/*.csv` | 4, 6 |

### Revisión 3, 2026-11-22

Segunda pasada de versiones con dos criterios: usar la versión estable más reciente que el resto del stack admita, y que toda imagen base exista en Docker Hub.

| Antes | Ahora | Motivo |
|---|---|---|
| Iceberg 1.10.1 en Flink | 1.10.2 | Último parche de la línea contra la que compila Flink CDC 3.7.0 |
| `eclipse-temurin:25-jre` | `eclipse-temurin:25.0.5.1_2-jre` | Etiqueta exacta en lugar de una móvil |
| `apache/airflow:3.4.0` (Python 3.13) | `apache/airflow:3.4.0-python3.12` | Misma versión menor de Python que los ejecutores de Spark |
| `apache/superset:6.1.0` (Python 3.10) | `apache/superset:6.1.0-py312` | Python 3.10 ya no tiene soporte |
| Imagen de Spark con el Python 3.10 de su base | Python 3.12 instalado en `pyspark/Dockerfile` | PySpark exige la misma versión menor en driver y ejecutores |
| Contenedor `duckdb` sin imagen base definida | `duckdb/duckdb:1.5.6` | Imagen oficial en Docker Hub |
| `metadata-db` sin imagen definida | `postgres:19.0` | Misma imagen que la base operacional |
| — | Maven 3.10.0 (`maven:3.10.0-eclipse-temurin-25`), Commons CSV 1.14.1, `pyspark-client` 4.1.4 | Dependencias de build y runtime sin fijar |
| «DuckDB 1.5.6: se conserva la línea acordada» | DuckDB 1.5.6 porque Superset 6.1.0 exige `duckdb<2` | Se sustituye la preferencia por la restricción comprobada |

Se revisaron y **no cambian**, por ser ya la última versión estable o la última compatible: PostgreSQL 19.0, Java 25, Flink 2.2.1, Flink CDC 3.7.0, Spark 4.1.4, Iceberg 1.12.0 en Spark, Airflow 3.4.0, proveedor Spark 6.3.4, DuckDB 1.5.6, `duckdb-engine` 0.17.0, Superset 6.1.0, RustFS 1.0.6, Iceberg REST Catalog 1.10.1 y JDBC 42.7.14. El motivo de cada una está en la sección 3.

Otros cambios de esta revisión:

- Política de versiones ampliada: última estable compatible, sin candidatas, y toda imagen base en Docker Hub para `amd64` y `arm64` (sección 3.1). Tabla de imágenes por servicio (sección 3.2).
- Nombre de proyecto de Compose explícito, sin `container_name` y con puertos del host configurables, para convivir con otros proyectos Docker de la misma máquina (sección 39).
- `.gitattributes` con finales de línea LF (sección 7).
- Dos validaciones nuevas en la Fase 0: Python de Airflow y Spark, y PostgreSQL 19 como base de metadatos (sección 46).

### Revisión 2, 2026-11-22

Cambios respecto a la versión inicial del documento.

#### Versiones

| Antes | Ahora | Motivo |
|---|---|---|
| Spark / PySpark 4.3.0 | 4.1.4 | Iceberg no publica runtime para Spark 4.2 ni 4.3 |
| Iceberg 1.11.0 (Spark) | 1.12.0 | Versión vigente con runtime para Spark 4.1 |
| «Iceberg runtime para Flink 1.10.1» | 1.10.1, artefacto `iceberg-flink-runtime-2.0` | Se precisa el artefacto que usa Flink CDC 3.7.0 |
| DuckDB 1.5.x | 1.5.6 | Versión exacta; 2.0.1 existe y no se adopta |
| RustFS 1.0.x | 1.0.6 | Versión exacta |
| Iceberg REST «compatible» | `apache/iceberg-rest-fixture:1.10.1` | Faltaba definir implementación |
| — | JDBC 42.7.14, `duckdb-engine` 0.17.0, proveedor Spark 6.3.4 | Dependencias de runtime sin fijar |

#### Diseño

| Tema | Cambio | Sección |
|---|---|---|
| Bronze | Añade `cdc_op_type` y `cdc_op_ts`; los DELETE quedan como tombstones. Se documenta que solo se conserva el último estado por clave | 14, 17 |
| Silver | SCD2 solo en `dim_movie`, `dim_collection` y `dim_keyword`; el resto Tipo 1 | 20, 21, 24, 25 |
| Silver | SCD2 por comparación de estado; se retira «eventos tardíos» | 19, 21 |
| Silver | Bridges y `fact_movie_enrichment` anclados a `movie_id` en lugar de `movie_sk` | 28, 29 |
| Silver | Regla de `effective_from`, generación de surrogate keys y reparación de `SK = 0` | 21, 30 |
| Silver | Datos de referencia en `pyspark/reference/` para atributos sin fuente | 24 |
| Silver | Grain de `fact_movie_snapshot` precisado; casos de relaciones y reinserción | 27, 31 |
| Gold | Recarga completa en cada corrida | 32 |
| DuckDB | Embebido en Superset; el contenedor `duckdb` pasa a ser herramienta opcional | 34, 35 |
| Catálogo | Implementación concreta y persistencia en `iceberg/data/` | 16 |
| Flink CDC | Forma del pipeline, checkpointing obligatorio, semántica at-least-once | 14 |
| PostgreSQL | Roles, publicación, `max_slot_wal_keep_size`; `REPLICA IDENTITY FULL` pasa a ser requisito | 10 |
| Compose | Cinco jobs one-shot, `metadata-db`, servicios de Airflow 3, presupuesto de memoria | 39, 40 |
| Airflow | Tareas de validación definidas y tarea `iceberg_maintenance` | 18, 38 |

#### Modelo relacional

| Antes | Ahora |
|---|---|
| `vote_count > 0` | `vote_count >= 0` |
| Índice único parcial en `poster_path` | Eliminado; se conserva el de `imdb_id` |
| `source_position` en `movie_collection` | Eliminado |
| `source_position` sin `NOT NULL` y con `UNIQUE` solo en dos tablas | `NOT NULL` y `UNIQUE(movie_id, source_position)` en las cinco tablas de relación ordenadas |
| Discrepancias de `keyword` «serán registradas» | Se escriben en el log del simulador |
| `NOT NULL` fijos en `movie` | `original_title`, `plot`, `release_date` y `popularity` quedan sujetos al perfilado del CSV |
| `created_at` / `updated_at` sin nulabilidad | `NOT NULL` con valor por defecto |

#### Documento

- Subsecciones del modelo relacional renumeradas de 9.x a 12.x, y las del modelo Silver de 17.x a 20.x.
- Directorio raíz corregido a `postgresql-19-cdc-duckdb/`; se refleja la ubicación real de este documento en `lab-design/`.
- `.env` deja de versionarse; se versiona `.env.example` y se añade `.gitignore`.
- Montaje de PostgreSQL corregido a `/var/lib/postgresql`.
- Los diagramas Mermaid y ASCII se sustituyen por diagramas generados con Archify en `lab-design/diagrams/`.
