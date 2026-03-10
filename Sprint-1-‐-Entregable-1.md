# Capa de Dominio – Implementación del núcleo de negocio

## 1. Contexto del dominio implementado

JESurvivor es una plataforma orientada a supervivencia, comunidad y comercio para usuarios interesados en actividades outdoor, aprendizaje y preparación ante emergencias. Desde la Actividad 1 se definió un dominio compuesto por ocho entidades principales: **Usuario, Producto, KitEspecializado, Orden, Pago, Suscripción, Curso y ReservaKit**. Entre los flujos centrales del sistema se encuentran la compra de productos, la reserva de kits especializados y la suscripción premium.

Para este Entregable 1 se implementó el **50 % del modelo de dominio**, cumpliendo el rango solicitado por la guía del curso, que exige desarrollar entre el **50 % y el 60 %** de las clases propuestas en el diagrama inicial.

## 2. Clases implementadas

Las clases desarrolladas en esta fase fueron:

- **Usuario**
- **Producto**
- **KitEspecializado**
- **ReservaKit**

Estas cuatro clases representan el **50 %** de las ocho entidades planteadas originalmente en el modelo de dominio de JESurvivor. Su selección responde a que soportan uno de los flujos más relevantes del sistema: la **reserva de kits especializados**, el cual conecta la información del usuario, el inventario base del producto, la especialización del kit y la creación formal de la reserva.

## 3. Coherencia con el diseño previo

La implementación respetó la estructura del modelo inicial definido en la Actividad 1:

- **Usuario** conserva los atributos de identificación, nivel de experiencia y ubicación climática.
- **Producto** mantiene los datos básicos del catálogo, como nombre, descripción, precio, tipo, nivel recomendado y stock.
- **KitEspecializado** se implementó como subtipo de **Producto**, respetando la relación de herencia planteada en el diseño original.
- **ReservaKit** conserva la relación con **Usuario** y **KitEspecializado**, así como sus atributos principales de fecha de inicio, fecha de fin y estado.

## 4. Decisiones de modelado

En el nivel de entidad se implementaron tipos de datos adecuados y validaciones básicas, tal como exige el entregable. Entre ellas se incluyen:

- uso de `EmailField` para el correo del usuario,
- campos con `choices` para nivel de experiencia, ubicación climática, tipo de producto, entorno y estado de la reserva,
- validación de precio mayor que cero,
- validación de stock no negativo por tipo de campo,
- validación de fechas de reserva para impedir rangos inconsistentes o fechas pasadas.

Estas validaciones se dejaron en el nivel de dominio y de validadores auxiliares, evitando ubicar lógica de negocio en la capa de presentación.

## 5. Aplicación del patrón Builder

La entidad seleccionada para aplicar **Builder** fue **ReservaKit**, ya que es la más sensible dentro del flujo implementado. Su creación requiere reunir múltiples datos relacionados: usuario, kit, fechas y estado, además de pasar por validaciones mínimas para evitar objetos inconsistentes.

Se implementó `ReservaKitBuilder` con una interfaz fluida que permite construir la reserva paso a paso:

```python
reserva = (
    ReservaKitBuilder()
    .para_usuario(usuario)
    .con_kit(kit)
    .en_fechas(inicio, fin)
    .build()
)
```

El uso de Builder permite:

- construir objetos válidos de manera controlada,
- encapsular validaciones previas a la instancia final,
- mejorar legibilidad del caso de uso,
- evitar inicializaciones incompletas o inconsistentes.

Esta decisión está alineada con el requerimiento del entregable, que exige el uso obligatorio del patrón **Builder** para la entidad más compleja del sistema.

## 6. Separación de responsabilidades

Aunque los modelos contienen validaciones básicas propias del dominio, la lógica compleja del flujo no se deja dentro de ellos. Por decisión arquitectónica, reglas como validación de disponibilidad real, control de solapamiento de reservas, orquestación del caso de uso y notificaciones deben residir en la **Service Layer**, no en `views.py` ni en métodos del modelo ajenos a persistencia. Esta separación responde directamente a la rúbrica del curso, que penaliza la presencia de **Fat Views** y **Fat Models**.

## 7. Estructura de carpetas asociada a esta parte

La implementación de esta sección del proyecto se organizó así:

- `blog/domain/models.py`: entidades del dominio implementadas.
- `blog/domain/validators.py`: validaciones puras y reutilizables.
- `blog/domain/entities.py`: estructura auxiliar para construcción de reserva.
- `blog/domain/builders.py`: implementación de `ReservaKitBuilder`.

Esta distribución favorece bajo acoplamiento y prepara el código para que la capa de aplicación utilice el dominio sin mezclar responsabilidades.

## 8. Conclusión

La capa de dominio implementada en esta fase constituye un avance funcional y coherente con el diseño original de JESurvivor. Se desarrolló el **50 %** de las entidades propuestas, se respetó la relación de herencia y asociación planteada en la Actividad 1, y se aplicó el patrón **Builder** en la entidad más compleja del flujo seleccionado. Con ello, el proyecto queda listo para que la capa de aplicación orqueste el caso de uso y la capa de presentación lo exponga mediante la API y el frontend.