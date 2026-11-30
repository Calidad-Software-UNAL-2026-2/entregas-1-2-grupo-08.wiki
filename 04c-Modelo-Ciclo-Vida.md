# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto (p. ej.
cascada, paralelo, iterativo, incremental, etc.), a partir del mapa de
procesos generado en el Paso 3 (ver `docs/mapa-procesos.md`)._

## Modelo seleccionado

Modelo incremental. TicketGo se construye en tres incrementos sucesivos. Cada uno entrega un conjunto funcional completo y probado de módulos, y se cierra con verificación y aceptación del cliente. Antes del primer incremento se ejecuta una base común (requisitos, arquitectura y entornos), y al final del último se presta el soporte inicial.

## Orden y relación entre los procesos seleccionados

Los 12 procesos clave del mapa (Paso 3, docs/mapa-procesos.md) se ejecutan en el mismo orden numérico del workflow de flujo único. La diferencia es que los procesos 5 a 10 se repiten una vez por incremento:

| Etapa | Procesos clave (cláusula ISO/IEC/IEEE 12207) | Cuándo se ejecuta |
| ----- | -------------------------------------------- | ----------------- |
| Base común | 1 Análisis del negocio (6.4.1), 2 Necesidades y requisitos de los interesados (6.4.2), 3 Requisitos de sistema/software (6.4.3), 4 Arquitectura (6.4.4) | Una sola vez, al inicio. Corresponde a la rama 1.2 de la EDT |
| Ciclo de cada incremento | 5 Diseño (6.4.5), 6 Implementación (6.4.7), 7 Integración (6.4.8), 8 Verificación (6.4.9), 9 Transición (6.4.10), 10 Validación (6.4.11) | Tres veces, una por incremento. Corresponde a las ramas 1.3, 1.4 y 1.5 de la EDT |
| Soporte inicial | 11 Operación (6.4.12), 12 Mantenimiento (6.4.13) | Al cierre, tras la entrega del tercer incremento |

Los incrementos se ordenan por dependencia entre módulos:
1. Incremento 1, cuentas y eventos (MOD-01, MOD-02, MOD-03): sin cuentas ni eventos publicados no hay nada que vender.
2. Incremento 2, compra y acceso (MOD-04 a MOD-07): se apoya en los eventos del incremento 1. Incluye la reserva temporal, la integración con la pasarela de pagos y la validación del QR.
3. Incremento 3, reventa y comunidad (MOD-08, MOD-09): depende de que ya existan entradas compradas y con QR.

Los requisitos transversales (MOD-00) se construyen en la base común y se verifican en todos los incrementos.

Los procesos estratégicos (suministro, gestión de la calidad, planificación y control del proyecto) y los de apoyo (infraestructura, riesgos, configuración, medición y aseguramiento de la calidad) corren durante todo el proyecto. Al cierre de cada incremento, la evaluación y el control del proyecto (6.3.2) revisan el avance contra el cronograma y actualizan los riesgos.

El workflow de flujo único del Paso 3 muestra el orden de una pasada completa por los 12 procesos. En este modelo, el bloque de los procesos 5 a 10 se recorre tres veces.

## Justificación

1. **Plazo fijo de 6 meses.** El cliente fijó el plazo en la licitación. Entregar por incrementos permite mostrar funcionalidad que ya funciona desde los primeros meses, en vez de esperar hasta el final para ver algo.
2. **Los riesgos más serios se atacan temprano.** La pasarela de pagos, la reserva sin doble venta y la validación del QR son lo más delicado del sistema. Quedan en el incremento 2, a mitad del proyecto, cuando aún hay margen para corregir.
3. **Los requisitos ya están definidos.** La línea base del Paso 2 (35 RF y 17 RNF) está aprobada, por lo que no se necesita un modelo que redescubra requisitos en cada vuelta. Basta con construir por partes lo ya especificado.
4. **Dependencias claras entre módulos.** Los módulos se apoyan unos en otros (cuentas, eventos, reserva, compra, reventa), lo que da un orden natural de construcción.
5. **Equipo de 4 integrantes.** Un equipo pequeño trabaja mejor concentrado en un incremento a la vez que repartido en ramas paralelas.

 **Por qué no otros modelos.**

- *Cascada:* concentraría integración y pruebas al final, con alto riesgo de descubrir los problemas de pagos o de QR demasiado tarde.
- *Iterativo puro o ágil:* se adapta a requisitos que cambian, pero aquí el alcance está contratado y cerrado.
- *Espiral:* añadiría un análisis de riesgos formal por ciclo que excede lo que necesita un proyecto de este tamaño y plazo.

## Diagrama del modelo 

<img width="1402" height="634" alt="TicketGo-Ciclo-de-vida drawio" src="https://github.com/user-attachments/assets/ab7ff9b1-1217-4ad1-80e8-fb430d53bafd" />
