# 🏗️ Arquitectura del Sistema

## 📌 Visión General

El sistema es una plataforma web para la gestión de expedientes clínicos digitales que cumple con NOM-004-SSA3-2012. Permite la creación de expedientes mediante **formularios estructurados** o **procesamiento de lenguaje natural (NLP)** , con capacidad de auto-completado de datos de pacientes existentes y exportación a PDF.

---

## 🧱 Diagrama de Arquitectura de Alto Nivel

```mermaid
flowchart TB
    subgraph "Frontend"
        A[React SPA]
        A1[Formulario Manual]
        A2[NLP Textbox]
        A3[Visor de Expedientes]
        A4[Generador PDF]
    end
    
    subgraph "API Gateway"
        B[API REST / GraphQL]
        B1[Autenticación JWT]
        B2[Control de Acceso RBAC]
        B3[Rate Limiting]
    end
    
    subgraph "Servicios Core"
        C1[Servicio de Expedientes]
        C2[Servicio de Pacientes]
        C3[Servicio de Consultas]
        C4[Servicio de Búsqueda]
    end
    
    subgraph "Servicios de IA"
        D[NLP Service]
        D1[Modelo de Extracción]
        D2[Patient Matching]
        D3[Auto-completado]
    end
    
    subgraph "Almacenamiento"
        E[(PostgreSQL)]
        E1[Document Store<br/>PDFs/Imágenes]
        E2[Redis Cache]
    end
    
    subgraph "Servicios Externos"
        F[Firma Electrónica SAT]
        G[Almacenamiento Cloud]
    end
    
    A --> B
    B --> C1 & C2 & C3 & C4
    C1 & C2 & C3 & C4 --> E
    C1 & C2 --> D
    D --> D1 & D2 & D3
    D --> E
    C4 --> E2
    C1 --> F
    A --> E1
    A4 --> E1
    E1 --> G
```

---

## 📁 Estructura de Capas

| **Capa** | **Tecnología** | **Responsabilidad** |
|----------|---------------|---------------------|
| **Presentación** | React, TailwindCSS, Mermaid | UI, formularios, visualización de expedientes |
| **API Gateway** | Node.js / FastAPI | Autenticación, routing, rate limiting |
| **Lógica de Negocio** | Python / TypeScript | Servicios core, validaciones, reglas NOM-004 |
| **IA/NLP** | Python, Transformers, spaCy | Extracción de datos, matching de pacientes |
| **Almacenamiento** | PostgreSQL, Redis, S3 | Datos estructurados, caché, documentos |
| **Integraciones** | REST APIs | Firma electrónica, respaldos cloud |

---

## 🔄 Flujo de Datos

### Flujo 1: Creación por Formulario

```mermaid
sequenceDiagram
    participant M as Médico
    participant F as Frontend
    participant API as API Gateway
    participant P as Servicio Pacientes
    participant E as Servicio Expedientes
    participant DB as PostgreSQL
    
    M->>F: Llena formulario
    F->>API: POST /api/paciente/buscar
    API->>P: Buscar por CURP/nombre+fecha
    alt Paciente existe
        P-->>F: Datos pre-cargados
    else Paciente nuevo
        P-->>F: Crear nuevo
    end
    M->>F: Completa expediente
    M->>F: Firma electrónica
    F->>API: POST /api/consulta
    API->>E: Validar datos NOM-004
    E->>DB: Guardar consulta
    DB-->>E: Confirmación
    E-->>M: Expediente guardado
```

### Flujo 2: Creación por NLP (Word Vomit)

```mermaid
sequenceDiagram
    participant M as Médico
    participant F as Frontend
    participant API as API Gateway
    participant NLP as NLP Service
    participant P as Servicio Pacientes
    participant E as Servicio Expedientes
    participant DB as PostgreSQL
    
    M->>F: Ingresa texto libre
    F->>API: POST /api/nlp/procesar
    API->>NLP: prompt + contexto
    NLP->>NLP: Extraer entidades
    NLP-->>API: JSON estructurado
    
    API->>P: Buscar paciente (CURP/nombre+fecha)
    alt Paciente existe
        P-->>API: Datos históricos (alergias, antecedentes)
        API->>API: Auto-completar
    else Paciente nuevo
        P-->>API: Crear borrador
    end
    
    API-->>F: Vista previa con sugerencias
    
    M->>F: Revisar y editar
    M->>F: Firmar
    F->>API: POST /api/consulta/confirmar
    API->>E: Guardar versión final
    API->>NLP: Guardar datos_aprobados + datos_modificados
    E->>DB: Persistir
    E-->>M: Expediente finalizado
```

---

## 🗄️ Modelo de Datos

### Entidades Principales

| **Entidad** | **Descripción** | **Relaciones Clave** |
|-------------|-----------------|---------------------|
| `PACIENTE` | Datos demográficos y contacto | 1:N con `CONSULTA`, `ANTECEDENTE`, `ALERGIA` |
| `MEDICO` | Personal médico autorizado | 1:N con `CONSULTA`, `NOTA_CLINICA` |
| `CONSULTA` | Evento de atención médica | N:1 con `PACIENTE`, N:1 con `MEDICO`, 1:1 con `SIGNOS_VITALES`, 1:1 con `NOTA_CLINICA` |
| `ANTECEDENTE` | Historia médica estructurada | N:1 con `PACIENTE` |
| `ALERGIA` | Alergias destacadas | N:1 con `PACIENTE` |
| `DIAGNOSTICO` | Diagnósticos CIE-10 | N:1 con `CONSULTA` |
| `MEDICAMENTO` | Prescripciones | N:1 con `CONSULTA` |
| `SIGNOS_VITALES` | Exploración física | 1:1 con `CONSULTA` |
| `NOTA_CLINICA` | Nota SOAP | 1:1 con `CONSULTA` |
| `NLP` | Registro de procesamiento IA | 1:N con `CONSULTA` |

### Diagrama ERD

```mermaid
erDiagram
    MEDICO ||--o{ CONSULTA : conduce
    PACIENTE ||--o{ CONSULTA : recibe
    PACIENTE ||--o{ ANTECEDENTE : tiene
    PACIENTE ||--o{ ALERGIA : presenta
    
    CONSULTA ||--o{ DIAGNOSTICO : registra
    CONSULTA ||--o{ MEDICAMENTO : prescribe
    CONSULTA ||--|| SIGNOS_VITALES : incluye
    CONSULTA ||--|| NOTA_CLINICA : documenta
    
    NLP ||--o{ CONSULTA : procesa
```

---

## 🔐 Seguridad

### Capas de Seguridad

```mermaid
flowchart LR
    subgraph "Capa 1: Transporte"
        A[TLS 1.3]
    end
    
    subgraph "Capa 2: Autenticación"
        B[JWT Tokens]
        B1[2FA Opcional]
    end
    
    subgraph "Capa 3: Autorización"
        C[RBAC]
        C1[Admin]
        C2[Médico]
        C3[Recepción]
    end
    
    subgraph "Capa 4: Datos"
        D[Encriptación en reposo]
        D1[Campos sensibles]
        D2[Auditoría]
    end
    
    A --> B --> C --> D
```

### Roles y Permisos

| **Rol** | **Crear** | **Leer** | **Editar** | **Firmar** | **Eliminar** | **Auditar** |
|---------|----------|----------|-----------|-----------|-------------|------------|
| **Admin** | ✅ | ✅ | ✅ | ❌ | ❌* | ✅ |
| **Médico** | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Recepción** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Auditor** | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ |

*Soft delete only, no physical deletion

---

## 🤖 Servicio NLP

### Arquitectura del Procesamiento

```mermaid
flowchart TD
    subgraph "Entrada"
        A[Texto Libre del Médico]
    end
    
    subgraph "Preprocesamiento"
        B[Limpieza de texto]
        C[Tokenización]
        D[Normalización]
    end
    
    subgraph "Extracción de Entidades"
        E[Paciente: nombre, CURP, fecha]
        F[Alergias: alergeno, reacción]
        G[Antecedentes: condición, fecha]
        H[Diagnósticos: CIE-10, descripción]
        I[Medicamentos: nombre, dosis]
        J[Signos Vitales: valores]
    end
    
    subgraph "Matching"
        K[Buscar paciente existente]
        L[Auto-completar datos históricos]
    end
    
    subgraph "Salida"
        M[JSON Estructurado]
        N[Confianza por campo]
    end
    
    A --> B --> C --> D
    D --> E & F & G & H & I & J
    E & F & G & H & I & J --> K
    K --> L
    L --> M & N
```

### Modelos Utilizados

| **Componente** | **Modelo/Tecnología** | **Propósito** |
|----------------|----------------------|---------------|
| Tokenización | spaCy (es_core_news_lg) | Español médico |
| NER | Fine-tuned BERT | Extracción de entidades clínicas |
| Clasificación | Transformers | Categorización de texto |
| Matching | Fuzzy matching + SQL | Búsqueda de pacientes |

---

## 📦 Componentes Técnicos

### Backend

| **Componente** | **Tecnología** | **Justificación** |
|----------------|---------------|-------------------|
| API Framework | FastAPI (Python) | Alto rendimiento, documentación automática |
| ORM | SQLAlchemy | Abstracción de BD, migraciones |
| Autenticación | JWT + OAuth2 | Estándar seguro, escalable |
| Procesamiento Async | Celery + Redis | Tareas pesadas (NLP, PDF) |

### Frontend

| **Componente** | **Tecnología** | **Justificación** |
|----------------|---------------|-------------------|
| Framework | React 18 | Componentes reutilizables |
| State Management | Zustand | Ligero, simple |
| UI Library | Shadcn/ui | Accesible, personalizable |
| PDF Generation | react-pdf | Exportación NOM-004 |
| Diagrams | Mermaid | Visualización ERD en UI |

### Infraestructura

| **Componente** | **Tecnología** | **Justificación** |
|----------------|---------------|-------------------|
| Base de Datos | PostgreSQL 15 | ACID compliance, JSON support |
| Caché | Redis | Sesiones, rate limiting |
| Almacenamiento | MinIO / S3 | PDFs, documentos escaneados |
| Contenedores | Docker | Reproducibilidad |
| Orquestación | Kubernetes (opcional) | Escalabilidad |

---

## 📡 APIs Principales

| **Endpoint** | **Método** | **Descripción** | **Autenticación** |
|--------------|-----------|-----------------|-------------------|
| `/api/auth/login` | POST | Autenticación de usuario | No |
| `/api/paciente` | GET/POST | CRUD de pacientes | JWT |
| `/api/paciente/buscar` | POST | Búsqueda por CURP/nombre+fecha | JWT |
| `/api/consulta` | GET/POST | CRUD de consultas | JWT |
| `/api/consulta/{id}/firmar` | POST | Firma electrónica | JWT |
| `/api/nlp/procesar` | POST | Procesar texto libre | JWT |
| `/api/nlp/confirmar/{id}` | POST | Confirmar sugerencias IA | JWT |
| `/api/expediente/{id}/pdf` | GET | Exportar a PDF | JWT |
| `/api/auditoria` | GET | Bitácora de accesos | JWT (Admin only) |

---

## 🔄 Estrategia de Despliegue

```mermaid
flowchart LR
    subgraph "CI/CD Pipeline"
        A[Git Push] --> B[GitHub Actions]
        B --> C[Tests Unitarios]
        C --> D[Tests Integración]
        D --> E[Build Docker]
        E --> F[Push to Registry]
    end
    
    subgraph "Environments"
        F --> G[Dev]
        G --> H[Staging]
        H --> I[Production]
    end
    
    subgraph "Production"
        I --> J[Load Balancer]
        J --> K[App Servers]
        J --> L[BD Cluster]
        J --> M[Redis Cluster]
    end
```

---

## 📊 Métricas y Monitoreo

| **Métrica** | **Herramienta** | **Umbral** |
|-------------|----------------|-----------|
| Latencia API | Prometheus | < 200ms p95 |
| Tasa de error | Grafana | < 0.1% |
| Procesamiento NLP | Custom | < 3s por documento |
| Disponibilidad | Uptime Robot | 99.9% |
| Uso de BD | pg_stat | < 70% |

---

## 🔗 Documentos Relacionados

- [Modelo Entidad-Relación (ERD)](./Base%20de%20Datos/Modelo%20Entidad-Relación.md)
- [Diccionario de Datos](./Base%20de%20Datos/Diccionario%20de%20Datos.md)
- [Cumplimiento NOM-004](./Cumplimiento%20NOM-004.md)
- [Guía de Seguridad](./Seguridad.md)
- [API Reference](./API%20Reference.md)

---

## 📅 Historial de Revisiones

| **Versión** | **Fecha** | **Autor** | **Cambios** |
|-------------|-----------|----------|-------------|
| 1.0 | 2026-03-22 | Equipo de Desarrollo | Creación inicial de la arquitectura |
| 1.1 | Pendiente | - | Actualización tras implementación de servicios |
