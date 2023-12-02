A continuación, se listan las buenas prácticas implementadas para mejorar el consumo de memoria, evitar ANRs (Application Not Responding) y mejorar la accesibilidad en el desarrollo de la aplicación vinilos.

Mejora del Consumo de Memoria:

Utiliza recursos adecuados para cada pantalla y dispositivo (diferentes densidades, tamaños de pantalla, etc.).
Evita la carga de recursos grandes innecesarios.
Utiliza el patrón de reciclaje en listas y rejillas (RecyclerView) para reutilizar vistas y minimizar el uso de memoria.
Libera recursos no utilizados, como bitmaps, cuando ya no son necesarios.
Utiliza WeakReference para evitar retener referencias fuertes a objetos que podrían ser liberados por el recolector de basura.
Se utilizó Android Profiler para analizar el consumo de memoria y detectar posibles fugas.


Evitar ANRs:

Se realizan operaciones intensivas en segundo plano utilizando Coroutines para evitar bloquear el hilo principal.
Divide tareas en pequeñas operaciones y realiza actualizaciones incrementales en la interfaz de usuario para evitar bloqueos prolongados.


Mejora de la Accesibilidad:

Se utilizaron descriptores de contenido adecuadas a las vistas mediante atributos como contentDescription para mejorar la accesibilidad para usuarios con discapacidades visuales.
Se valido que la aplicación sea compatible con lectores el lector de pantalla TalkBack.