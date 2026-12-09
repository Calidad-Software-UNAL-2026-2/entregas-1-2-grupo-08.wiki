# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Seleccione **como mínimo tres (3)** de las ocho características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes. Cuando la justificación se apoye en un RNF, escriba su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | No | Los RF se verifican con la aceptación de cada incremento y ningún RNF de la Entrega 1 pide medir esta característica.| |
| Eficiencia de desempeño | Sí | Agrupa #46 (carga de páginas), #47 (respuesta a las acciones), #48 (crecimiento de usuarios) y #57 (actualización del mapa). Es clave en la apertura de taquilla de eventos masivos.  | [CAR-01] |
| Compatibilidad | No | Ningún RNF pide convivir o intercambiar información con otros sistemas. La integración con la pasarela de pagos se maneja como riesgo (RSG-02). | |
| Usabilidad | Sí | Agrupa #51 (WCAG 2.1), #52 (SUS), #53 (satisfacción), #58 (elegir asiento sin ayuda) y #59 (etiqueta en asientos no disponibles). Es la característica con más RNF. | [CAR-04] |
| Fiabilidad | Sí |  Agrupa #49 (disponibilidad del 99,9 % en horas pico), #56 (cero doble venta) y #60 (pagos exitosos al primer intento). Un fallo aquí significa dinero cobrado o entradas repetidas. | [CAR-02] |
| Seguridad | Sí | Agrupa #50 (cifrado), #55 (enlace de recuperación), #61 (cero entradas duplicadas en el ingreso) y #62 (verificar propiedad antes de revender).  | [CAR-03] |
| Mantenibilidad | No | Solo hay un RNF, #54 (una versión de mantenimiento al mes), que es más un protocolo que una propiedad del producto. Se prioriza las características con más RNF. | |
| Portabilidad | No | Ningún RNF de la Entrega 1 la pide. | |

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
