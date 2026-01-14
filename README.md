# 🚀 E-Commerce Microservices - Laboratorio Profesional

## 📖 Descripción del Proyecto

Sistema completo de e-commerce construido con microservicios, implementando todas las mejores prácticas de desarrollo backend profesional. Este proyecto es un **laboratorio de aprendizaje** que cubre desde fundamentos hasta deployment en AWS.

### 🎯 Objetivos de Aprendizaje

- ✅ Arquitectura de microservicios escalable
- ✅ Comunicación asíncrona con RabbitMQ
- ✅ Procesamiento distribuido con Celery
- ✅ API REST + GraphQL
- ✅ Seguridad con JWT y RBAC
- ✅ Observabilidad completa (logs, métricas, tracing)
- ✅ Testing profesional (>85% coverage)
- ✅ DevOps con Docker, Kubernetes y AWS
- ✅ CI/CD con GitHub Actions

---

## 🏗️ Arquitectura del Sistema

```
┌─────────────┐
│ API Gateway │ ← GraphQL + REST
└──────┬──────┘
       │
   ┌───┴────┬──────────┬─────────┬──────────┐
   ▼        ▼          ▼         ▼          ▼
┌──────┐ ┌────────┐ ┌───────┐ ┌─────────┐ ┌─────────┐
│Users │ │Products│ │Orders │ │Payments │ │Shipping │
└──┬───┘ └───┬────┘ └───┬───┘ └────┬────┘ └────┬────┘
   │         │          │          │           │
   └─────────┴──────────┴──────────┴───────────┘
                        │
              ┌─────────┴─────────┐
              ▼                   ▼
         ┌─────────┐         ┌────────┐
         │RabbitMQ │         │ Redis  │
         └─────────┘         └────────┘
                                  │
                            ┌─────┴─────┐
                            ▼           ▼
                       ┌─────────┐ ┌─────────┐
                       │PostgreSQL│ │ Celery  │
                       └─────────┘ └─────────┘
```

### Microservicios

1. **API Gateway**: Punto de entrada único, routing, auth, rate limiting
2. **Users Service**: Gestión de usuarios, autenticación, perfiles
3. **Products Service**: Catálogo, inventario, búsqueda
4. **Orders Service**: Creación y gestión de órdenes, saga pattern
5. **Payments Service**: Procesamiento de pagos asíncrono
6. **Shipping Service**: Tracking y gestión de envíos

---

## 🛠️ Stack Tecnológico

### Backend
- **Python 3.11+**
- **FastAPI**: Framework web asíncrono
- **SQLAlchemy 2.0**: ORM con soporte async
- **Pydantic V2**: Validación de datos
- **Strawberry**: GraphQL

### Comunicación
- **RabbitMQ**: Message broker
- **Redis**: Cache y state management
- **Celery**: Procesamiento asíncrono

### Base de Datos
- **PostgreSQL**: Base de datos principal
- **Redis**: Cache y sesiones

### Seguridad
- **JWT**: Autenticación
- **bcrypt**: Hashing de passwords
- **RBAC**: Control de acceso

### Observabilidad
- **Structlog**: Logging estructurado
- **Prometheus**: Métricas
- **Grafana**: Visualización
- **Jaeger**: Distributed tracing

### Testing
- **pytest**: Framework de testing
- **pytest-asyncio**: Tests asíncronos
- **Factory Boy**: Test fixtures
- **Locust**: Load testing

### DevOps
- **Docker**: Containerización
- **Kubernetes**: Orquestación
- **Helm**: Package manager K8s
- **GitHub Actions**: CI/CD
- **Terraform**: Infrastructure as Code

### AWS Services
- **ECS/EKS**: Container orchestration
- **RDS**: Managed PostgreSQL
- **ElastiCache**: Managed Redis
- **ALB**: Load balancing
- **Lambda**: Serverless functions
- **S3**: Object storage
- **CloudWatch**: Monitoring

---

## 📁 Estructura del Proyecto

```
ecommerce-microservices/
│
├── services/                    # Microservicios
│   ├── api-gateway/            # API Gateway + GraphQL
│   │   ├── app/
│   │   │   ├── api/           # Endpoints
│   │   │   ├── graphql/       # Schema GraphQL
│   │   │   ├── middleware/    # Middleware custom
│   │   │   └── core/          # Config, deps
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   │
│   ├── users/                  # Users Service
│   │   ├── app/
│   │   │   ├── domain/        # Entities, value objects
│   │   │   ├── application/   # Use cases
│   │   │   ├── infrastructure/# Repositories, DB
│   │   │   └── presentation/  # API endpoints
│   │   ├── tests/
│   │   └── ...
│   │
│   ├── products/              # Products Service
│   ├── orders/                # Orders Service
│   ├── payments/              # Payments Service
│   └── shipping/              # Shipping Service
│
├── shared/                     # Código compartido
│   ├── common/                # Utils, constantes
│   ├── events/                # Event schemas
│   └── middleware/            # Middleware común
│
├── infrastructure/            # IaC y configs
│   ├── terraform/            # AWS infrastructure
│   ├── kubernetes/           # K8s manifests
│   ├── helm-charts/          # Helm packages
│   └── docker-compose/       # Local development
│       ├── docker-compose.yml
│       ├── docker-compose.dev.yml
│       └── docker-compose.prod.yml
│
├── monitoring/                # Observabilidad
│   ├── prometheus/
│   │   └── prometheus.yml
│   ├── grafana/
│   │   └── dashboards/
│   └── jaeger/
│
├── docs/                      # Documentación
│   ├── architecture/         # Diagramas, ADRs
│   ├── api-specs/           # OpenAPI specs
│   ├── runbooks/            # Guías operacionales
│   └── tutorials/           # Tutoriales paso a paso
│
├── scripts/                   # Scripts útiles
│   ├── setup/               # Setup inicial
│   ├── deploy/              # Deployment
│   └── migration/           # Migrations
│
├── .github/
│   └── workflows/           # GitHub Actions
│       ├── ci.yml
│       ├── cd.yml
│       └── security.yml
│
├── PLAN_MAESTRO.md          # Plan completo del proyecto
├── PROGRESO.md              # Seguimiento de avance
└── README.md                # Este archivo
```

---

## 🚀 Quick Start

### Prerrequisitos

```bash
# Software requerido
- Python 3.11+
- Docker & Docker Compose
- Git
- Make (opcional pero recomendado)

# Para AWS deployment (Fases posteriores)
- AWS CLI
- kubectl
- helm
- terraform
```

### Setup Inicial (¡Próximamente!)

```bash
# 1. Clonar el repositorio
git clone <repo-url>
cd ecommerce-microservices

# 2. Crear ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
# o
venv\Scripts\activate  # Windows

# 3. Levantar servicios con Docker Compose
cd infrastructure/docker-compose
docker-compose up -d

# 4. Verificar que todo está corriendo
docker-compose ps

# 5. Acceder a la documentación
# API Gateway: http://localhost:8000/docs
# GraphQL Playground: http://localhost:8000/graphql
```

---

## 📚 Fases del Laboratorio

### ✅ Fase 1: Fundamentos (Semanas 1-2)
Setup inicial, Clean Architecture, Users Service básico

### 🔜 Fase 2: Microservicios Core (Semanas 3-4)
Products, Orders, RabbitMQ, Redis

### 🔜 Fase 3: Procesamiento Asíncrono (Semanas 5-6)
Celery, Payments, Shipping, WebSockets

### 🔜 Fase 4: API Gateway + GraphQL (Semana 7)
Gateway unificado, GraphQL, Middleware

### 🔜 Fase 5: Observabilidad (Semana 8)
Logging, Prometheus, Grafana, Tracing

### 🔜 Fase 6-12: Seguridad, Testing, K8s, AWS, CI/CD
Ver `PLAN_MAESTRO.md` para detalles completos

---

## 🧪 Testing

```bash
# Ejecutar todos los tests
pytest

# Con coverage
pytest --cov=app --cov-report=html

# Tests específicos
pytest tests/unit/
pytest tests/integration/
pytest tests/e2e/

# Load testing
locust -f tests/load/locustfile.py
```

---

## 📊 Monitoreo

### Desarrollo Local
- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3000 (admin/admin)
- **Jaeger UI**: http://localhost:16686
- **RabbitMQ Management**: http://localhost:15672 (guest/guest)

---

## 🔒 Seguridad

- **JWT Authentication**: Todos los endpoints protegidos
- **RBAC**: Roles: admin, user, guest
- **Rate Limiting**: 100 req/min por IP
- **CORS**: Configurado restrictivamente
- **Input Validation**: Pydantic schemas
- **Secrets**: AWS Secrets Manager (production)

---

## 📖 Documentación

### API Documentation
- **Swagger UI**: `/docs`
- **ReDoc**: `/redoc`
- **GraphQL Playground**: `/graphql`

### Architecture Docs
Ver carpeta `docs/architecture/` para:
- Diagramas de arquitectura
- ADRs (Architecture Decision Records)
- Flujos de datos
- Patrones implementados

---

## 🤝 Contribución

Este es un proyecto educativo, pero las mejoras son bienvenidas:

1. Fork el repositorio
2. Crea una branch (`git checkout -b feature/amazing-feature`)
3. Commit tus cambios (`git commit -m 'Add amazing feature'`)
4. Push a la branch (`git push origin feature/amazing-feature`)
5. Abre un Pull Request

---

## 📝 Notas de Aprendizaje

### Conceptos Implementados

- **Clean Architecture**: Separación de capas (domain, application, infrastructure)
- **SOLID Principles**: Aplicados en todo el código
- **DDD (Domain-Driven Design)**: Entities, Value Objects, Aggregates
- **Event-Driven**: Comunicación asíncrona entre servicios
- **CQRS**: Separación Command/Query
- **Saga Pattern**: Transacciones distribuidas
- **Circuit Breaker**: Resiliencia en llamadas externas
- **Repository Pattern**: Abstracción de acceso a datos
- **Dependency Injection**: FastAPI Depends()

---

## 🎓 Recursos Adicionales

### Libros Recomendados
- "Clean Architecture" - Robert C. Martin
- "Microservices Patterns" - Chris Richardson
- "Building Microservices" - Sam Newman
- "Python Microservices Development" - Tarek Ziadé

### Cursos
- FastAPI Official Documentation
- AWS Solutions Architect Associate
- Kubernetes for Developers

### Blogs
- martinfowler.com
- microservices.io
- testdriven.io

---

## 📄 Licencia

MIT License - Ver archivo LICENSE para detalles

---

## 👤 Autor

**Tu Nombre**
- Estudiante de Backend Engineering
- Proyecto: Laboratorio de Microservicios Profesionales
- Año: 2026

---

## 🙏 Agradecimientos

- FastAPI y la comunidad Python
- Documentación del roadmap original
- Recursos de la comunidad open-source

---

## 📞 Contacto

- Issues: [GitHub Issues]
- Discusiones: [GitHub Discussions]

---

**Status del Proyecto**: 🏗️ En Construcción - Fase 1

**Última actualización**: Enero 2026
