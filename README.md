# Proyecto 4: Análisis de embudo y retención para MercadoLibre

## Descripción
Análisis del comportamiento de los usuarios de MercadoLibre en 10 países de Latinoamérica durante 2025, hecho con **SQL** (PostgreSQL). Responde dos preguntas de negocio:
1. **Embudo de conversión:** ¿en qué paso del embudo (vista de página → compra) se pierde la mayor proporción de usuarios, y cómo varía por país?
2. **Retención:** ¿qué tan bien se retiene a los usuarios en D7, D14, D21 y D28, por cohorte de registro y por país?

**Periodos analizados:** embudo del 01/01/2025 al 31/08/2025. Retención de usuarios registrados entre el 01/01/2025 y el 01/06/2025 (cohortes mensuales de enero a mayo).

## Metodología
- Consultas SQL con CTEs (`WITH`), `LEFT JOIN`, `DATE_TRUNC` y `TO_CHAR` para armar las cohortes mensuales, y `CASE WHEN` con `NULLIF` para calcular porcentajes acumulados sin errores de división.
- Conversión paso a paso: cada etapa dividida entre la anterior, a nivel global y por país.
- Retención acumulada: un usuario cuenta en D7, D14, D21 o D28 si estuvo activo ese día o después. Cada porcentaje se calcula sobre el tamaño de su cohorte.
- Comparación por cohorte mensual y por país.

## Hallazgos: embudo de conversión
- Solo el **1.25%** de los usuarios que ingresan completa una compra.
- La mayor caída está entre `select_item` y `add_to_cart`: solo el **14.3%** agrega el producto al carrito (se pierde el 85.7%).
- En 8 de los 10 países la mayor pérdida ocurre en ese mismo paso, con valores entre 77.6% (Chile) y 88.3% (Argentina). Uruguay es el de menor pérdida en ese paso (72.2%), pero pierde el 80% entre `add_to_cart` y `begin_checkout`.
- En los pasos finales hay diferencias por país (por ejemplo, en Ecuador y Colombia nadie completa la compra tras llegar al pago), pero los volúmenes son pequeños y los datos son indicativos, no concluyentes.

## Hallazgos: retención
- Promedio de retención acumulada: **86.8%** en D7, **55.5%** en D14, **24.9%** en D21 y **2.7%** en D28.
- Las cohortes de enero a mayo se comportan de forma muy similar (variaciones de 1 a 3 puntos, sin tendencia clara). La de abril es la más débil en D14 (53.9%), D21 (23.0%) y D28 (2.0%).
- La forma de la curva es la misma en los 10 países: D7 entre 79% y 87%, D14 entre 47% y 56%, D21 entre 19% y 26%, y D28 entre 1.6% y 3.2%. México se ubica en la parte alta; Bolivia tiene la menor retención en D14 y D21.
- Nota: la comparación por país considera la actividad registrada hasta el 31/08/2025, por lo que incluye cohortes recientes con poco tiempo de observación; sus valores quedan algo por debajo de los promedios por cohorte.

## Recomendaciones
1. **Priorizar la etapa `select_item` → `add_to_cart`:** mejorar la página de producto (precio, costo de envío, reseñas, visibilidad del botón de agregar al carrito) y validar con una prueba A/B. Al estar al inicio del embudo, cualquier mejora se transmite a las etapas siguientes.
2. **Reactivar usuarios entre las semanas 2 y 4:** recordatorios, ofertas personalizadas o contenido basado en lo que el usuario ya vio, validado con pruebas A/B. Bolivia podría servir como piloto y México como referencia.
3. **Validar el tamaño de muestra por país** y revisar qué pudo ocurrir en abril antes de priorizar un mercado.

## Qué aprendí del comportamiento del usuario
El usuario explora mucho pero compra poco: el interés está, la intención de compra no. Quien decide comprar, en general avanza, así que el checkout no parece ser el principal obstáculo. Además, el usuario se va rápido: la mayoría deja de volver durante el primer mes. El patrón se repite entre cohortes y países, lo que apunta al producto y su propuesta de valor, no a un mes o mercado específico.

## Herramientas
SQL (PostgreSQL): CTEs, JOINs, agregaciones condicionales y funciones de fecha.
