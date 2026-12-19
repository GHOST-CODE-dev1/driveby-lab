# Escenario del laboratorio

## 1. Objetivo

El objetivo fue construir un entorno de pruebas de seguridad informática utilizando dos máquinas virtuales conectadas mediante una red Host-Only.

## 2. Arquitectura

Se utilizaron dos máquinas virtuales:

| Máquina | Sistema operativo | Dirección IP | Función |
|---|---|---|---|
| Kali Linux | Linux | 192.168.56.101 | Máquina de pruebas |
| Windows 10 | Windows | 192.168.56.103 | Máquina de destino |

## 3. Configuración de red

La red utilizada fue Host-Only, con el rango:

`192.168.56.0/24`

Esta configuración permite la comunicación entre las máquinas virtuales sin exponer directamente el laboratorio a la red externa.

## 4. Herramientas utilizadas

- VirtualBox.
- Kali Linux.
- Windows 10.
- Metasploit Framework.
- Python 3.

## 5. Observaciones

Se comprobó la comunicación entre las máquinas y se registraron las diferencias de comportamiento de los navegadores utilizados durante las pruebas.
