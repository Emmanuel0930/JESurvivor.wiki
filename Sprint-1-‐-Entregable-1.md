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

## 9. Capa de Aplicación — Lógica de Negocio y OrquestaciónCapa de Aplicación — Lógica de Negocio y Orquestación
Siguiendo el requerimiento de "Prohibido lógica de negocio en Views o Serializers", se implementó una capa intermedia de servicios que actúa como el cerebro del sistema JESurvivor.

Implementación del Service Layer
Se crearon servicios especializados en blog/Application/services.py para desacoplar la API de las reglas de negocio:

ReservaService: Orquesta el flujo de "Reserva de Kits". Valida disponibilidad atómica (evitando solapamientos de fechas) y utiliza el ReservaKitBuilder de la capa de dominio para garantizar objetos válidos.

CursoService: Gestiona la adquisición de cursos, validando estados de actividad y evitando compras duplicadas antes de persistir en la base de datos.

Patrón Factory (Inversión de Dependencias)
Para el manejo de notificaciones, se implementó el patrón Factory en blog/Application/Factories.py.

NotificadorFactory: Permite que el sistema sea flexible. En entorno de desarrollo (DEV), el sistema usa un MockNotifier (logs); en producción (PROD), cambia automáticamente a EmailNotifier para envíos reales.

Beneficio: El código de negocio no sabe cómo se envía el mensaje, solo sabe que debe enviarse. Esto cumple con el principio Open/Closed de SOLID.

Flujo de Ejecución (Diagrama de Secuencia)
Este diagrama ilustra cómo la Capa de Aplicación coordina a los modelos de la infraestructura:

```mermaid
sequenceDiagram
    participant API(API View)
    participant Service(Service Layer)
    participant Domain(Models/Builder)
    participant Repo as Infraestructura (Repositories)
    participant Fact as Factory (Notifier)

    API->>Service: crear_reserva(datos)
    Service->>Repo: verificar_disponibilidad(kit_id, fechas)
    Repo-->>Service: disponible: true
    Service->>Domain: ReservaKitBuilder().build()
    Domain-->>Service: Instancia de Reserva
    Service->>Repo: guardar(reserva)
    Service->>Fact: get_notifier()
    Fact-->>Service: EmailNotifier
    Service->>Fact: enviar_confirmacion()
    Service-->>API: Resultado (201 Created)
```
Estructura de carpetas (Capa de Aplicación)
blog/Application/services.py: Lógica de orquestación y casos de uso.

blog/Application/Factories.py: Implementación del Factory Pattern.

blog/tests/test_services.py: Pruebas unitarias de la lógica de negocio.


# Capa de Presentación

> **Módulo:** `blog/Presentation/`  
> **Stack:** Django REST Framework (DRF) · drf-spectacular  
> **Alcance:** Interfaz HTTP — enrutamiento, validación de entrada, estructuración de respuestas y semántica de códigos de estado.

---

## Indice de la capa:

1. [Descripción General](#1-descripción-general)
2. [Serializers](#2-serializers)
   - 2.1 [Roles y Responsabilidades](#21-roles-y-responsabilidades)
   - 2.2 [Decisión de Diseño: `Serializer` Plano vs. `ModelSerializer`](#22-decisión-de-diseño-serializer-plano-vs-modelserializer)
   - 2.3 [Serializers de Solicitud vs. Respuesta](#23-serializers-de-solicitud-vs-respuesta)
3. [APIView — Manejo de Solicitudes](#3-apiview--manejo-de-solicitudes)
   - 3.1 [Por qué APIView](#31-por-qué-apiview)
   - 3.2 [Catálogo de Vistas](#32-catálogo-de-vistas)
   - 3.3 [Estrategia de Resolución de Usuario](#33-estrategia-de-resolución-de-usuario)
4. [Semántica de Códigos de Estado HTTP](#4-semántica-de-códigos-de-estado-http)
   - 4.1 [201 Created](#41-201-created)
   - 4.2 [400 Bad Request](#42-400-bad-request)
   - 4.3 [404 Not Found](#43-404-not-found)
   - 4.4 [409 Conflict](#44-409-conflict)
   - 4.5 [Mapeo: Excepción de Dominio → Código HTTP](#45-mapeo-excepción-de-dominio--código-http)
5. [Enrutamiento de URLs](#5-enrutamiento-de-urls)
6. [Documentación OpenAPI](#6-documentación-openapi)
7. [Futuro: Integración con API Gateway](#7-futuro-integración-con-api-gateway)

---

## 1. Descripción General

La Capa de Presentación es el único punto de entrada para todo el tráfico HTTP. Su única responsabilidad es traducir entre el mundo HTTP (solicitudes, respuestas, códigos de estado) y la Capa de Aplicación (llamadas a servicios, excepciones de dominio).

## 2. Serializers

### 2.1 Roles y Responsabilidades

Los serializers se encuentran en [`blog/Presentation/serializers.py`](../blob/main/blog/Presentation/serializers.py) y cumplen tres roles diferenciados:

| Rol | Descripción |
|-----|-------------|
| **Validación de entrada** | Verificar tipos de campo, campos requeridos y restricciones de valor (p. ej., `min_value`) antes de que los datos lleguen a un servicio. |
| **Transformación de datos** | Normalizar los payloads de solicitud crudos en objetos Python tipados (`validated_data`) que consume la Capa de Aplicación. |
| **Estructuración de respuestas** | Definir el contrato exacto de cada respuesta de la API, protegiendo los modelos de dominio internos de quedar expuestos directamente al cliente. |

### 2.2 Decisión de Diseño: `Serializer` Plano vs. `ModelSerializer`

Todos los serializers extienden `rest_framework.serializers.Serializer` en lugar de `ModelSerializer`. Esta es una decisión arquitectónica deliberada, alineada con el modelo de dominio por capas:

- **Desacoplamiento del ORM:** La Capa de Presentación no debe depender de los detalles del esquema de base de datos. `ModelSerializer` acopla la serialización directamente a los campos del modelo Django; una migración de esquema podría alterar silenciosamente el contrato de la API.
- **Contratos explícitos:** Cada campo de cada serializer se declara manualmente, haciendo que el contrato de la API sea visible, revisable y estable independientemente del modelo subyacente.
- **Separación de responsabilidades:** Los modelos de dominio contienen comportamiento de dominio. Los serializers contienen las preocupaciones del límite HTTP. Mezclarlos mediante `ModelSerializer` difumina esta frontera.

```python
# Correcto — contrato explícito y desacoplado
class KitSerializer(serializers.Serializer):
    id = serializers.IntegerField()
    nombre = serializers.CharField()
    precio = serializers.DecimalField(max_digits=10, decimal_places=2)
    stock = serializers.IntegerField()
    nivel_recomendado = serializers.CharField()
    entorno = serializers.CharField()
    lista_items = serializers.ListField(child=serializers.CharField(), allow_empty=True)
```

### 2.3 Serializers de Solicitud vs. Respuesta

Cada endpoint mutante utiliza un **par** de serializers: uno para deserializar la solicitud entrante y otro para serializar la respuesta saliente. Esto refuerza el principio de que la forma de la entrada y la forma de la salida son responsabilidades independientes.

| Par de Serializers | Endpoint |
|---|---|
| `CrearReservaRequestSerializer` / `CrearReservaResponseSerializer` | `POST /reserva/crear/` |
| `VerificarDisponibilidadRequestSerializer` / `VerificarDisponibilidadResponseSerializer` | `POST /reserva/disponibilidad/` |
| `CancelarReservaRequestSerializer` / `CancelarReservaResponseSerializer` | `POST /reserva/cancelar/` |
| `ComprarCursoRequestSerializer` / `ComprarCursoResponseSerializer` | `POST /curso/comprar/` |

Los endpoints de solo lectura (p. ej., `GET /kit/`, `GET /curso/`) usan un único serializer exclusivamente para estructurar la respuesta.

---

## 3. APIView — Manejo de Solicitudes

### 3.1 Por qué APIView

Todas las vistas extienden `APIView` de DRF en lugar de las vistas genéricas de nivel superior (`ListAPIView`, `CreateAPIView`, etc.). Esto proporciona:

- **Control total sobre el ciclo solicitud-respuesta.** Las vistas genéricas automatizan demasiado y oscurecen el mapeo entre excepciones de dominio y códigos de estado HTTP.
- **Manejo explícito de excepciones.** Cada vista captura excepciones de dominio específicas y devuelve exactamente el código de estado correcto. Los manejadores de excepciones predeterminados de las vistas genéricas no comprenden la semántica a nivel de aplicación.
- **Sin suposiciones sobre la fuente de datos.** Las vistas genéricas asumen querysets del ORM. La Capa de Aplicación puede retornar objetos de dominio planos, agregados o resultados computados, ninguno de los cuales encaja en el modelo de queryset.

Cada método `get()` o `post()` sigue el mismo patrón disciplinado:

```
1. Deserializar y validar el cuerpo de la solicitud
2. Resolver el usuario actual
3. Invocar el método de servicio correspondiente
4. Serializar el resultado y retornar una Response tipada
5. Capturar excepciones de dominio y mapearlas a códigos de estado HTTP
```

### 3.2 Catálogo de Vistas

| Clase de Vista | Método | Endpoint | Descripción |
|---|---|---|---|
| `UsuarioActualView` | GET | `/usuario/actual/` | Retorna el perfil del usuario actual resuelto. |
| `ListarKitsView` | GET | `/kit/` | Lista todos los kits de supervivencia disponibles. |
| `CrearReservaView` | POST | `/reserva/crear/` | Crea una reserva de kit. |
| `VerificarDisponibilidadView` | POST | `/reserva/disponibilidad/` | Verifica la disponibilidad de un kit para un rango de fechas. |
| `CancelarReservaView` | POST | `/reserva/cancelar/` | Cancela una reserva pendiente. |
| `ListarReservasUsuarioView` | GET | `/reserva/mis-reservas/` | Lista todas las reservas del usuario actual. |
| `ListarCursosView` | GET | `/curso/` | Lista todos los cursos activos. |
| `ComprarCursoView` | POST | `/curso/comprar/` | Compra un curso para el usuario actual. |

### 3.3 Estrategia de Resolución de Usuario

La función auxiliar `resolver_usuario_actual(request)` en `views.py` implementa una estrategia de resolución de identidad por niveles de prioridad, diseñada para operar en distintos contextos de autenticación sin romper el contrato de la API:

```
Prioridad 1 — Sesión Django / autenticación por token (request.user.is_authenticated)
    ↓ (si no está autenticado)
Prioridad 2 — Cabecera X-User-Id o parámetro de consulta ?usuario_id
    ↓ (si no se proporciona)
Prioridad 3 — Primer usuario en la base de datos (desarrollo / datos semilla)
    ↓ (si la base de datos está vacía)
Prioridad 4 — Usuario demo creado automáticamente (demo@jesurvivor.local)
```

Este diseño aísla la Capa de Presentación del mecanismo de autenticación específico en uso. Cuando se integre un sistema de autenticación real (JWT, OAuth2, propagación de tokens por API Gateway), solo la Prioridad 1 de esta función necesitará modificarse.

---

## 4. Semántica de Códigos de Estado HTTP

Esta capa aplica una semántica estricta para los códigos de estado HTTP. Cada código comunica un significado preciso al cliente y no debe usarse de forma intercambiable.

### 4.1 201 Created

Se retorna cuando un nuevo recurso ha sido creado y persistido exitosamente.

Utilizado por: `CrearReservaView`, `ComprarCursoView`

```python
return Response(response_serializer.data, status=status.HTTP_201_CREATED)
```

Una respuesta `201` siempre incluye un identificador del recurso en el cuerpo (p. ej., `reserva_id`, `compra_id`) para que el cliente pueda referenciar el recurso creado en solicitudes posteriores.

### 4.2 400 Bad Request

Se retorna bajo dos condiciones diferenciadas:

1. **Fallo de validación del serializer** — el payload entrante está mal formado, le faltan campos requeridos o contiene valores que no superan las restricciones a nivel de campo (p. ej., un `kit_id` no entero). DRF lo lanza automáticamente mediante `is_valid(raise_exception=True)`.
2. **Error de valor a nivel de dominio** — el payload es estructuralmente válido pero viola una regla de negocio que el cliente puede corregir (p. ej., `fecha_fin` es anterior a `fecha_inicio`).

```python
request_serializer.is_valid(raise_exception=True)  # 400 automático ante entrada malformada
...
except ValueError as e:
    return Response({"error": str(e)}, status=status.HTTP_400_BAD_REQUEST)
```

### 4.3 404 Not Found

Se retorna cuando la solicitud referencia un recurso que no existe en el sistema. Es disparado exclusivamente por excepciones de dominio (`KitNoEncontrado`, `CursoNoEncontrado`, `ReservaNoEncontrada`) lanzadas por la Capa de Aplicación.

```python
except KitNoEncontrado as e:
    return Response({"error": str(e)}, status=status.HTTP_404_NOT_FOUND)
```

El mensaje de error proviene de la excepción de dominio, que contiene una descripción legible del recurso que no fue encontrado.

### 4.4 409 Conflict

Se retorna cuando la solicitud es válida y el recurso referenciado existe, pero la operación no puede completarse porque violaría una restricción del sistema. Se distingue del `400` en que la entrada del cliente es correcta — es el estado del sistema el que impide la acción.

Escenarios de conflicto actuales:

| Excepción | Condición |
|---|---|
| `KitNoDisponible` | El kit solicitado ya está reservado para el rango de fechas indicado. |
| `ReservaNoCancelable` | La reserva existe pero no se encuentra en un estado que permita su cancelación (p. ej., ya fue cancelada o completada). |
| `CursoYaComprado` | El usuario ya adquirió el curso solicitado. |

```python
except KitNoDisponible as e:
    return Response({"error": str(e)}, status=status.HTTP_409_CONFLICT)
```

### 4.5 Mapeo: Excepción de Dominio → Código HTTP

La siguiente tabla recoge el mapeo completo definido en todas las vistas:

| Excepción de Dominio | Código HTTP | Significado |
|---|---|---|
| `KitNoEncontrado` | `404 Not Found` | El ID del kit no existe. |
| `CursoNoEncontrado` | `404 Not Found` | El ID del curso no existe o el curso está inactivo. |
| `ReservaNoEncontrada` | `404 Not Found` | La reserva no existe o no pertenece al usuario. |
| `KitNoDisponible` | `409 Conflict` | El kit ya está reservado para las fechas solicitadas. |
| `ReservaNoCancelable` | `409 Conflict` | La reserva se encuentra en un estado terminal. |
| `CursoYaComprado` | `409 Conflict` | El usuario ya posee este curso. |
| `ValueError` | `400 Bad Request` | Violación de regla de negocio corregible por el cliente. |
| Serializer inválido | `400 Bad Request` | Campos de solicitud malformados o ausentes. |
| `Exception` no categorizada | `500 Internal Server Error` | Fallo inesperado — no se expone al cliente. |

---

## 5. Enrutamiento de URLs

Las rutas están definidas en [`blog/Presentation/urls.py`](../blob/main/blog/Presentation/urls.py) y se encuentran bajo el prefijo de aplicación `blog/` configurado en la URL de configuración raíz.

```
/usuario/actual/           GET   — Perfil del usuario actual
/kit/                      GET   — Listar kits de supervivencia
/reserva/crear/            POST  — Crear reserva
/reserva/disponibilidad/   POST  — Verificar disponibilidad de kit
/reserva/cancelar/         POST  — Cancelar reserva
/reserva/mis-reservas/     GET   — Historial de reservas del usuario
/curso/                    GET   — Listar cursos activos
/curso/comprar/            POST  — Comprar curso
```

Todos los endpoints siguen una convención de nomenclatura recurso-acción. Las operaciones mutantes se mapean consistentemente a `POST` en lugar de `PUT`/`PATCH`, reflejando la naturaleza orientada a comandos de los servicios de la Capa de Aplicación.

---

## 6. Documentación OpenAPI

Cada vista está anotada con `@extend_schema` de `drf-spectacular`. Estas anotaciones declaran:

- La forma esperada del serializer de solicitud.
- Todos los serializers de respuesta posibles, indexados por código de estado HTTP.
- Una descripción en lenguaje natural del comportamiento del endpoint.
- Un agrupamiento por etiquetas (`usuario`, `reserva`, `curso`) para organizar la interfaz Swagger generada.

```python
@extend_schema(
    request=CrearReservaRequestSerializer,
    responses={
        201: CrearReservaResponseSerializer,
        400: dict,
        404: dict,
        409: dict,
    },
    tags=["reserva"],
    description="Crea una reserva de kit para el usuario actual del dominio.",
)
```

Esto produce una especificación OpenAPI completamente tipada y legible por máquinas, que puede ser consumida directamente por herramientas de API Gateway, generadores de SDK para clientes y sistemas de tipos de frontend.

---

## 7. Futuro: Integración con API Gateway

La Capa de Presentación está arquitecturada para soportar el enrutamiento a través de un **API Gateway** sin necesidad de modificar la lógica de la aplicación. Las siguientes decisiones de diseño facilitan esta transición.

### Manejo de Solicitudes Sin Estado

Ninguna vista almacena estado de sesión. Cada solicitud contiene información suficiente para ser procesada de forma independiente. Esto es un prerrequisito para el escalado horizontal detrás de un gateway (AWS API Gateway, Kong, Azure API Management, etc.).

### Propagación de Identidad por Cabeceras

La función `resolver_usuario_actual` ya lee la identidad del usuario desde la cabecera HTTP `X-User-Id` — el patrón estándar para servicios downstream en una arquitectura fronteada por un gateway. Cuando un API Gateway gestione la autenticación, eliminará las credenciales externas e inyectará una cabecera `X-User-Id` de confianza antes de reenviar la solicitud. La Capa de Presentación consume esta cabecera de forma transparente, sin necesidad de modificación.

```
Cliente ──► API Gateway ──► [autenticación + inyectar X-User-Id] ──► Servicio JESurvivor
```

### Configuración del Gateway Basada en OpenAPI

El esquema OpenAPI generado por drf-spectacular (accesible en `/api/schema/`) puede importarse directamente a las herramientas de API Gateway para configurar automáticamente reglas de enrutamiento, validación de solicitudes y políticas de limitación de tasa, eliminando la configuración manual del gateway.

### Aislamiento de Excepciones de Dominio

Las excepciones de dominio son capturadas y traducidas íntegramente dentro de esta capa. Las capas de Aplicación y Dominio desconocen HTTP. Esto significa que estas capas internas pueden extraerse en microservicios independientes (comunicándose mediante gRPC, colas de mensajes o HTTP interno) sin ningún cambio en su lógica. La Capa de Presentación sería reescrita o reemplazada como un adaptador de gateway ligero, mientras la lógica de negocio permanece intacta.

### Puntos de Integración Previstos

| Aspecto | Estado Actual | Camino de Integración con Gateway |
|---|---|---|
| Autenticación | Fallback por cabecera/sesión en múltiples niveles | El gateway valida JWT e inyecta `X-User-Id` |
| Limitación de tasa | No implementada | Delegada al nivel del gateway |
| Registro de solicitudes | A nivel de aplicación | El gateway captura todo el tráfico entrante y saliente |
| Terminación SSL | Servidor de desarrollo de Django | El gateway gestiona TLS; Django recibe HTTP plano internamente |
| Versionado de la API | Basado en ruta (implícito) | El gateway puede enrutar `/v1/` → servicio actual; `/v2/` → nuevo servicio |
