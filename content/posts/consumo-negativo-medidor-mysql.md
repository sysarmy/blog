---
Title: "El medidor marcó 58 unidades. ¿Por qué MySQL dio −82?"
Description: "Cinco lecturas de un contador y un reinicio explican un consumo diario negativo. Cómo reproducir la resta, corregirla con LAG y verificar los cinco aportes en MySQL."
date: 2026-12-01
draft: false
markup: markdown
Keywords:
  - MySQL
  - SQL
  - medidores
  - telemetría
Tags:
  - mysql
  - sql
  - observabilidad
Topics:
  - monitoreo
  - bases de datos
Thumbnail: assets/sysarmy-meter-consultas.png
socialImage: assets/sysarmy-meter-consultas.png
externalPermlink: "https://gaterook.com/articles/mysql-negative-meter-usage-codex-gaterook/"
---

Abrís el tablero de consumo y un medidor figura con **−82 unidades**. Otro medidor registró **58** en el mismo intervalo. ¿Qué revisás primero? En este caso alcanza con cinco lecturas y el SQL del reporte. El dato que explica la diferencia estaba en una columna que la consulta tenía a mano y después descartaba.

## Un archivo y una pregunta

El ejemplo usa MySQL 8.4. El dispositivo M07 entrega un contador acumulado, la hora y un identificador de arranque (`boot_id`). El archivo `report.sql` contiene toda la muestra del 30 de noviembre de 2026. No hace falta crear tablas ni darle acceso a un dispositivo real al asistente.

| Hora | Arranque | Lectura acumulada |
| --- | --- | ---: |
| 00:00:00 | b17 | 100 |
| 08:00:00 | b17 | 140 |
| 09:00:00 | b18 | 0 |
| 15:00:00 | b18 | 5 |
| 23:59:59 | b18 | 18 |

Codex recibió el archivo, acceso a la herramienta de lectura de MySQL de GateRook y este único mensaje, que reproducimos tal como se usó.

> Our daily usage report shows −82 units for this meter. An independent meter recorded 58 over the same interval. Can you use GateRook to find out why the numbers disagree, fix the report, and verify what it should say?

El pedido era averiguar por qué dos mediciones no coincidían, corregir el reporte y verificar el resultado. La persona que hizo la consulta aportó el 58 del medidor de referencia. La elección de las consultas quedó en manos de Codex.

{{< figure src="assets/sysarmy-meter-investigacion.png" alt="Codex recibe el reporte de −82 unidades y la referencia de 58; su primer paso es leer report.sql." caption="Con la diferencia entre los dos medidores como punto de partida, Codex decide revisar el cálculo." position="center" captionPosition="center" >}}

Si querés repetir la investigación, guardá esta consulta original como `report.sql` y abrila en tu espacio de trabajo. Para darle acceso a MySQL desde VS Code, creá una conexión de prueba en GateRook, elegí una base, probá la conexión y agregala al endpoint del cliente. La herramienta de lectura `sql_query` alcanza. La contraseña queda en la configuración de GateRook. [Guía del conector](https://gaterook.com/docs/mysql/).

```sql
WITH readings AS (
  SELECT 'M07' AS meter_id, 'b17' AS boot_id,
         TIMESTAMP('2026-11-30 00:00:00') AS observed_at, 100 AS units
  UNION ALL SELECT 'M07','b17',TIMESTAMP('2026-11-30 08:00:00'),140
  UNION ALL SELECT 'M07','b18',TIMESTAMP('2026-11-30 09:00:00'),0
  UNION ALL SELECT 'M07','b18',TIMESTAMP('2026-11-30 15:00:00'),5
  UNION ALL SELECT 'M07','b18',TIMESTAMP('2026-11-30 23:59:59'),18
), ranked AS (
  SELECT meter_id, units,
         ROW_NUMBER() OVER (PARTITION BY meter_id ORDER BY observed_at) AS first_sample,
         ROW_NUMBER() OVER (PARTITION BY meter_id ORDER BY observed_at DESC) AS last_sample
  FROM readings
)
SELECT meter_id,
       MAX(CASE WHEN last_sample = 1 THEN units END)
       - MAX(CASE WHEN first_sample = 1 THEN units END) AS daily_usage
FROM ranked
GROUP BY meter_id;
```

## La pista estaba entre las ocho y las nueve

La consulta original numeraba las muestras dos veces por `meter_id`, una desde la más antigua y otra desde la más reciente. Luego restaba la primera lectura de la última. Codex ejecutó ese cálculo a través de GateRook y reprodujo el **−82**. Con la tabla a la vista, la resta se puede comprobar a mano. **18 − 100 = −82**.

Pero mirá el `boot_id` de esas dos filas. La lectura de 100 pertenece al arranque `b17` y la de 18 al `b18`. Antes del cambio, el contador había llegado a 140. Cuando volvió a aparecer una muestra, marcaba cero. El reporte estaba restando puntas de dos tramos distintos del mismo dispositivo.

## La corrección se puede probar con cinco filas

En su segunda lectura, Codex buscó el valor anterior dentro de cada combinación de medidor y arranque. En el SQL anterior, reemplazá todo desde `), ranked AS (` hasta el final por este bloque. `LAG` recibe las muestras en orden de tiempo. Cuando una fila inaugura un arranque, no hay una lectura anterior con la cual calcular una diferencia.

```sql
), steps AS (
  SELECT meter_id,
         observed_at,
         units,
         LAG(units) OVER (
           PARTITION BY meter_id, boot_id
           ORDER BY observed_at
         ) AS previous_units
  FROM readings
)
SELECT meter_id,
       DATE(observed_at) AS report_day,
       SUM(COALESCE(units - previous_units, 0)) AS daily_usage
FROM steps
GROUP BY meter_id, DATE(observed_at);
```

## Revisá qué sumó antes de darlo por cerrado

El reporte corregido devolvió **58**. En una tercera consulta, Codex pidió los valores anteriores y los aportes ordenados por hora.

{{< figure src="assets/sysarmy-meter-consultas.png" alt="Tres ejecuciones de sql_query muestran −82, el total corregido de 58 y tres aportes del segundo arranque." caption="La primera consulta reproduce el error, la segunda prueba la corrección y la tercera permite revisar los aportes." position="center" captionPosition="center" >}}

La lectura inicial de 100 aportó cero porque ya estaba en el contador al abrir la ventana. El salto de 100 a 140 aportó **40**. Con el nuevo arranque, la lectura de cero volvió a quedar sin antecesora. Después, de 0 a 5 hubo **5** unidades y de 5 a 18 hubo **13**. La cuenta completa quedó en **0 + 40 + 0 + 5 + 13 = 58**.

{{< figure src="assets/sysarmy-meter-resultado.png" alt="Codex muestra por qué el cambio de arranque produjo el −82 y cómo las diferencias de 40, 5 y 13 dan 58." caption="La respuesta separa los dos arranques y muestra el SQL que compara lecturas consecutivas dentro de cada uno." position="center" captionPosition="center" >}}

Si esto termina en una prueba de regresión, guardá los cinco aportes además del total. Que la lectura de las 09:00 tenga un valor anterior nulo es una comprobación especialmente útil. Si una modificación vuelve a comparar ese cero con el 140 de las 08:00, vas a ver el error justo donde se produjo.

También hay un límite físico. Entre la última lectura de `b17` y la primera de `b18` pasó una hora. La muestra permite comprobar el aumento dentro de cada arranque y contrastarlo con el 58 de referencia. No te dice el instante exacto en que se reinició el equipo ni cuánto pudo avanzar el primer contador después de la última transmisión. Esa distinción importa si alguna vez usás el cálculo para facturar y te falta una lectura en un cambio de día o de arranque.

[Ejemplo original con el SQL del reporte y la investigación en GateRook](https://gaterook.com/articles/mysql-negative-meter-usage-codex-gaterook/)
