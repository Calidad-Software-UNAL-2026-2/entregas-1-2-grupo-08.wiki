# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.
1. **Verificación (6.4.9):** [[07c‐Proceso‐Verificación]]

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| Verificación (6.4.9) | [RNF-11] Cero doble venta y [RNF-16] Cero entradas duplicadas aceptadas en el ingreso |Comprueba que dos compras simultáneas no asignen el mismo asiento y que el sistema rechace los QR ya usados o invalidados por una reventa. |
| | |
| | |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
|Verificación (6.4.9) | [RSG-01] Doble venta de asientos y [RSG-04] Fraude por duplicación o uso indebido de QR | Ejecuta pruebas de compras simultáneas, escaneos repetidos e intentos de ingreso con el QR anterior a una reventa para detectar fallos antes de liberar el incremento |
| | | |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
|Verificación (6.4.9) | [ACT-19] Cierre del incremento 2 y [ACT-22] Pruebas de carga y aceptación del sistema completo | Aporta evidencia de cumplimiento para el cierre del incremento 2 y para las pruebas de carga del sistema completo. Ambas actividades están marcadas como parte de la ruta crítica |
| | | |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
|  Verificación (6.4.9) | Calidad, riesgos y ruta crítica | Se prioriza porque una cobertura insuficiente puede dejar pasar defectos que permitan vender dos veces el mismo asiento o aceptar un QR inválido. Si esos defectos se descubren al cierre de un incremento, su corrección y la repetición de pruebas pueden retrasar una actividad crítica |

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
