## Practica Programacion Dinámica

Nombre: Martin Amaya

Fecha: 15/07/2026

### Algoritmo

Tecnica: BackTracking.

Para conectar el inicio con el objetivo final, esta implementación utiliza búsqueda con retroceso. El sistema verifica progresivamente hacia dónde moverse guiándose por los cuatro puntos cardinales. Si el camino actual resulta estar cerrado, la lógica retrocede sobre sus propios pasos para intentar ramificaciones diferentes, repitiendo este ciclo hasta alcanzar el éxito.

### Control de Posiciones Visitadas:

Estructura: LinkedHashSet.

Descripcion: Para no visitar un mismo punto más de una vez y quedar atrapado en un bucle, el algoritmo guarda cada nodo transitado dentro de esta agrupación. De este modo, se asegura un recorrido eficiente y se respeta de manera estricta el historial temporal de los movimientos.

### Almacenamiento de la Ruta

Estructura: ArrayList.

Descripcion: El control de la trayectoria provisional recae sobre un ArrayList, dada su variedad para apilar y desapilar datos en operaciones recursivas. Como resultado final de la ejecución, esta lista retiene estrictamente aquellas ubicaciones que componen el trayecto válido hacia el objetivo.

