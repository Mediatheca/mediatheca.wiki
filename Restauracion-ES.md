# Regreso a una versión anterior

> Estado: previsto desde las primeras versiones alfa y beta.

## Objetivo

Las versiones experimentales pueden presentar errores.

El administrador debe poder regresar a una versión
anterior sin reinstalar completamente el servidor.

## Copia de seguridad antes de migrar

Toda migración del esquema de la base de datos
requiere una copia automática, coherente y verificada.

Si la copia falla, la migración no debe comenzar.

## Regreso directo

Se podrá ofrecer un regreso directo cuando
los datos y la configuración sean compatibles
con la versión de destino.

En caso contrario, deberá rechazarse.

## Restauración

Cuando el regreso directo sea imposible,
deberá restaurarse una copia compatible.

Antes de confirmar, el administrador debe conocer
la fecha de la copia, la versión de destino
y el riesgo de perder datos posteriores.

Debe poder cancelar la operación.

Sin una copia compatible, la restauración
debe rechazarse.

## Limitaciones

No se garantiza la compatibilidad universal
de las bases de datos con versiones anteriores.

La prioridad es la integridad de los datos
y una recuperación controlada.

Estos procedimientos se probarán en AMD64 y ARM64
desde las primeras distribuciones alfa y beta.

Los comandos definitivos se documentarán
después de su validación.
