# Semana 15 — Implementación de Observabilidad (Actuator, Prometheus y Grafana)

**Curso:** Desarrollo de Aplicaciones Web Avanzado (DAWA) — Ciclo 4 - C24  
**Docente:** Ricardo Coello Palomino  
**Estudiante:** Israel Angel Huaman Huaman  
**Institución:** Tecsup  
**Reporte Word completo:** [`GLAB-S15-ISRAEL-ANGEL-HUAMAN-HUAMAN.docx`](./GLAB-S15-ISRAEL-ANGEL-HUAMAN-HUAMAN.docx)

---

## 1. Objetivo y Capacidades

Implementar **observabilidad** (monitoreo de salud, recolección de métricas y visualización en tiempo real) en la arquitectura de microservicios **Spring Boot 3.5.3 + Spring Cloud 2025.0.0**, integrando:

- **Spring Boot Actuator** (`/actuator`, `/actuator/health`, `/actuator/metrics`) en los 7 microservicios.
- **Micrometer + Prometheus Registry** (`/actuator/prometheus`) en los 7 microservicios.
- **Prometheus** (`http://localhost:9090`) configurado con scraping cada `5s` sobre los 8 targets del ecosistema.
- **Grafana** (`http://localhost:3000`) conectado al Data Source de Prometheus con dashboard en vivo.

---

## 2. Arquitectura y Puertos

| Servicio / Componente | Puerto | Endpoints de Observabilidad | Descripción |
| :--- | :---: | :--- | :--- |
| `config-server` | `8888` | `/actuator/health`, `/actuator/prometheus` | Spring Cloud Config Server (`semana-15/config-repo`) |
| `eureka-server` | `8761` | `/actuator/health`, `/actuator/prometheus` | Service Discovery (Netflix Eureka) |
| `gateway-service` (`api-gateway`) | `8080` | `/actuator/health`, `/actuator/prometheus` | API Gateway reactivo (`lb://`) |
| `cliente-service` | `8081` | `/actuator`, `/health`, `/metrics`, `/prometheus` | Gestión de clientes (`bd_cliente_dev`) |
| `categoria-service` | `8082` | `/actuator`, `/health`, `/metrics`, `/prometheus` | Catálogo de categorías (`bd_categoria_dev`) |
| `producto-service` | `8083` | `/actuator`, `/health`, `/metrics`, `/prometheus` | Catálogo de productos + Resilience4j (`bd_producto_dev`) |
| `pedido-service` | `8084` | `/actuator`, `/health`, `/metrics`, `/prometheus` | Gestión de pedidos + OpenFeign + Resilience4j (`bd_pedido_dev`) |
| **Prometheus** | `9090` | `http://localhost:9090/targets` | Servidor de series temporales y PromQL |
| **Grafana** | `3000` | `http://localhost:3000` | Dashboards de observabilidad conectados a Prometheus |

---

## 3. Estructura de la Carpeta `semana-15`

```text
semana-15/
├── config-repo/                              # Configuración centralizada (default, dev, prod)
├── docs/
│   ├── GLAB-S15-ISRAEL-ANGEL-HUAMAN-HUAMAN.docx
│   └── screenshots/                          # 17 capturas reales de las pruebas
├── microservicios/
│   ├── config-server/                        # Actuator + Micrometer Prometheus
│   ├── eureka-server/                        # Actuator + Micrometer Prometheus
│   ├── gateway-service/                      # Actuator + Micrometer Prometheus
│   ├── categoria-service/                    # Actuator + Micrometer Prometheus
│   ├── producto-service/                     # Actuator + Micrometer Prometheus + Resilience4j
│   ├── cliente-service/                      # Actuator + Micrometer Prometheus
│   └── pedido-service/                       # Actuator + Micrometer Prometheus + Resilience4j
├── observabilidad/
│   ├── docker-compose.yml                    # Stack reproducible Prometheus + Grafana
│   ├── prometheus/
│   │   └── prometheus.yml                    # Scrape config para los 8 targets
│   └── grafana/
│       ├── dashboard-microservicios.json     # Dashboard exportado de Grafana
│       └── provisioning/datasources/prometheus.yml
├── database-scripts.sql                      # Scripts MySQL de bases de datos
├── GLAB-S15-ISRAEL-ANGEL-HUAMAN-HUAMAN.docx  # Informe oficial en Word
└── README.md
```

---

## 4. Configuración Implementada en los Microservicios

### 4.1 Dependencias en `pom.xml` (aplicado a los 7 microservicios)

```xml
<!-- Actuator para monitoreo -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<!-- Micrometer Prometheus para metricas -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

### 4.2 Configuración en `application.yaml` (aplicado a los 7 microservicios)

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
  endpoint:
    health:
      show-details: always
  prometheus:
    metrics:
      export:
        enabled: true
```

### 4.3 Configuración de Prometheus (`observabilidad/prometheus/prometheus.yml`)

```yaml
global:
  scrape_interval: 5s
  evaluation_interval: 5s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
  - job_name: 'config-server'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8888']
  - job_name: 'eureka-server'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8761']
  - job_name: 'api-gateway'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8080']
  - job_name: 'cliente-service'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8081']
  - job_name: 'categoria-service'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8082']
  - job_name: 'producto-service'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8083']
  - job_name: 'pedido-service'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8084']
```

---

## 5. Evidencias Reales de las Pruebas

### 5.1 Registro en Eureka Server
![Eureka Dashboard](docs/screenshots/01-eureka-dashboard.png)

### 5.2 Laboratorio 01 — Observabilidad con Actuator (`producto-service`)
| `/actuator` | `/actuator/health` | `/actuator/metrics` |
| :---: | :---: | :---: |
| ![Actuator](docs/screenshots/02-lab01-producto-actuator.png) | ![Health](docs/screenshots/03-lab01-producto-health.png) | ![Metrics](docs/screenshots/04-lab01-producto-metrics.png) |

### 5.3 Actividad 1 — Actuator en `cliente-service`, `categoria-service` y `pedido-service`
| `cliente-service` (`8081`) | `categoria-service` (`8082`) | `pedido-service` (`8084`) |
| :---: | :---: | :---: |
| ![Cliente Health](docs/screenshots/05-act01-cliente-actuator-health.png) | ![Categoria Health](docs/screenshots/06-act01-categoria-actuator-health.png) | ![Pedido Health](docs/screenshots/07-act01-pedido-actuator-health.png) |

### 5.4 Laboratorio 02 y Actividad 2 — Integración con Micrometer Prometheus (`/actuator/prometheus`)
| `producto-service` (`8083`) | `cliente-service` (`8081`) |
| :---: | :---: |
| ![Producto Prometheus](docs/screenshots/08-lab02-producto-prometheus.png) | ![Cliente Prometheus](docs/screenshots/09-act02-cliente-prometheus.png) |

| `categoria-service` (`8082`) | `pedido-service` (`8084`) |
| :---: | :---: |
| ![Categoria Prometheus](docs/screenshots/10-act02-categoria-prometheus.png) | ![Pedido Prometheus](docs/screenshots/11-act02-pedido-prometheus.png) |

### 5.5 Laboratorio 03 y Actividad 3 — Prometheus (`up` y `/targets` con los 8 servicios UP)
![Prometheus Query up](docs/screenshots/12-lab03-prometheus-query-up.png)
![Prometheus Targets](docs/screenshots/13-lab03-prometheus-targets.png)

### 5.6 Laboratorio 04 y Actividad 3 — Grafana conectado a Prometheus + Dashboard en vivo
| Login (`http://localhost:3000/login`) | Home |
| :---: | :---: |
| ![Grafana Login](docs/screenshots/14-lab04-grafana-login.png) | ![Grafana Home](docs/screenshots/15-lab04-grafana-home.png) |

**Validación del Data Source Prometheus (`Successfully queried the Prometheus API.`):**
![Grafana Data Source Prometheus](docs/screenshots/16-act03-grafana-datasource-prometheus.png)

**Dashboard en tiempo real (`Observabilidad Microservicios - DAW Semana 15`):**
![Grafana Dashboard](docs/screenshots/17-act03-grafana-dashboard.png)

---

## 6. Conclusiones

1. **Spring Boot Actuator** constituye el punto de partida indispensable para la observabilidad en microservicios Java: con una configuración mínima en `application.yaml` expone el estado real de componentes críticos (MySQL, Config Server, Eureka y Circuit Breakers de Resilience4j) mediante `/actuator/health` y el catálogo completo de métricas internas en `/actuator/metrics`.
2. La integración de **Micrometer** con `micrometer-registry-prometheus` estandariza la publicación de telemetría en formato OpenMetrics (`/actuator/prometheus`) en los 7 microservicios del ecosistema sin escribir código de instrumentación manual en los controladores de negocio.
3. **Prometheus** simplifica la recolección centralizada de métricas mediante su modelo *pull* (scraping periódico cada 5 segundos definido en `prometheus.yml`), permitiendo verificar instantáneamente la disponibilidad global de toda la arquitectura mediante la consulta PromQL `up` y la vista de salud `/targets`.
4. La conexión de **Grafana** con Prometheus transforma series temporales numéricas en paneles visuales accionables (estado `UP`/`DOWN`, memoria Heap de la JVM, uso de CPU, hilos activos y volumen de peticiones HTTP), facilitando la detección temprana de cuellos de botella, fugas de memoria o caídas parciales de servicios.
5. La correcta ubicación de las dependencias en el bloque `<dependencies>` del `pom.xml` (y no en `<dependencyManagement>`) y la uniformidad de la configuración `management.*` en todos los servicios (infraestructura y dominio) garantizan una cobertura de observabilidad homogénea del 100% en entornos distribuidos.
