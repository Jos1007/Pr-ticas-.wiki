# Diagramas de Flujo y Estimación PSP

---

## 1. Diagramas de Flujo (Lógica de Programación)

En esta sección se presentan los diagramas de flujo elaborados a mano para las cuatro funciones principales del sistema:

1. **`colaboracion(a, b)`:** Validación de punteros `NULL`, verificación de idéntica instancia y cálculo limitado de popularidad/energía.
2. **`dar_concierto(g)`:** Ciclo con aritmética de apuntadores para aplicar la fórmula de fans, descontar energía y reducir la vigencia de canciones compartidas.
3. **`cambiar_lider(g, nueva)`:** Verificación estricta por dirección de memoria dentro de los miembros activos del grupo.
4. **`idol_mas_cansada(g)`:** Algoritmo de búsqueda que retorna el puntero modificable a la integrante con menor energía.



<img width="721" height="1600" alt="WhatsApp Image 2026-11-01 at 21 44 38 (3)" src="https://github.com/user-attachments/assets/fdc6882f-43d5-41b5-a4ed-69beff8cdd57" />

<img width="1204" height="1600" alt="WhatsApp Image 2026-11-01 at 21 44 38 (2)" src="https://github.com/user-attachments/assets/d4ab905d-97a5-4004-8478-c021c79a7d7d" />



<img width="721" height="1600" alt="WhatsApp Image 2026-11-01 at 21 44 38 (3)" src="https://github.com/user-attachments/assets/d519bebc-609b-40ee-96ad-4e7a8ee7546f" />

<img width="1204" height="1600" alt="WhatsApp Image 2026-11-01 at 21 44 38 (2)" src="https://github.com/user-attachments/assets/f30b2cf5-e424-4bd8-8bb8-4c142d104851" />



## 2. Plantilla PSP (Estimación de Tamaño y Tiempo)


## 1. Estimación de Tamaño de Proxys (Funciones o Métodos)

| Proxy (Función o Método) | Tipo | Tamaño Estimado | LOC |
| :--- | :--- | :--- | :--- |
| `mostrar()` | I/O | S | 12.06 |
| `limitar()` | Lógicos | S | 10.98 |
| `ensayar()` | Cálculo | S | 5.13 |
| `descansar()` | Cálculo | S | 5.13 |
| `esta_activa()` | Lógicos | VS | 7.55 |
| `colaboracion()` | Lógicos | M | 15.89 |
| `asignar_cancion()` | Datos | S | 4.79 |
| `popularidad_total()` | Lógicos | S | 10.98 |
| `cambiar_lider()` | Lógicos | M | 15.89 |
| `mostrar_grupo()` | I/O | M | 16.15 |
| `contar_activas()` | Lógicos | S | 10.98 |
| `idol_mas_cansada()` | Lógicos | M | 15.89 |
| `dar_concierto()` | Lógicos | L | 23.25 |
| `mostrar_cancion_lider()` | I/O | S | 12.06 |
| `preparar_presentacion()` | Lógicos | M | 15.89 |
| `main()` | Lógicos | VL | 33.83 |
| **LOC TOTALES** | | | **216.45** |

---

## 2. Estimación de Tiempo de Desarrollo

| Proxy (Función o Método) | Tamaño | Esfuerzo (LOC/Hr) | Tiempo |
| :--- | :--- | :--- | :--- |
| `mostrar()` | 12.06 | 30 | 0.4 horas |
| `limitar()` | 10.98 | 22 | 0.5 horas |
| `ensayar()` | 5.13 | 25 | 0.2 horas |
| `descansar()` | 5.13 | 25 | 0.2 horas |
| `esta_activa()` | 7.55 | 22 | 0.3 horas |
| `colaboracion()` | 15.89 | 22 | 0.7 horas |
| `asignar_cancion()` | 4.79 | 20 | 0.2 horas |
| `popularidad_total()` | 10.98 | 22 | 0.5 horas |
| `cambiar_lider()` | 15.89 | 22 | 0.7 horas |
| `mostrar_grupo()` | 16.15 | 30 | 0.5 horas |
| `contar_activas()` | 10.98 | 22 | 0.5 horas |
| `idol_mas_cansada()` | 15.89 | 22 | 0.7 horas |
| `dar_concierto()` | 23.25 | 22 | 1.1 horas |
| `mostrar_cancion_lider()` | 12.06 | 30 | 0.4 horas |
| `preparar_presentacion()` | 15.89 | 22 | 0.7 horas |
| `main()` | 33.83 | 22 | 1.5 horas |
| **TIEMPO TOTAL** | | | **9.1 horas** |

# PSP: Tablas de Referencia Estándar para Lenguaje C

## 1. Tamaño de Objeto de C en LOC/Método

| Categoría | VS (Very Small) | S (Small) | M (Medium) | L (Large) | VL (Very Large) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cálculo** | 2.34 | 5.13 | 11.25 | 24.66 | 54.04 |
| **Datos** | 2.60 | 4.79 | 8.84 | 16.31 | 30.09 |
| **I/O** | 9.01 | 12.06 | 16.15 | 21.62 | 28.93 |
| **Lógicos** | 7.55 | 10.98 | 15.89 | 23.25 | 33.83 |
| **Configuración** | 3.88 | 5.04 | 6.56 | 8.53 | 11.09 |
| **Texto** | 3.75 | 8.00 | 17.07 | 36.41 | 77.66 |

---

## 2. Estimación de Tiempo de Desarrollo en C (Esfuerzo LOC/Hora)

| Categoría | LOC / Hr |
| :--- | :--- |
| **Cálculo** | 25 |
| **Datos** | 20 |
| **I/O** | 30 |
| **Lógicos** | 22 |
| **Configuración** | 30 |
| **Texto** | 23 |
# PSP: Guía de Clasificación de Funciones

### 1. Cálculo
- Funciones que realizan cálculos matemáticos o algoritmos complejos.
- Rutinas que involucran operaciones aritméticas intensivas.
- Lógica de procesamiento numérico.

### 2. Datos
- Funciones relacionadas con la gestión y manipulación de datos.
- Operaciones de lectura y escritura en estructuras de datos.
- Funciones que acceden a bases de datos o manejan archivos de datos.

### 3. I/O (Entrada/Salida)
- Funciones encargadas de la interacción con dispositivos de entrada y salida, entrada de usuario y salida de resultados.
- Rutinas que manejan la comunicación con periféricos o interfaces externas.

### 4. Lógicos
- Funciones que implementan lógica de control de flujo, como instrucciones condicionales (`if-else`), bucles (`for`, `while`), y casos de conmutación (`switch-case`).
- Rutinas que gestionan estados o controlan el flujo del programa.

### 5. Configuración
- Funciones relacionadas con la configuración y ajuste de parámetros.
- Procesos de inicialización y configuración del sistema.
- Rutinas de configuración de aplicaciones.

### 6. Texto
- Funciones que manejan cadenas de caracteres y procesamiento de texto.
- Operaciones de manipulación de cadenas, búsqueda y reemplazo.
- Funciones de análisis de texto y generación de informes.
