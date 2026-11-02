# Wiki del Proyecto: Manager K-Pop

¡Bienvenido a la documentación oficial del sistema **Manager K-Pop**!

Este proyecto es una aplicación desarrollada en C puro para administrar de forma eficiente integrantes (idols), canciones y grupos de K-Pop, aplicando conceptos avanzados de **gestión de memoria**, **punteros**, **aritmética de apuntadores** y **validaciones de seguridad anti-NULL**.

---

## Índice de Contenidos

1. [Página: Diagramas y PSP](Diagramas-y-PSP)
   - Diagramas de flujo de algoritmos clave elaborados a mano.
   - Plantilla de estimación de tamaño (LOC) y tiempo (PSP).
2. [Página: Entregables y Seguimiento](Entregables-y-Seguimiento)
   - Documentación de Evidencias de Sprint Review (Sprint 1 al 4).
   - Tablero Kanban del proyecto.
   - Tabla de seguimiento de puntos y Retrospectiva del equipo.

---

## Estructura del Código Base (`manager.c`)

El programa unifica las siguientes entidades y funciones principales:

- **Estructuras:** `Cancion`, `Idol`, `Grupo`.
- **Sprint 1 (Gestión Básica):** `mostrar`, `limitar`, `ensayar`, `descansar`, `esta_activa`.
- **Sprint 2 (Seguridad & Punteros):** `colaboracion`, intercambio por turnos, `asignar_cancion`.
- **Sprint 3 (Aritmética de Apuntadores):** `popularidad_total`, `cambiar_lider`, `mostrar_grupo`, `contar_activas`, `idol_mas_cansada`.
- **Sprint 4 (Reto Final):** `dar_concierto`, `mostrar_cancion_lider`, `preparar_presentacion`, demostración de direcciones `%p`.
