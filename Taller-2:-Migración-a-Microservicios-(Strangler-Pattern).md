# Migración a Microservicios (Strangler Pattern)

## Contexto

En este taller aplicamos el **Patrón Estrangulador (Strangler Fig Pattern)** para migrar de forma incremental el módulo de **Reservas de Kit** del monolito Django hacia un microservicio independiente en Flask.

---

## Matriz de Decisión y Selección

| Módulo            | Consumo CPU/Mem | Frecuencia de Cambio | Acoplamiento con BD | Decisión              |
|-------------------|-----------------|----------------------|---------------------|-----------------------|
| Usuario           | Baja            | Baja                 | Alta                | Mantener en Django    |
| Productos / Kits  | Media           | Baja                 | Alta                | Mantener en Django    |
| Cursos / Compras  | Baja            | Media                | Alta                | Mantener en Django    |
| **Reservas de Kit** | **Media-Alta** | **Alta**             | **Media**           | **→ Estrangular (Flask)** |

## Justificación de la Elección

El módulo de **Reservas de Kit** fue seleccionado como candidato a estrangular por las siguientes razones técnicas:

1. **Alta frecuencia de cambio**: Las reglas de negocio de reservas evolucionan constantemente (nuevas validaciones, políticas de cancelación, verificación de disponibilidad por solapamiento de fechas).
2. **Consumo significativo**: Cada reserva implica consultas de validación de rangos de fechas, verificación de stock y orquestación con el Builder pattern — procesos que en escenarios de alta concurrencia bloquearían el hilo principal de Django.
3. **Acoplamiento moderado**: Aunque depende de `Usuario` y `KitEspecializado`, la lógica de reservas opera principalmente sobre sus propios datos (`blog_reservakit`), lo que permite extraerla sin romper el resto del monolito.
4. **Aislamiento de lógica crítica**: Al moverlo a Flask, el equipo puede desplegar, escalar y modificar la lógica de reservas de forma independiente sin afectar cursos, productos ni autenticación.

---

## Solución Arquitectónica

### Topología de Red

```
                        ┌─────────────────────────────────────┐
Cliente (Browser)  ──►  │         NGINX (puerto 80)           │
                        │                                     │
                        │  /api/v2/reservas/* ──► Flask :5000 │
                        │  /*                 ──► Django:8000 │
                        └─────────────────────────────────────┘
                                   │                │
                              ┌────▼───┐      ┌─────▼──────┐
                              │ Flask  │      │   Django   │
                              │ :5000  │      │   :8000    │
                              └────┬───┘      └─────┬──────┘
                                   └────────┬────────┘
                                        ┌───▼────┐
                                        │  PSQL  │
                                        │ :5432  │
                                        └────────┘
```

### Diagrama Mermaid

```mermaid
graph TD
    Cliente["🌐 Cliente (Browser)"] --> Nginx["⚙️ Nginx :80\nOrquestador de Tráfico"]
    Nginx -->|"/api/v2/reservas/*"| Flask["🐍 Flask :5000\nMicroservicio Reservas"]
    Nginx -->|"/* (todo lo demás)"| Django["🦄 Django :8000\nMonolito Legacy"]
    Flask --> DB[(PostgreSQL :5432)]
    Django --> DB
```

### Snippet Nginx (`nginx/nginx.conf`)

```nginx
server {
    listen 80;

    # Microservicio Flask — Rutas estranguladas (v2)
    location /api/v2/reservas/ {
        proxy_pass http://flask_reservas:5000;
    }

    # Monolito Django — Rutas legacy (v1 y frontend)
    location / {
        proxy_pass http://django:8000;
    }
}
```

---

## Endpoints del Microservicio Flask

| Método | Ruta                                     | Descripción                            |
|--------|------------------------------------------|----------------------------------------|
| GET    | `/api/v2/reservas/health`                | Health check del servicio              |
| GET    | `/api/v2/reservas/kits`                  | Listar kits disponibles                |
| POST   | `/api/v2/reservas/crear`                 | Crear una reserva                      |
| POST   | `/api/v2/reservas/verificar-disponibilidad` | Verificar disponibilidad de fechas  |
| POST   | `/api/v2/reservas/cancelar`              | Cancelar una reserva pendiente         |
| GET    | `/api/v2/reservas/?usuario_id=X`         | Listar reservas de un usuario          |

---

## Impacto Esperado en el Sistema

| Aspecto          | Antes (Monolito)                              | Después (Strangler)                                |
|------------------|-----------------------------------------------|----------------------------------------------------|
| **Despliegue**   | Toda la app se redesplega ante cualquier cambio | Solo el microservicio de reservas se redespliega  |
| **Escalabilidad**| Se escala toda la app                         | Se escala solo `flask_reservas` según demanda      |
| **Aislamiento**  | Un bug en reservas puede afectar cursos y auth | Fallo en Flask no afecta el monolito Django        |
| **Tecnología**   | Forzado a Django para todo                    | Flask puede evolucionar independientemente         |

---

## Estructura de Archivos Agregados

```
JESurvivor/
├── flask_reservas/          # Microservicio nuevo
│   ├── app.py               # Lógica de negocio + endpoints Flask
│   ├── requirements.txt     # flask, psycopg2-binary, gunicorn
│   └── Dockerfile           # Imagen independiente del microservicio
├── nginx/
│   └── nginx.conf           # Bifurcación de tráfico v1 → Django, v2 → Flask
├── docker-compose.yml       # Orquestación: db + django + flask_reservas + nginx
└── Dockerfile               # Imagen del monolito Django (actualizada para PostgreSQL)
```
