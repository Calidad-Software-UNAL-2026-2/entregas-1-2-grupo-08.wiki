# Paso 6.4 — Presupuesto y Curva S

## Presupuesto

| Concepto | Valor (COP) |
|---|---|
| Costo laboral (3.802 horas × $40.000 por hora) | $152.080.000 |
| Infraestructura y servicios externos (6 meses) | $3.600.000 |
| **Costo base** | **$155.680.000** |
| Reserva de contingencia | $17.920.000 |
| **Línea base de costos** | **$173.600.000** |
| Reserva de gestión | $8.680.000 |
| **Presupuesto total** | **$182.280.000** |

El costo laboral sale de las horas probables de las 24 actividades del cronograma. La tarifa de $40.000 por hora es un supuesto del equipo. La infraestructura incluye hosting, correo y notificaciones, monitoreo y copias de seguridad, y dominio con certificado.

[TicketGo-Presupuesto-CurvaS.xlsx](https://github.com/user-attachments/files/35707160/TicketGo-Presupuesto-CurvaS.xlsx)


## Reservas

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | $17.920.000 (11,5 % del costo base) | Es la suma de probabilidad ×  costo del impacto de los 10 riesgos del registro [RSG-XX]. La probabilidad es el punto medio del rango del paso 5 y el impacto se pasa a días-persona  de trabajo extra (nivel 3 = 8, nivel 4 = 15, nivel 5 = 30) a $320.000 por día-persona. Los más pesados son RSG-01 (doble venta) y RSG-04 (fraude con QR), con $3,84 millones cada uno.|
| Reserva de gestión | $8.680.000 (5 % de la línea base) | Cubre imprevistos que no están en el registro de riesgos. Es del 5 % porque el alcance ya está definido y el cronograma tiene 9 días de holgura. |

## Curva S

<img width="1500" height="780" alt="image" src="https://github.com/user-attachments/assets/cdbeb9e7-6277-4689-8310-4dee8b503215" />


Costo acumulado por semana (en millones de COP):

| Semana | Costo base acumulado | Base + contingencia acumulado |
|---|---|---|
| 4 | 30,3 | 33,8 |
| 13 | 88,8 | 99,1 |
| 19 | 122,5 | 136,6 |
| 26 | 155,7 | 173,6 |

La curva sube de forma casi constante porque los cuatro integrantes trabajan desde la primera semana. El gasto semanal no es igual todo el tiempo: es más alto en las semanas 2 a 4 (fundamentos técnicos) y en las semanas 11, 13 y 22, cuando se solapan más actividades del cronograma. En las últimas semanas casi no sube, porque solo quedan pruebas y cierre. La línea base llega a $173,60 millones en la semana 26 y el presupuesto total de $182,28 millones (línea gris) incluye además la reserva de gestión de $8,68 millones. Los valores están en pesos colombianos, sin el ajuste por inflación.

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

- El cronograma tiene **24 actividades** (issues `[ACT-XX]`) agrupadas en **5 hitos** (Milestones H1 a H5), que corresponden a los 5 paquetes de la EDT.
- Se calculó la duración de cada actividad con **PERT** (optimista, probable y pesimista). El proyecto empieza el 1 de febrero de 2027 y termina el **19 de julio de 2027** (113 días hábiles, semana 25), con 9 días de holgura frente al plazo de 6 meses.
- La **ruta crítica** tiene 16 actividades, marcadas con la etiqueta `ruta-critica`. Cualquier atraso en ellas mueve la fecha final.
- El Gantt está en el Project, en la vista Roadmap, con las fechas de inicio y fin de cada actividad.
- El presupuesto total es de **$182.280.000 COP**: $155,68 millones de costo base, $17,92 millones de contingencia (calculada con los 10 riesgos del registro) y $8,68 millones de reserva de gestión.
- Riesgo principal: en el escenario pesimista el proyecto duraría unos 135 días hábiles y no cumpliría el plazo. Por eso se vigila el avance en cada incremento y, si hace falta, se renegocia el alcance del incremento 3.
 


