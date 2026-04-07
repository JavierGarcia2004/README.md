# Sistema de Auditoría Fintech

## Descripción

Este proyecto es un sistema para procesar y guardar transacciones de una
fintech.\
La idea principal es que los datos no se puedan modificar
(inmutabilidad), que sean seguros (ACID) y que se puedan revisar en
auditorías.

------------------------------------------------------------------------

## Cómo funciona

El sistema sigue estos pasos:

-   Ingesta de datos\
-   Validación\
-   Almacenamiento\
-   Procesamiento\
-   Guardado final\
-   Generación de reportes

------------------------------------------------------------------------

## Tecnologías usadas

-   Delta Lake\
-   Apache Spark\
-   PostgreSQL\
-   Python\
-   Docker\
-   Git

------------------------------------------------------------------------

## Requisitos

Necesitas tener instalado:

-   Python\
-   Docker\
-   Git\
-   Spark\
-   PostgreSQL

------------------------------------------------------------------------

## Instalación

git clone https://github.com/usuario/proyecto-fintech.git cd
proyecto-fintech docker-compose up -d

------------------------------------------------------------------------

## Uso

El sistema procesa datos de esta forma:

1.  Se reciben las transacciones\
2.  Se validan\
3.  Se guardan en bruto\
4.  Se procesan\
5.  Se guardan en la base de datos\
6.  Se generan reportes

------------------------------------------------------------------------

## Estructura

/ingestion /processing /storage /api /docs

------------------------------------------------------------------------

## Objetivo

-   Mantener datos seguros\
-   No permitir cambios en registros\
-   Poder hacer auditorías\
-   Generar reportes mensuales

------------------------------------------------------------------------

## Notas

Se usó un modelo en cascada porque los requisitos no cambian y todo está
definido desde el inicio.
