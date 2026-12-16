# EFT ADY1103 | Monitoreo y Observabilidad

**Docente:** Carlos Maureira  
**Alumno:** Miguel Villagra  
**Sección:** 001_D  
**Fecha:** 16 de diciembre de 2026

## Declaración de uso de IA

Durante el desarrollo de este trabajo se utilizó Claude Sonnet 5.5 para consultas generales, elaboración de comentarios en códigos, y formateo del archivo README.md.

- **Prompt:** Considera los archivos adjuntos, valida su estructura e incluye comentarios para explicar los componentes de cada recurso.
- **Prompt:** Elabora una consulta para CloudWatch Insights que extraiga los errores críticos (500) de un log group.
- **Prompt:** Formatea el archivo adjunto en markdown para ser exhibido en un repositorio en GitHub.
- **Prompt:** Revisa la redacción del documento, diagnostica elementos que dificulten la comprensión o lectura.
- **Prompt:** Revisa este diagrama, sugiere mejoras para su legibilidad.

## 1. Introducción

Banco de Santiago es una entidad financiera ficticia que presta servicios a personas y empresas en Chile y opera bajo la supervisión de la Comisión para el Mercado Financiero y del Banco Central. Su proceso crítico es el procesamiento de transferencias electrónicas, que exige alta disponibilidad y tiempos de respuesta bajos porque cada minuto de interrupción se traduce en comisiones no percibidas, costos de liquidez y multas regulatorias. En las evaluaciones anteriores el banco implementó un stack de métricas con Prometheus y Grafana, centralizó sus logs en Amazon CloudWatch y auditó el gasto de su infraestructura en AWS.

A pesar de esos avances, un incidente de severidad 1 dejó fuera de servicio el procesamiento de transferencias durante 45 minutos sin que ninguna alarma lo advirtiera. El post-mortem del incidente solicitó un plan de mejora que integrara el monitoreo de la infraestructura, del negocio y de los costos, con trazabilidad de cada transferencia y un análisis de costo y beneficio frente a las pérdidas registradas.

El objetivo de este trabajo fue diseñar e implementar esa plataforma de observabilidad sobre un simulador del sistema transaccional, de modo que el incidente pudiera detectarse en tiempo real y su impacto quedara cuantificado en términos técnicos y financieros. La solución combinó herramientas de código abierto con servicios gestionados de AWS. Prometheus recolectó las métricas de la aplicación y de la instancia mediante node-exporter, Grafana las presentó en dashboards de infraestructura, negocio y costos, y Amazon CloudWatch recibió los logs a través de su agente, los transformó en métricas con filtros y notificó los incidentes mediante Amazon SNS. El etiquetado de recursos y una alarma de costo completaron la dimensión financiera.

Para comprender el trabajo se utilizan algunos conceptos. Un SLI es el indicador que mide el servicio, por ejemplo la tasa de transferencias exitosas. Un SLO es el valor objetivo de ese indicador, y el presupuesto de error es la cantidad de falla que el SLO tolera en un período. El tiempo medio de detección, o MTTD, mide cuánto tarda el equipo en advertir una falla, y la práctica FinOps reúne a ingeniería y finanzas para decidir el gasto en la nube con datos de consumo.

El repositorio se organiza según la siguiente estructura.

```text
📁 EFT_ADY1103
├── 📝 README.md
├── 🙈 .gitignore
├── 📁 app
│   ├── 🐍 app.py
│   ├── 🐍 load_generator.py
│   └── 📄 requirements.txt
├── 📁 cloudwatch
│   └── ⚙️ amazon-cloudwatch-agent.json
├── 📁 grafana
│   └── 📁 provisioning
│       └── 📁 datasources
│           └── ⚙️ datasources.yml
├── 📁 infraestructura
│   └── 🐳 docker-compose.yml
├── 📁 prometheus
│   ├── ⚙️ prometheus.yml
│   └── 📄 consultas_promql.txt
└── 📁 evidencias
    ├── 📁 alarmas_sns
    │   ├── 🖼️ alarma_config.png
    │   ├── 🖼️ alarma_historial.png
    │   ├── 🖼️ alerta_correo.png
    │   ├── 🖼️ alerta_motor_riesgo_historial.png
    │   └── 🖼️ sns_confirmacion_suscripcion.png
    ├── 📁 cloudwatch
    │   ├── 🖼️ dashboard_unificado.png
    │   ├── 🖼️ log_group.png
    │   ├── 🖼️ log_origen.png
    │   ├── 🖼️ logs_insights.png
    │   ├── 🖼️ metric_filter.png
    │   └── 🖼️ metrica_personalizada.png
    ├── 📁 dashboards_dinamicos
    │   ├── 🎞️ costos_finops.gif
    │   ├── 🎞️ infraestructura.gif
    │   └── 🎞️ negocio.gif
    ├── 📁 diagrama arquitectura
    │   └── 🖼️ eft_monitoreo_arq.png
    ├── 📁 finops
    │   ├── 🖼️ alarma_costo.png
    │   ├── 🖼️ gasto_diario_dev.png
    │   └── 🖼️ gasto_diario_prod.png
    └── 📁 prometheus
        ├── 🖼️ promql_q1_tasa_errores.png
        ├── 🖼️ promql_q2_latencia_p95.png
        ├── 🖼️ promql_q3_saturacion_bd.png
        └── 🖼️ targets_up.png
```

## 2. Planteamiento del problema

El análisis post-mortem describe que, durante un período de alta demanda, los servidores que procesan las transferencias colapsaron, por lo que el servicio se vio interrumpido. Al no existir paneles de monitoreo ni alarmas preventivas, el equipo de TI no detectó el incidente a tiempo y el servicio de transferencias dejó de responder. La caída también inhabilitó el motor de análisis de riesgo, que no pudo calcular el puntaje de fraude, por lo que el banco bloqueó la operación por seguridad. La auditoría posterior registró tres síntomas. La tasa de éxito de las transferencias cayó bajo el 99,9 %, con errores y desconexiones de la red interbancaria. Los montos de las transferencias quedaron en estado pendiente y requirieron conciliación manual. La CPU de los servidores permaneció al 100 % sin que se emitiera ninguna alerta.

El incidente duró 45 minutos con una pérdida de 1.400 USD por minuto, lo que sumó 63.000 USD. Esa cifra incluye las comisiones no percibidas, el costo financiero de la liquidez retenida y las multas de la CMF.

La siguiente tabla resume los acuerdos e indicadores de nivel de servicio que el incidente vulneró.

| Indicador | Objetivo | Comportamiento en el incidente |
| --- | --- | --- |
| Tasa de transferencias exitosas | Igual o mayor a 99,9 % | Bajo 99,9 %, con 0 % durante el SEV-1 simulado |
| Latencia de una transferencia | Menor a 3.000 ms, definido en la EP2 | Entre 3.000 y 8.000 ms en el simulador |
| Presupuesto de error mensual | 43,2 minutos de caída al mes | 45 minutos consumidos en un solo evento, el 104 % |
| Cálculo del puntaje de fraude | Evaluación continua de cada transferencia | Motor de riesgo detenido |

El presupuesto de error se obtiene de 30 días por 1.440 minutos por un 0,1 % de tolerancia, lo que da 43,2 minutos al mes. El problema de fondo fue la ceguera técnica, porque el banco no contaba con métricas que mostraran la saturación, con logs que identificaran las transferencias afectadas ni con alarmas que avisaran al equipo de soporte.

## 3. Objetivos de la observabilidad

El objetivo general fue reducir el tiempo de detección del incidente desde los 45 minutos del post-mortem a menos de un minuto y cuantificar su impacto en tiempo real.

Para lograrlo se plantearon cuatro objetivos específicos. El primero fue medir la salud del servicio en base a la presencia de errores 5xx, latencia y saturación de la base de datos, de modo que el síntoma y la causa del incidente se distinguieran en los dashboards. El segundo fue centralizar los logs de cada transferencia para identificar el cliente, el monto y la hora de cada operación fallida, con trazabilidad desde el registro de origen hasta la alarma. El tercero fue notificar automáticamente al equipo de soporte cuando aparezca la firma del incidente y advertir la detención del motor de riesgo. El cuarto fue controlar el gasto de la plataforma mediante una estrategia de tagging y alarmas de costo, y justificar la inversión en observabilidad frente a las pérdidas del incidente.

## 4. Desarrollo de la solución

La solución se desplegó en una instancia EC2 con Ubuntu en la región us-east-1. En la instancia se ejecutaron el simulador `app.py` y su generador de carga con cinco usuarios virtuales. El siguiente diagrama muestra la arquitectura implementada.

![Arquitectura de observabilidad implementada](evidencias/diagrama%20arquitectura/eft_monitoreo_arq.png)

La arquitectura combinó dos plataformas por una razón práctica. Prometheus y Grafana leen las métricas de la aplicación cada pocos segundos, no tienen costo de licencia y permanecen dentro de la infraestructura del banco. CloudWatch, en cambio, procesa logs, convierte eventos en métricas y entrega notificaciones gestionadas mediante SNS. Grafana consultó ambas fuentes, lo que reunió en una sola vista las métricas de la aplicación, los logs procesados y los costos.

### 4.1 Métricas de Infraestructura

El stack se describió en `docker-compose.yml` con Prometheus, node-exporter y Grafana. Los tres contenedores usaron la red del host, lo que permitió que Prometheus alcanzara la API del simulador y que node-exporter leyera la CPU, la memoria y el disco reales de la instancia y no los del contenedor. Prometheus se configuró con una retención de 7 días o 1 GB, lo que ocurra primero, para proteger el disco de la instancia.

El archivo `prometheus.yml` definió tres trabajos de recolección. El trabajo `app-banco` leyó la API cada 5 segundos, porque durante el SEV-1 la latencia y el pool de conexiones cambian en pocos segundos y un intervalo de 15 segundos habría retrasado la detección. Los trabajos `node-exporter-ec2` y `prometheus` usaron el intervalo de 15 segundos, suficiente para métricas que varían más lento. Cada trabajo agregó etiquetas de servicio y capa para filtrar los paneles. La siguiente captura muestra los tres trabajos en estado UP.

![Targets de Prometheus en estado UP](evidencias/prometheus/targets_up.png)

Además de node-exporter, el CloudWatch Agent publicó el uso de CPU, memoria y disco de la instancia en el namespace `CWAgent`, lo que permitió ver la infraestructura también desde CloudWatch.

Las consultas PromQL se diseñaron para aislar la falla por capas, separando el síntoma que percibe el cliente de su causa. Todas usaron una ventana de un minuto, que con el intervalo de 5 segundos contiene doce muestras, y filtraron los endpoints de transacciones antes de agregar. Las consultas se registraron en `prometheus/consultas_promql.txt`.

La primera consulta calcula el porcentaje de errores 5xx en cada paso del flujo de transferencia.

```promql
100 * sum by (endpoint) (rate(http_requests_total{endpoint=~"/api/.*", status_code=~"5.."}[1m])) / sum by (endpoint) (rate(http_requests_total{endpoint=~"/api/.*"}[1m]))
```

En operación normal la consulta rondó el 20 %, que corresponde a los errores 500 y 501 habituales del servicio, y durante el SEV-1 subió al 100 % en los tres endpoints.

![Tasa de errores 5xx por endpoint](evidencias/prometheus/promql_q1_tasa_errores.png)

La segunda consulta obtiene el percentil 95 de la latencia por endpoint. El percentil 95 muestra el tiempo bajo el cual se resuelve el 95 % de las peticiones, mientras que el promedio ocultaría las peticiones lentas. La agregación conserva la etiqueta `le`, sin la cual no es posible calcular el percentil.

```promql
histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket{endpoint=~"/api/.*"}[1m])))
```

La latencia pasó de 0,65 segundos a cerca de 9,5 segundos durante el SEV-1. El valor supera la latencia máxima registrada en los logs, de 8 segundos, porque el último bucket del histograma abarca de 5 a 10 segundos y Prometheus interpola dentro de ese rango.

![Latencia p95 por endpoint](evidencias/prometheus/promql_q2_latencia_p95.png)

La tercera consulta mide el porcentaje máximo de conexiones ocupadas en el pool de la base de datos durante el último minuto. Se usó el máximo de la ventana para no perder un peak entre dos lecturas.

```promql
max_over_time(db_connection_pool_active[1m])
```

El pool pasó de cerca del 20 % al 100 % durante el incidente. En el mismo período la CPU de la instancia se mantuvo bajo el 2 %, lo que indica que en este incidente la causa estuvo en la capa de datos y no en la capacidad de cómputo.

![Saturación del pool de conexiones](evidencias/prometheus/promql_q3_saturacion_bd.png)

### 4.2 Instrumentación y Logs

El simulador escribe cada transferencia como una línea JSON en `transactions.log`, con la marca de tiempo, el cliente, el identificador `transaction_id`, el endpoint, los datos de negocio con el monto en pesos y la cuenta de destino, el código de respuesta, el mensaje y la latencia en milisegundos. La siguiente captura muestra el formato del archivo de origen.

![Registro JSON en transactions.log](evidencias/cloudwatch/log_origen.png)

El archivo `amazon-cloudwatch-agent.json` configuró el CloudWatch Agent. La sección `agent` fijó la región us-east-1, un intervalo de recolección de 60 segundos y la ejecución como root, necesaria porque el log se encuentra dentro del directorio personal del usuario `ubuntu`, que otros usuarios no pueden leer. La sección `logs` envió el archivo al log group `/banco/sre-transactions`, con un log stream por instancia y una retención de 7 días. El agente tomó la hora de cada evento desde el campo `timestamp` del JSON, de modo que CloudWatch registra la hora real de la transferencia y no la hora de ingesta, condición necesaria para la trazabilidad. La sección `metrics` publicó el uso de CPU, memoria y disco en el namespace `CWAgent` con la dimensión del identificador de instancia. La siguiente captura muestra el log group con sus cuatro filtros de métrica.

![Log group de transferencias](evidencias/cloudwatch/log_group.png)

Los filtros de métrica transformaron los eventos de log en métricas del namespace `EFT/Banco`. Cada patrón se probó contra líneas reales del log antes de crearse. La siguiente tabla detalla los cuatro filtros.

| Filtro | Patrón | Métrica | Valor publicado |
| --- | --- | --- | --- |
| SEV1-Criticos | `{ ($.status_code = 503) \|\| ($.message = "CRITICAL*") }` | SEV1CriticalErrors | 1 por evento |
| Transferencias-Fallidas | `{ ($.status_code = 500) \|\| ($.status_code = 503) }` | FailedTransfers | 1 por evento |
| Monto-CLP-En-Riesgo | `{ ($.status_code = 500) \|\| ($.status_code = 503) }` | MontoCLPEnRiesgo | `$.business_data.monto_clp` |
| Transferencias-Lentas | `{ $.latency_ms > 3000 }` | SlowTransfers | 1 por evento |

El filtro SEV1-Criticos captura solo los errores 503 y los mensajes críticos, que no aparecen en operación normal, por lo que sirve de base para una alarma sin falsos positivos. El filtro Monto-CLP-En-Riesgo suma el monto de cada transferencia fallida y responde al requisito del post-mortem de vigilar los montos que quedaron pendientes. A continuación se muestran la configuración de los filtros y la métrica personalizada durante el SEV-1.

![Filtros de métrica](evidencias/cloudwatch/metric_filter.png)

![Métrica personalizada SEV1CriticalErrors](evidencias/cloudwatch/metrica_personalizada.png)

Para investigar los incidentes se utilizaron consultas de Logs Insights. La siguiente consulta lista las transferencias fallidas con su ID, cliente, código, latencia y monto, lo que entrega al equipo la lista de operaciones que deben conciliarse.

```sql
fields @timestamp, transaction_id, client_id, endpoint, status_code, message, latency_ms, business_data.monto_clp as monto_clp
| filter status_code = 503 or message like /CRITICAL/
| sort @timestamp asc
| limit 20
```

![Consulta de Logs Insights](evidencias/cloudwatch/logs_insights.png)

El dashboard de CloudWatch reunió el estado de la alarma, los errores críticos por minuto, el monto en riesgo por minuto, las transferencias fallidas y lentas, la latencia calculada desde los logs, dos tablas de Logs Insights, la infraestructura de la instancia y el costo por servicio. La siguiente captura muestra el dashboard durante el SEV-1.

![Dashboard unificado de CloudWatch](evidencias/cloudwatch/dashboard_unificado.png)

La trazabilidad de punta a punta se verificó con la transacción `ddbe5627-e48f-43be-906d-cce24ae5c39a`. Se registró a las 21:26:46, hora de Chile, con código 503, el mensaje de timeout de conexión a la base de datos, una latencia de 7.036 ms y un monto de 1.263.063 CLP. El mismo evento apareció en el log group con la misma hora, el filtro SEV1-Criticos lo contó en la métrica `SEV1CriticalErrors` y la alarma pasó a estado ALARM a las 21:27:10. El correo de notificación llegó en el mismo minuto.

### 4.3 Alarmas y Notificaciones

La alarma `EFT-Banco-SEV1` evalúa la suma de `SEV1CriticalErrors` en períodos de 60 segundos y pasa a ALARM con un solo evento crítico. Los datos faltantes se consideran normales, porque en operación sana la métrica no recibe eventos. La alarma notifica al tema SNS `eft-banco-soporte`, al que se suscribió un correo de prueba (Se utilizó el correo Duoc). Se configuró solo la notificación del paso a ALARM, y la recuperación quedó registrada en el historial de la alarma. A continuación se muestran la configuración, el historial, la suscripción y el correo recibido.

![Configuración de la alarma SEV-1](evidencias/alarmas_sns/alarma_config.png)

![Historial de la alarma SEV-1](evidencias/alarmas_sns/alarma_historial.png)

![Confirmación de la suscripción SNS](evidencias/alarmas_sns/sns_confirmacion_suscripcion.png)

![Correo de alarma](evidencias/alarmas_sns/alerta_correo.png)

El post-mortem exigió también alertas tempranas sobre el motor de riesgo. El puntaje de fraude no se registra en los logs, por lo que no llega a CloudWatch, pero sí se expone en Prometheus. Por eso se creó en Grafana la regla "Motor de riesgo sin actualizar", que cuenta los cambios del puntaje en el último minuto y se dispara cuando no hubo ninguno. La regla se evalúa cada 30 segundos y quedó vinculada al panel del motor de riesgo del dashboard de Negocio.

```promql
changes(business_kpi_value{kpi_name="FraudScore"}[1m])
```

![Historial de la alerta del motor de riesgo](evidencias/alarmas_sns/alerta_motor_riesgo_historial.png)

Los umbrales del semáforo y de las alarmas se definieron a partir de los niveles de servicio del banco, de su exposición regulatoria y del costo de cada minuto de interrupción. Las transferencias son un servicio crítico supervisado por la CMF, por lo que los umbrales críticos se ubicaron en el punto donde el cliente ya no puede operar o el banco incumple su SLA, y los de advertencia dejan margen para actuar antes de ese punto. La siguiente tabla presenta los umbrales y su justificación.

| Señal | Verde | Amarillo | Rojo | Justificación |
| --- | --- | --- | --- | --- |
| Errores 5xx por endpoint | Menor a 30 % | 30 % a 50 % | Igual o mayor a 50 % | El panel detecta interrupciones masivas. Desde 50 % la mitad de los clientes no puede transferir, lo que constituye una interrupción del servicio crítico. El 30 % marca una degradación que ya genera reclamos y montos pendientes. El cumplimiento del SLA de 99,9 % se controla con los minutos de caída frente al presupuesto de error |
| Latencia p95 | Menor a 0,8 s | 0,8 s a 3 s | Mayor a 3 s | El SLA del banco fija 3.000 ms como máximo por transferencia. El umbral de advertencia en 0,8 s deja margen para reaccionar antes de incumplir el SLA ante un alza de demanda |
| Pool de conexiones a la base de datos | Menor a 70 % | 70 % a 90 % | Mayor a 90 % | Sobre 90 % las transferencias esperan una conexión libre y terminan en timeout, que fue la causa del colapso. El umbral de 70 % anticipa la saturación en los peaks de demanda descritos en el post-mortem |
| Lag del consumidor de Kafka | Menor a 50 | 50 a 200 | Mayor a 200 | Cada mensaje pendiente es una transferencia sin procesar. Una cola creciente deja montos en estado pendiente que luego exigen conciliación manual |
| CPU y memoria de la instancia | Menor a 70 % | 70 % a 85 % | Mayor a 85 % | Margen antes de la saturación sostenida descrita en el post-mortem |
| Transferencias exitosas en 5 minutos | Igual o mayor a 60 % | 40 % a 60 % | Menor a 40 % | Indicador ejecutivo de interrupción masiva visto desde el cliente. Bajo 40 % la mayoría de las transferencias no se completa y el banco enfrenta el bloqueo de la operación descrito en el post-mortem. Entre 40 % y 60 % la degradación ya afecta a una parte relevante de los clientes. El cumplimiento del SLA se controla con el presupuesto de error |
| Errores críticos por minuto | 0 | No aplica | 1 o más | Un timeout o deadlock de la base de datos significa que la transferencia no se completó y el monto quedó retenido. En un servicio crítico regulado no hay tolerancia para este tipo de falla |
| Minutos de caída en el período | Menor a 20 | 20 a 43,2 | Mayor a 43,2 | El presupuesto de error del SLO de 99,9 % es de 43,2 minutos al mes |
| Gasto de CloudWatch en Development | 3 USD/h o menos | No aplica | Mayor a 3 USD/h | Development no atiende clientes, por lo que un gasto que supera en más del doble su consumo habitual de 1,26 USD/h no tiene justificación de negocio y resta presupuesto a Production |

### 4.4 Estrategia FinOps

Todos los recursos desplegados se etiquetaron con la misma taxonomía de cinco claves, lo que permite atribuir el gasto por proyecto, ambiente, centro de costo, servicio, responsable y componente. El responsable se definió como un equipo y no como una persona, porque en FinOps el gasto se asigna a un área. La siguiente tabla presenta las claves y los valores comunes a todos los recursos.

| Clave | Valor |
| --- | --- |
| Project | EFT-Observabilidad |
| Environment | Production |
| Service | Transferencias |
| Owner | SRE-Banco |
| Component | Según el recurso |

La clave Component cambia según la función de cada recurso dentro de la arquitectura, como se detalla a continuación.

| Recurso | ID | Component |
| --- | --- | --- |
| Instancia EC2 | i-09cd4a763a3976a15 | Compute |
| Volumen EBS | vol-07b2af35649822392 | Storage |
| Security Group | sg-08d09a3f3744847f3 | Network |
| Log group | /banco/sre-transactions | Logging |
| Alarma | EFT-Banco-SEV1 | Alerting |
| Tema SNS | eft-banco-soporte | Alerting |
| Dashboard de CloudWatch | EFT-Banco_de_Santiago | Monitoring |
| Alarma | EFT-Banco-Costo-CloudWatch-Dev | FinOps |

El gasto de la plataforma del banco se analizó con la métrica `HourlyEstimatedCharge` del namespace `EFT/FinOpsLab/Billing`, que el simulador cargó con 14 días de costos por hora de Amazon RDS, AWS KMS y Amazon CloudWatch en dos regiones y dos ambientes. Estos costos son simulados y representan el entorno productivo del banco. Las siguientes capturas muestran el gasto diario por servicio en cada ambiente. En Production el gasto se mantuvo estable, con RDS cerca de 560 USD diarios, mientras que en Development CloudWatch subió de una línea cercana a 60 USD diarios a cerca de 537 USD el 11 de diciembre.

![Gasto diario por servicio en Development](evidencias/finops/gasto_diario_dev.png)

![Gasto diario por servicio en Production](evidencias/finops/gasto_diario_prod.png)

Para detectar ese tipo de desviación se creó la alarma `EFT-Banco-Costo-CloudWatch-Dev`, que suma el gasto horario de CloudWatch en Development de ambas regiones y se dispara sobre 3 USD por hora, el mismo umbral definido en la EP4. Development no atiende clientes, por lo que todo gasto que exceda su consumo habitual es un costo sin retorno para el banco. En los 14 días evaluados la línea base promedió 1,26 USD por hora con un máximo de 1,81 USD, mientras que la anomalía mantuvo 24 horas sobre el umbral con un máximo de 20,97 USD. La alarma habría avisado en la primera hora de la anomalía. La siguiente captura muestra su configuración.

![Alarma de costo](evidencias/finops/alarma_costo.png)

La proyección de costos consideró solo el entorno de observabilidad agregado para detectar el incidente y no la plataforma transaccional. El consumo se midió en la cuenta y los precios se tomaron de la lista pública de AWS para us-east-1. La ingesta de logs se calculó con la métrica `IncomingBytes` del log group, que registró 29,2 MB en 6 horas, equivalentes a 3,5 GB al mes con cinco usuarios virtuales. La siguiente tabla presenta el costo mensual en dos escenarios, el actual con la instancia `m8a.large` y uno optimizado con una instancia `t3.small`.

| Componente | Cálculo | Actual, USD/mes | Optimizado, USD/mes |
| --- | --- | --- | --- |
| EC2 | 0,12172 o 0,0208 USD/h por 730 h | 88,86 | 15,18 |
| EBS gp3 de 30 GiB | 30 GiB por 0,08 USD | 2,40 | 2,40 |
| Ingesta de logs | 3,5 GB por 0,50 USD | 1,75 | 1,75 |
| Almacenamiento de logs, 7 días | 0,8 GB por 0,03 USD | 0,03 | 0,03 |
| Métricas personalizadas | 7 métricas por 0,30 USD | 2,10 | 2,10 |
| Alarmas | 3 métricas por 0,10 USD | 0,30 | 0,30 |
| Logs Insights | 10 GB escaneados por 0,005 USD | 0,05 | 0,05 |
| Dashboard de CloudWatch y SNS | Capa gratuita | 0,00 | 0,00 |
| Prometheus, Grafana y node-exporter | Código abierto | 0,00 | 0,00 |
| Total mensual | | 95,49 | 21,81 |
| Total anual | | 1.145,88 | 261,72 |

La instancia explica el 93 % del costo actual. El stack utilizó cerca de 0,9 GiB de los 8 GiB disponibles y menos del 2 % de CPU, por lo que una instancia `t3.small` de 2 GiB cubre la carga con un ahorro de 73,68 USD al mes, un 77 % menos que el escenario actual. Aun en el escenario actual, la observabilidad representa el 0,29 % del gasto mensual simulado de la plataforma, que alcanza cerca de 32.635 USD.

La mitigación de pérdidas se calculó al comparar el incidente original con el mismo incidente bajo la solución implementada. En el incidente original la falla permaneció 45 minutos sin detectarse. Con la solución, la detección corresponde a los 32 segundos medidos en la simulación, a los que se sumó un tiempo de resolución de 15 minutos, ya que el simulador no permite medir la reparación. Ese tiempo considera que el equipo recibe la alerta con la causa acotada, porque los dashboards muestran el pool de conexiones a la base de datos saturado mientras la CPU permanece baja, y los logs identifican las transferencias afectadas. La pérdida se obtuvo al multiplicar los minutos de caída por los 1.400 USD por minuto del post-mortem. La siguiente tabla compara ambos escenarios.

| Escenario | Detección | Resolución | Caída total | Pérdida | Pérdida evitada |
| --- | --- | --- | --- | --- | --- |
| Sin observabilidad, según el post-mortem | 45 min sin detección | No aplica | 45 min | 63.000 USD | No aplica |
| Con la solución implementada | 0,53 min | 15 min | 15,53 min | 21.742 USD | 41.258 USD, 65,5 % |

Con un solo incidente al año, el retorno de la inversión de la solución implementada fue de 35 veces su costo anual, resultado de restar los 1.145,88 USD de costo a los 41.258 USD evitados y dividir por ese mismo costo. Con la solución optimizada el retorno sube a 157 veces. El punto de equilibrio se obtiene al dividir el costo anual por la pérdida de 1.400 USD por minuto, y equivale a evitar 49 segundos de caída en todo el año con la solución implementada u 11 segundos con la optimizada. El mismo incidente, con detección en 32 segundos y resolución en 15 minutos, consumiría el 36 % del presupuesto de error mensual en lugar del 104 %. A esto se suma el ahorro de la alarma de costo, ya que la anomalía de CloudWatch generó un exceso de 343,38 USD sobre la línea base y la alarma habría evitado el 95 % de ese monto.

### 4.5 Evidencias Dinámicas

Las animaciones se grabaron con un rango de 15 a 30 minutos y actualización cada 5 segundos, mientras se activaba y desactivaba el modo SEV-1 del simulador. Cada una muestra la transición desde la operación normal hacia el incidente y la recuperación posterior.

En el dashboard de Infraestructura, la tasa de errores 5xx salta al 100 %, la latencia p95 cruza el umbral de 3 segundos, las peticiones caen casi a cero y solo quedan errores 500 y 503, mientras la CPU y la memoria permanecen bajas.

![Dashboard de Infraestructura](evidencias/dashboards_dinamicos/infraestructura.gif)

En el dashboard de Negocio, las transferencias exitosas desaparecen, el puntaje de fraude queda detenido y el monto en riesgo por minuto aumenta.

![Dashboard de Negocio](evidencias/dashboards_dinamicos/negocio.gif)

En el dashboard de Costos y Pérdidas, la pérdida estimada y los minutos de caída suben mientras dura el SEV-1 y se detienen al recuperarse el servicio, junto al historial de 14 días del gasto por servicio y la anomalía de CloudWatch.

![Dashboard de Costos y Pérdidas](evidencias/dashboards_dinamicos/costos_finops.gif)

## 5. Conclusiones

El objetivo del trabajo fue reducir el tiempo de detección del incidente descrito en el post-mortem y cuantificar su impacto en tiempo real. La plataforma implementada lo cumplió. En la simulación del SEV-1, la alarma de CloudWatch saltó 32 segundos después de iniciado el incidente junto a la notificación vía SNS, frente a los 45 minutos que el banco operó sin detectar la falla. La alerta de Grafana advirtió la detención del motor de riesgo en cerca de un minuto y medio, un síntoma que el post-mortem identificó como causa del bloqueo de la operación.

La combinación de métricas y logs resolvió la ceguera técnica que originó el problema. Las consultas PromQL separaron el síntoma de la causa, porque mientras los errores 5xx subían al 100 % y la latencia p95 superaba los 9 segundos, el pool de conexiones a la base de datos llegaba al 100 % con la CPU bajo el 2 %, lo que orienta el diagnóstico hacia la capa de datos. Los logs centralizados entregaron, para cada transferencia fallida, el identificador, el cliente y el monto, información que el banco necesitó reconstruir manualmente durante la conciliación posterior al incidente.

En términos financieros, la solución implementada cuesta 95,49 USD al mes y bastaría con evitar 49 segundos de caída al año para cubrir su costo. Con ella, el mismo incidente habría costado 21.742 USD en lugar de 63.000 USD, lo que equivale a evitar el 65,5 % de la pérdida. Además, el análisis mostró que la instancia está sobredimensionada y que una instancia menor reduciría el costo en un 77 %.

El trabajo tuvo límites. Los costos de la plataforma del banco provienen de un simulador y no de facturación real, el tiempo de resolución de 15 minutos después de la detección es un supuesto, y la ingesta de logs se midió con un tráfico de cinco usuarios virtuales. Como líneas de mejora quedan una alarma preventiva sobre la saturación de CPU y del pool de conexiones, que avise antes de que aparezcan errores, un indicador del volumen total en pesos transferido por minuto, y el envío de la alerta del motor de riesgo de Grafana al mismo tema SNS que usan las demás alarmas.
