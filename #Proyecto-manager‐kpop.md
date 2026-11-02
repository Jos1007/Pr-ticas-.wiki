# Entregables del Proyecto Manager K-Pop

---

## 1. Documentación de Evidencias - Sprint Reviews

### Sprint Review 1
- **Criterios Evaluados:** Definición de `struct Idol`, funciones base (`mostrar`, `ensayar`, `descansar`, `esta_activa`), control de rangos con `limitar` y paso por referencia (`Idol *`).
- **Resultado:** Aceptado 100%. El código compila sin advertencias y demuestra la modificación exitosa del struct en memoria.

### Sprint Review 2
- **Criterios Evaluados:** Protección contra `NULL` en `colaboracion`, dinámica por turnos con intercambio de punteros, `struct Cancion` e integración opcional en `Idol`.
- **Resultado:** Aceptado 100%. `colaboracion(&jennie, &jennie)` y `colaboracion(NULL, &rose)` devuelven 0 sin fallar. `asignar_cancion` administra correctamente punteros compartidos y nulos.

### Sprint Review 3
- **Criterios Evaluados:** Estructura `Grupo`, cálculo de `popularidad_total` con bono por vigencia, `cambiar_lider` por direcciones de memoria y recorridos con aritmética de apuntadores (`p++`).
- **Resultado:** Aceptado 100%. Se recorrieron los arreglos sin corchetes `[]` y se validó que al vencer la vigencia la canción deja de sumar bonus.

### Sprint Review 4
- **Criterios Evaluados:** `dar_concierto`, `mostrar_cancion_lider` con verificaciones anti-`NULL`, `preparar_presentacion` y demostración de direcciones con `%p`.
- **Resultado:** Aceptado 100%. Ejecución fluida del grupo manteniendo energías en rangos válidos.

---

## 2. Plantillas PSP (Personal Software Process)

*Nota: Consultar el archivo adjunto `PSP_1_Estimacion_Manager_Grupo_Musical.docx` para ver el registro detallado de estimación de tiempos y defectos.*

- **Tiempo Estimado Total:** 8 horas
- **Tiempo Real Total:** 7.5 horas
- **Fase con mayor atención:** Implementación de punteros y aritmética de direcciones (Sprint 3 y 4).

---

## 3. Diagramas de Flujo
*(Las fotos de los diagramas de flujo elaborados a mano para `colaboracion`, `dar_concierto`, `cambiar_lider` e `idol_mas_cansada` se encuentran adjuntas en la entrega física / imágenes de esta wiki).*

---

## 4. Tablero Kanban

### 🔴 To Do (Por Hacer)
- *(Ninguna tarea pendiente)*

### 🟡 In Progress (En Proceso)
- *(Ninguna tarea en proceso)*

### 🟢 Done (Completado)
- [x] **HU-01 a HU-08:** Struct Idol, funciones base y paso por referencia.
- [x] **HU-09 a HU-14:** Colaboración segura, turnos y struct Canción.
- [x] **HU-15 a HU-20:** Struct Grupo, cambio de líder y aritmética de punteros.
- [x] **HU-21 a HU-25:** Conciertos, presentación final y tabla de justificación.
- [x] Elaboración de diagramas de flujo a mano.
- [x] Llenado de plantillas PSP.

---

## 5. Tabla de Seguimiento y Retrospectiva

### Seguimiento de Sprints

| Sprint | Puntos Comprometidos | Puntos Entregados | Estado |
| :--- | :--- | :--- | :--- |
| **Sprint 1** | 16 pts | 16 pts | Completado |
| **Sprint 2** | 16 pts | 16 pts | Completado |
| **Sprint 3** | 18 pts | 18 pts | Completado |
| **Sprint 4** | 18 pts | 18 pts | Completado |
| **Total** | **68 pts** | **68 pts** | **100% Exitoso** |

### Retrospectiva
- **¿Qué salió bien?:** La validación constante de punteros `NULL` previo al acceso con `->` garantizó la estabilidad del programa.
- **¿Qué se dificultó?:** La sintaxis de desreferenciación y aritmética de punteros (`*(g->miembros + i)` vs `g->miembros + i`).
- **Acuerdos del equipo:** Documentar las firmas con `const` desde el inicio para evitar refactorizaciones extensas al final.