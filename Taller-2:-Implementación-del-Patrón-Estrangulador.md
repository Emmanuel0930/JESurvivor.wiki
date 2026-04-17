# Implementación del Patrón Estrangulador

## Matriz de Decisión y Selección

| Módulo | Consumo | Frecuencia Cambio | Acoplamiento | Decisión |
|------------------------|--------------------------|------------|---------|---------|
| Usuario | Baja | Baja | Alta | Mantener |
| Productos / Kits | Media | Baja | Alta | Mantener |
| Cursos / Compras | Baja | Media | Alta | Mantener |
| Reservas de Kit | Media/Alta | Alta | Media | Estrangular |

## Justificación

El módulo de reservas de kits fue seleccionado para ser estrangulado debido a que concentra la mayor parte de la lógica de negocio del sistema, incluyendo validaciones de fechas, disponibilidad de stock y compatibilidad entre el usuario y el kit.

Este módulo presenta una alta frecuencia de cambio, ya que las reglas de negocio pueden evolucionar (por ejemplo, nuevas condiciones de reserva o validaciones más complejas).

Además, aunque depende de entidades como Usuario y KitEspecializado, su acoplamiento es moderado, ya que opera principalmente sobre datos, lo que permite exponer esta lógica mediante una API REST en un microservicio Flask.

La extracción de este módulo permitirá aislar la lógica crítica del sistema, mejorar la escalabilidad y evitar sobrecargar el monolito Django.

## Solución arquitectonica


