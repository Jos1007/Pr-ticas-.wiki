# Entregables y Seguimiento del Proyecto

---

## 1. Documentación Evidencias Sprint Review

### Sprint Review 1
- **Criterios Evaluados:** Creación de `struct Idol`, funciones base (`mostrar`, `ensayar`, `descansar`), control de rangos con `limitar` y paso por referencia (`Idol *`).
- **Resultado:** Aceptado 100%. El código compila sin advertencias y demuestra la modificación exitosa del struct en memoria.

### Sprint Review 2
- **Criterios Evaluados:** Protección contra `NULL` en `colaboracion`, dinámica por turnos con intercambio de punteros, `struct Cancion` e integración opcional en `Idol`.
- **Resultado:** Aceptado 100%. `colaboracion` rechaza referencias nulas o idénticas. `asignar_cancion` administra correctamente punteros compartidos.

### Sprint Review 3
- **Criterios Evaluados:** Estructura `Grupo`, cálculo de `popularidad_total` con bono por vigencia, `cambiar_lider` por direcciones de memoria y recorridos con aritmética de apuntadores (`p++`).
- **Resultado:** Aceptado 100%. Se recorrieron los arreglos sin corchetes `[]` y se validó el vencimiento del bono por vigencia.

### Sprint Review 4
- **Criterios Evaluados:** `dar_concierto`, `mostrar_cancion_lider` anti-fallos, `preparar_presentacion` y demostración de direcciones con `%p`.
- **Resultado:** Aceptado 100%. Ejecución fluida del grupo manteniendo energías en rangos válidos.

---

## 2. Tablero Kanban

### 🟢 Done (Completado)
- [x] **HU-01 a HU-08:** Struct Idol, funciones base y paso por referencia.
- [x] **HU-09 a HU-14:** Colaboración segura, turnos y struct Canción.
- [x] **HU-15 a HU-20:** Struct Grupo, cambio de líder y aritmética de punteros.
- [x] **HU-21 a HU-25:** Conciertos, presentación final y tabla de justificación.
- [x] Diagramas de flujo elaborados a mano.
- [x] Registro de plantillas PSP.

---

## 3. Tabla de Seguimiento y Retrospectiva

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