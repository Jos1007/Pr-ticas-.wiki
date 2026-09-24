# Documento de Diseño (José y Roberto)

## 1. Descripcion General
En este programa armamos una solucion para procesar los eventos de acceso a un servidor. Primero guardamos la secuencia de entradas en arreglos unidimensionales y despues los pasamos a una matriz bidimensional (equipos x tipo de evento) usando funciones modulares y aritmetica de apuntadores para movernos en memoria. Ya al final, revisamos la matriz para clasificar cada computadora como Normal o [SOSPECHOSO].

## 2. Entradas y Salidas
- *Entradas:*
  - equipos[]: Arreglo unidimensional de enteros (int) donde guardamos los IDs de las computadoras.
  - tiposEventos[]: Arreglo unidimensional de caracteres (char) con las claves de los eventos que pasaron:
    - 'C': Acceso correcto
    - 'I': Contraseña incorrecta
    - 'U': Usuario inexistente
    - 'B': Acceso bloqueado
- *Salidas:*
  - Imprimir en pantalla el log de eventos en el orden que fueron llegando.
  - Una tabla con el resumen acumulado por equipo que indica el conteo de eventos, el total general y la clasificacion final.

## 3. Justificacion de la Regla de Decision (X = 3)
Decidimos entre Roberto y yo dejar un valor fijo de X = 3 para aplicar la regla de seguridad. La condicion suma las fallas de "Contraseña incorrecta" e "Usuario inexistente". Si el contador acumulado es mayor a 3 (es decir, 4 o mas intentos fallidos), el programa concidera que hay un intento de ataque por fuerza bruta y marca la PC como [SOSPECHOSO].

## 4. Diagrama de Flujo del Programa

```mermaid
flowchart TD
    A([Inicio]) --> B[Inicializar arreglos de eventos e id de equipos]
    B --> C[Inicializar matriz de resumen en ceros]
    C --> D[Imprimir Log de Eventos]
    
    D --> E[i = 0]
    E --> F{¿i < Total Eventos?}
    
    F -- Sí --> G[Obtener tipo de evento y equipo en i\n'Aritmética de apuntadores']
    G --> H[Llamar a obtenerIndiceEvento\n'Paso por valor']
    H --> I{¿Evento y Equipo válidos?}
    
    I -- Sí --> J[Llamar a actualizarContador\n'Paso por referencia']
    J --> K[i = i + 1]
    I -- No --> K
    K --> F
    
    F -- No --> L[e = 0]
    L --> M{¿e < Total Equipos?}
    
    M -- Sí --> N[Sumar intentos fallidos:\nContraseña Incorrecta + Usuario Inexistente]
    N --> O{¿Intentos Fallidos > X?}
    
    O -- Sí --> P[Clasificar como SOSPECHOSO]
    O -- No --> Q[Clasificar como Normal]
    
    P --> R[Imprimir fila del equipo con su estado]
    Q --> R
    R --> S[e = e + 1]
    S --> M
    
    M -- No --> T([Fin])