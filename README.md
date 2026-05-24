# Tarea Procesamiento Masivo Java

## Datos del estudiante

**Nombre:** ERICK RUBEN HERNANDEZ CHAVEZ  
**Curso:** Programación III  
**Lenguaje:** Java  
**IDE utilizado:** Apache NetBeans  
**CARNET:** 9941-24-24182

## Descripción del problema

Este proyecto consiste en analizar, corregir y optimizar un programa en Java que procesa una gran cantidad de clientes desde un archivo CSV.
El sistema genera clientes, los carga en memoria y los agrupa en campañas según su segmento, región, ingreso, score y deuda.
El objetivo principal es demostrar cómo una mala elección de estructuras de datos puede afectar el rendimiento de un programa.

## Versión ineficiente

La versión ineficiente utiliza listas para guardar los tipos de campañas y los grupos de clientes.
Para encontrar una campaña, el programa realiza una búsqueda lineal, recorriendo la lista una por una hasta encontrar coincidencias.
Esto provoca que el procesamiento sea más lento cuando existen muchos clientes y varias campañas diferentes.

## Versión optimizada

La versión optimizada utiliza la estructura:
```java
HashMap<String, List<Cliente>> campanias = new HashMap<>();
