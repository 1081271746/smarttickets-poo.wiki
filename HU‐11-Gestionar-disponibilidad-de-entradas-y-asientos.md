# HU-11 Gestionar disponibilidad de entradas y asientos

## Historia de Usuario

**Como** sistema SmartTickets,  
**quiero** actualizar automáticamente la disponibilidad de entradas y asientos,  
**para** mantener la consistencia de la información durante el proceso de compra.

## Descripción

El sistema permitirá gestionar automáticamente el estado de los asientos y la disponibilidad de entradas cuando un usuario realiza una compra o se aprueba un pago.

## Criterios de aceptación

- La disponibilidad de entradas debe disminuir después de una compra.
- El asiento debe cambiar a estado reservado durante el proceso de compra.
- Si el pago es aprobado, el asiento debe cambiar a ocupado.
- El sistema debe evitar inconsistencias en la disponibilidad.
- No deben permitirse reservas duplicadas.

## Prioridad

Alta

## Estado

Completada

## Sprint

Sprint 3