# Módulo: Reserva de Kits Especializados

---

## Problema Inicial

La creación de reservas de kits especializados implicaba:

- Validar fechas  
- Verificar disponibilidad del kit  
- Controlar solapamiento de reservas  
- Enviar notificaciones al usuario  
- Guardar la reserva en base de datos  

Inicialmente, esta lógica podía terminar concentrada en la View, generando:

- Alto acoplamiento  
- Violación de principios SOLID  
- Código difícil de mantener y escalar  

---

## Solución Arquitectónica

Se refactorizó el flujo aplicando:

- Service Layer  
- Builder Pattern  
- Factory Pattern  

Siguiendo principios de Arquitectura Limpia y SOLID.

---

## Service Layer

Se creó **ReservaService** para centralizar la lógica de negocio.

### Responsabilidades:

- Orquestar el flujo de reserva  
- Consultar disponibilidad  
- Invocar Builder  
- Invocar Factory  
- Persistir la reserva  

Esto permite que la View sea ligera y sin lógica de negocio.

---

## Builder Pattern

Se implementó **ReservaBuilder** para construir el objeto `ReservaKit` paso a paso.

### Beneficios:

- Garantiza que la reserva sea válida  
- Encapsula validaciones de negocio  
- Usa Fluent Interface  
- Evita objetos inconsistentes  

### Ejemplo:

```python
reserva = (
    ReservaBuilder()
    .para_usuario(usuario)
    .con_kit(kit)
    .en_fechas(inicio, fin)
    .build()
)
```
## Factory Pattern

Se implementó **NotificadorFactory** para crear el servicio de notificaciones.

### Dependiendo del entorno:

- DEV → MockNotifier  
- PROD → EmailNotifier  

### Beneficios:

- Bajo acoplamiento  
- Fácil cambio de proveedor de notificaciones  
- Cumple Dependency Inversion Principle  

---

## Diagrama de Interacción (Simple)
```
View
  ↓
ReservaService
  ↓
ReservaBuilder → construye objeto válido
  ↓
Reserva.save()
  ↓
NotificadorFactory → Notificador
  ↓
Enviar confirmación
```

---

## Principios SOLID Aplicados

### SRP (Single Responsibility)

Cada clase tiene una única responsabilidad:

- View → manejar request  
- Service → lógica de negocio  
- Builder → construcción válida  
- Factory → creación de dependencias  

---

### OCP (Open/Closed)

Se pueden agregar nuevos notificadores sin modificar el Service.

---

### DIP (Dependency Inversion)

El Service depende de abstracciones creadas por la Factory.

---

## Conclusión

La refactorización permitió:

- Mejor mantenibilidad  
- Bajo acoplamiento  
- Mayor claridad en responsabilidades  
- Preparación para futura escalabilidad o microservicios  

## Diagrama de clases

```mermaid
classDiagram

%% =========================
%% CLASES
%% =========================

class Usuario {
  -id
  -nombre
  -email
  -contraseñaHash
  -nivelExperiencia
  -ubicacionClimatica
  
  +registrarse()
  +iniciarSesion()
  +actualizarPerfil()
  +suscribirsePremium()
  +comprarProducto()
  +reservarKit()
}

class Producto {
  -id
  -nombre
  -descripcion
  -precio
  -tipo
  -nivelRecomendado
  -stock
  
  +actualizarPrecio()
  +esAptoPara(nivelExperiencia)
}

class KitEspecializado {
  -entorno
  -listaItems
  
  +obtenerItems()
  +verificarDisponibilidad()
}

class Orden {
  -id
  -fecha
  -estado
  -total
  -direccionEnvio
  
  +calcularTotal()
  +cambiarEstado()
  +cancelar()
}

class Pago {
  -id
  -monto
  -fecha
  -metodo
  -estado
  
  +procesarPago()
  +confirmarPago()
}

class Suscripcion {
  -id
  -tipo
  -fechaInicio
  -fechaFin
  -estado
  -beneficios
  
  +activar()
  +renovar()
  +cancelar()
}

class Curso {
  -id
  -titulo
  -descripcion
  -nivelDificultad
  -precio
  -duracion
  
  +publicar()
  +actualizarContenido()
}

class ReservaKit {
  -id
  -fechaInicio
  -fechaFin
  -estado
  
  +confirmarReserva()
  +cancelarReserva()
  +verificarMora()
}

%% =========================
%% HERENCIA
%% =========================

Producto <|-- KitEspecializado
ReservaKit --> KitEspecializado


%% =========================
%% RELACIONES
%% =========================

Usuario "1" --> "0..*" Orden
Orden "1" --> "1..*" Producto
Orden "1" --> "1" Pago
Orden "1" --> "1..*" Curso

Suscripcion "1" --> "1..*" Pago
Usuario "1" --> "0..1" Suscripcion

Usuario "0..*" --> "0..*" Curso

Pago "1" --> "1" ReservaKit
Usuario "1" --> "0..*" ReservaKit
```