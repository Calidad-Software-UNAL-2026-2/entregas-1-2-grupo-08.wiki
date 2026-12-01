# Paso 6.4 — Presupuesto y Curva S

## Presupuesto

| Concepto | Valor (COP) |
|---|---|
| Costo laboral (3.802 horas × $40.000 por hora) | $152.080.000 |
| Infraestructura y servicios externos (6 meses) | $3.600.000 |
| **Costo base** | **$155.680.000** |
| Reserva de contingencia | $21.840.000 |
| **Línea base de costos** | **$177.520.000** |
| Reserva de gestión | $8.876.000 |
| **Presupuesto total** | **$186.396.000** |

El costo laboral sale de las horas probables de las 24 actividades del cronograma. La tarifa de $40.000 por hora es un supuesto del equipo. La infraestructura incluye hosting, correo y notificaciones, monitoreo y copias de seguridad, y dominio con certificado. GitHub se usa en su plan gratuito.

## Reservas

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | $21.840.000 (14 % del costo base) | Cubre los riesgos que ya conocemos. Por ahora es provisional: es la diferencia entre las horas pesimistas (4.348 h) y las probables (3.802 h) del cronograma, por la tarifa. Cuando el registro de riesgos [RSG-XX] esté completo, se ajusta con la probabilidad y el impacto de cada riesgo. |
| Reserva de gestión | $8.876.000 (5 % de la línea base) | Cubre imprevistos que no están en el registro de riesgos. Es del 5 % porque el alcance ya está definido y el cronograma tiene 9 días de holgura. |

## Curva S

<img width="1500" height="780" alt="image" src="https://github.com/user-attachments/assets/d412c6bd-0d9e-4477-9d00-8527440e4cda" />

Costo acumulado por semana (en millones de COP):

| Semana | Costo base acumulado | Base + contingencia acumulado |
|---|---|---|
| 4 | 30,3 | 34,5 |
| 13 | 88,8 | 101,3 |
| 19 | 122,5 | 139,7 |
| 26 | 155,7 | 177,5 |

La curva sube de forma casi constante porque los cuatro integrantes trabajan desde la primera semana. El gasto semanal no es igual todo el tiempo: es más alto en las semanas 2 a 4 (fundamentos técnicos) y en las semanas 11, 13 y 22, cuando se solapan más actividades del cronograma. En las últimas semanas casi no sube, porque solo quedan pruebas y cierre. La línea base llega a $177,5 millones en la semana 26 y el presupuesto total de $186,4 millones (línea gris) incluye además la reserva de gestión de $8,9 millones. Los valores están en pesos colombianos, sin ajuste por inflación.

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

- El cronograma tiene **24 actividades** (issues `[ACT-XX]`) agrupadas en **5 hitos** (Milestones H1 a H5), que corresponden a los 5 paquetes de la EDT.
- Se calculó la duración de cada actividad con **PERT** (optimista, probable y pesimista). El proyecto empieza el 1 de febrero de 2027 y termina el **19 de julio de 2027** (113 días hábiles, semana 25), con 9 días de holgura frente al plazo de 6 meses.
- La **ruta crítica** tiene 13 actividades, marcadas con la etiqueta `ruta-critica`. Cualquier atraso en ellas mueve la fecha final.
- El Gantt está en el Project, en la vista Roadmap, con las fechas de inicio y fin de cada actividad.
- El presupuesto total es de **$186.396.000 COP**: $155,7 millones de costo base, $21,8 millones de contingencia y $8,9 millones de reserva de gestión.
- Riesgo principal: en el escenario pesimista el proyecto duraría unos 135 días hábiles y no cumpliría el plazo. Por eso se vigila el avance en cada incremento y, si hace falta, se renegocia el alcance del incremento 3.
 


