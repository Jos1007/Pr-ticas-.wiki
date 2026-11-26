# Requerimientos del Sistema — Refugio de Supervivientes

## 1. Visión General y Alcance
Sistema en lenguaje C para administrar un refugio de supervivientes, sus recursos básicos, el historial de acontecimientos por día, las expediciones, los eventos aleatorios y la persistencia segura de la partida.

---

## 2. Requerimientos Funcionales Implementados (HU-01 a HU-13)

### HU-01: Inicialización del Refugio
* **Descripción:** Inicializar el estado del refugio sin variables globales, estableciendo el día inicial en `1`, los arreglos dinámicos en `NULL` y sus contadores en `0`.
* **Criterios de aceptación:** El refugio inicia limpio y listo para operar sin dependencias de estado global.

### HU-02: Registrar Superviviente
* **Descripción:** Permitir el alta de un superviviente solicitando nombre, edad, habilidad especial y salud (`0` a `100`).
* **Criterios de aceptación:**
  * Rechaza nombres o habilidades vacías.
  * Rechaza edades menores o iguales a `0`.
  * Rechaza valores de salud fuera del rango `0–100`.
  * Amplía dinámicamente la capacidad de la lista mediante `malloc`/`realloc` y registra el ingreso en el historial.

### HU-03: Listar Supervivientes
* **Descripción:** Mostrar en consola la lista numerada de supervivientes con su nombre, edad, habilidad especial y salud.
* **Criterios de aceptación:** Si no hay supervivientes registrados, informa que no hay registros disponibles.

### HU-04: Valores Iniciales y Consulta de Recursos
* **Descripción:** Definir los recursos iniciales del refugio (`Agua: 100`, `Comida: 100`, `Medicamentos: 50`, `Municiones: 30`) y permitir consultarlos en cualquier momento.
* **Criterios de aceptación:** Muestra los cuatro recursos con sus cantidades actuales sin alterar su valor.

### HU-05: Modificar Recursos (Entradas y Salidas)
* **Descripción:** Permitir registrar entradas (`cantidad > 0`) o salidas (`cantidad < 0`) sobre agua, comida, medicamentos o municiones.
* **Criterios de aceptación:**
  * Rechaza cantidades iguales a `0` o tipos de recurso inválidos.
  * Impide salidas mayores a la cantidad disponible para evitar saldos negativos.

### HU-06: Historial de Acontecimientos
* **Descripción:** Mantener un arreglo dinámico con los eventos ocurridos en el refugio, asociando cada registro con el día actual y permitiendo consultarlo.
* **Criterios de aceptación:**
  * Crece dinámicamente conforme se registran acontecimientos.
  * Muestra cada evento con el formato `Dia X: <descripcion>` o avisa si el historial está vacío.

### HU-07: Dar de Baja a un Superviviente
* **Descripción:** Eliminar de la lista a un superviviente buscando por nombre exacto, compactando los elementos restantes y ajustando la memoria dinámica.
* **Criterios de aceptación:**
  * Si no existe o la lista está vacía, no modifica el estado.
  * Al dar de baja, libera o reduce la capacidad si corresponde y registra la baja en el historial.

### HU-08: Simular Expedición
* **Descripción:** Enviar a un superviviente disponible (con `salud > 0`) a una expedición consumiendo `5` municiones para obtener `20` de agua, `20` de comida y `10` de medicamentos, aplicando `20` puntos de daño de salud al explorador.
* **Criterios de aceptación:**
  * Si no hay supervivientes con `salud > 0` o no alcanzan las municiones, la expedición no se realiza.
  * Si la salud del explorador queda en `0` tras el daño, existe un `25%` de probabilidad de que desaparezca y se dé de baja registrando el evento.

### HU-09: Pérdida de Recursos
* **Descripción:** Registrar pérdidas controladas de un recurso (`cantidad > 0`) asegurando que nunca quede por debajo de `0`.
* **Criterios de aceptación:** Descuenta como máximo lo disponible, normaliza a `0` si es necesario y registra la pérdida en el historial.

### HU-10: Guardar Partida de Forma Segura
* **Descripción:** Persistir supervivientes, día actual, recursos e historial en archivos binarios (`save_supervivientes.dat`, `save_recursos.dat`, `save_eventos.dat`) usando archivos temporales y renombrado.
* **Criterios de aceptación:** Si falla la escritura o el cierre de algún archivo temporal, limpia los temporales y evita dejar guardados corruptos o a medias.

### HU-11: Cargar Partida y Recuperación ante Errores
* **Descripción:** Cargar los datos guardados al iniciar el programa validando rangos, longitudes de cadenas y consistencia estructural.
* **Criterios de aceptación:**
  * Si no existen archivos de guardado, inicia un refugio limpio en el día `1`.
  * Si hay archivos incompletos, corruptos o fuera de rango, aborta la carga corrupta y reinicia un refugio limpio.

### HU-12: Eventos Aleatorios
* **Descripción:** Disparar uno de cinco eventos aleatorios al seleccionar la opción correspondiente, manteniendo los recursos no negativos:
  1. Llegada de un médico (`Dr. Silva`, 36 años, `Medico`, salud `85`).
  2. Ataque de la horda (pérdida de `6` municiones y `5` medicamentos).
  3. Robo de comida (pérdida de `15` comida).
  4. Hallazgo de mochila (`+15` agua, `+15` comida, `+10` medicamentos).
  5. Apagón (`Se fue la luz`: guarda y recarga la partida).
* **Criterios de aceptación:** Cada evento ejecuta su efecto, registra en el historial y asegura recursos `>= 0`.

### HU-13: Liberación de Memoria
* **Descripción:** Liberar toda la memoria asignada dinámicamente (`lista` e `historial`) al finalizar el programa y dejar los punteros en `NULL`.
* **Criterios de aceptación:** No quedan fugas de memoria ni punteros colgantes al salir de la aplicación.

---

## 3. Requerimientos Funcionales Pendientes / Siguientes (HU-14 en adelante)

### HU-14: Avance Explícito de Día y Consumo Diario
* **Descripción:** Contar con una acción dedicada para avanzar de día (separada o complementaria de las expediciones) aplicando consumo diario de agua y comida según la población activa.
* **Criterios de aceptación:** Incrementa `dia_actual`, descuenta suministros sin caer en negativos y deja constancia en el historial.

### HU-15: Curación y Recuperación de Supervivientes
* **Descripción:** Permitir usar medicamentos para recuperar puntos de salud de un superviviente herido.
* **Criterios de aceptación:** Consume medicamentos disponibles, aumenta la salud sin superar `100` y registra el evento.

### HU-16: Búsqueda y Filtrado de Supervivientes / Eventos
* **Descripción:** Consultar supervivientes por nombre o habilidad, o filtrar el historial de acontecimientos por número de día.
* **Criterios de aceptación:** Devuelve coincidencias claras o informa si no hay resultados para el criterio indicado.

### HU-17: Exportación de Reporte Legible
* **Descripción:** Exportar un resumen en texto plano (`.txt`) con el estado actual del refugio, supervivientes, recursos e historial.
* **Criterios de aceptación:** Genera el archivo de reporte sin alterar los archivos binarios de guardado (`.dat`).

---

## 4. Requerimientos No Funcionales y Reglas Técnicas
* **Estándar y portabilidad:** Código en C estándar compatible con compiladores como `gcc` en Windows/Linux.
* **Seguridad en entrada/salida:** Uso de `fgets` y validación estricta de enteros para evitar desbordamientos de búfer o bloqueos por entradas inválidas.
* **Integridad de datos:** Validación de punteros nulos, límites de arreglos y normalización de cantidades no negativas.
* **Control de versiones:** Mantener el código fuente organizado en carpetas por práctica/módulo (como `practica3/practica.c`) y documentado en la Wiki.

---

## 5. Reflexiones del Equipo

### Integrante 1 (Jos1007)
Trabajar en este proyecto me ayudó a consolidar el manejo de estructuras en C, memoria dinámica (`malloc`, `realloc` y `free`) y persistencia segura en archivos binarios mediante temporales y renombrado para evitar datos corruptos. También aprendí a resolver conflictos en Git y mantener el código organizado en el repositorio para facilitar la colaboración y el seguimiento de cambios.

### Integrante 2 ([Nombre del integrante 2])
*[Espacio para agregar la reflexión del segundo integrante]*

### Integrante 3 ([Nombre del integrante 3])
*[Espacio para agregar la reflexión del tercer integrante]*