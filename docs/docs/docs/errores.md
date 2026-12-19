# Errores encontrados y soluciones

## Error 1 — Dirección IP incorrecta

**Problema:**

Los primeros artefactos estaban asociados a una dirección IP diferente de la interfaz utilizada en la red Host-Only.

**Causa:**

Se utilizó inicialmente la dirección de la interfaz NAT de VirtualBox.

**Solución:**

Comprobar las direcciones IP de las interfaces de red antes de realizar las pruebas.

## Error 2 — Puerto ocupado

**Problema:**

El puerto utilizado por el servicio ya estaba ocupado.

**Causa:**

Había una instancia anterior del servicio todavía activa.

**Solución:**

Identificar el proceso que utilizaba el puerto y comprobar su estado antes de iniciar una nueva instancia.

## Error 3 — Navegador diferente al esperado

**Problema:**

La página recibida no era la que se esperaba inicialmente.

**Causa:**

El servidor diferenciaba las peticiones según el navegador utilizado.

**Solución:**

Revisar el comportamiento del servidor y los registros de las peticiones.

## Error 4 — Comando introducido en el terminal incorrecto

**Problema:**

Se intentó ejecutar un comando de una sesión interactiva desde el terminal principal.

**Causa:**

No se tuvo en cuenta la diferencia entre ambos entornos.

**Solución:**

Comprobar primero en qué consola se está trabajando.

## Error 5 — Permisos insuficientes

**Problema:**

Una operación de comprobación de privilegios no pudo completarse.

**Causa:**

La sesión no disponía de los permisos elevados necesarios.

**Solución:**

Documentar los permisos del usuario y las restricciones del sistema.

## Conclusión

Los errores permitieron comprender la importancia de comprobar las interfaces de red, los puertos, los permisos y el contexto de ejecución de cada herramienta.
