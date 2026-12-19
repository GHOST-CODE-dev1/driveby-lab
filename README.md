# Drive-by Lab — Laboratorio de ciberseguridad

## Descripción

Proyecto práctico de laboratorio realizado con Kali Linux y Windows 10 mediante máquinas virtuales.

El objetivo es documentar el funcionamiento de un entorno aislado de pruebas de seguridad informática, incluyendo su configuración, arquitectura, observaciones, incidencias y evidencias.

## Entorno de laboratorio

| Elemento | Descripción |
|---|---|
| Sistema atacante | Kali Linux |
| Sistema de pruebas | Windows 10 |
| Virtualización | VirtualBox |
| Red | Host-Only |
| Dirección de Kali | 192.168.56.101 |
| Dirección de Windows | 192.168.56.103 |

## Estructura del proyecto

- `docs/`: documentación técnica.
- `evidencias/`: capturas y registros del laboratorio.
- `scripts/`: scripts auxiliares de documentación y análisis.

## Documentación

- [Escenario del laboratorio](docs/escenario.md)
- [Cronología de las pruebas](docs/cronologia.md)
- [Errores y soluciones](docs/errores.md)
- [Conclusiones](docs/conclusiones.md)

## Resultados

Durante las pruebas se consiguió:

- Configurar un entorno aislado entre dos máquinas virtuales.
- Comprobar la comunicación entre ambos sistemas.
- Identificar las diferencias de comportamiento entre navegadores.
- Registrar las sesiones y los resultados observados.
- Documentar incidencias y sus soluciones.
- Recopilar evidencias del funcionamiento del laboratorio.

## Seguridad

Este proyecto tiene finalidad educativa y se limita a un entorno virtual controlado y autorizado.

No está destinado a realizar pruebas sobre equipos o sistemas de terceros.

## Autor

Ghost-Code
