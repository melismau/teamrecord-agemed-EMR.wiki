# 📚 CIE-10 - Catálogo de Diagnósticos

## 📌 Visión General

La **Clasificación Internacional de Enfermedades, 10ª edición (CIE-10)** es el estándar obligatorio en México para el registro de diagnósticos médicos según **NOM-024-SSA3-2012** y **NOM-004-SSA3-2012**.

| **Campo** | **Valor** |
|-----------|----------|
| **Norma** | NOM-024-SSA3-2012 |
| **Versión en México** | CIE-10-MX (adaptación nacional) |
| **Responsable** | Secretaría de Salud (SSA) |
| **Estructura** | 22 capítulos, códigos alfanuméricos |
| **Actualización** | Cada 3 años (próxima 2027) |

---

## 🗺️ Estructura del Código CIE-10

```
Formato: A00.0

  A    00    .    0
  │    │     │    │
  │    │     │    └── Subcategoría (0-9)
  │    │     └── Separador decimal
  │    └── Categoría (00-99)
  └── Capítulo (letra A-Z)
```

### Ejemplos

| **Código** | **Significado** |
|------------|-----------------|
| **A00.0** | Cólera debido a *Vibrio cholerae* |
| **E10.9** | Diabetes mellitus tipo 1 sin complicaciones |
| **I10** | Hipertensión esencial (primaria) |
| **J15.0** | Neumonía por *Klebsiella pneumoniae* |
| **R51** | Cefalea |

---

## 📖 Capítulos CIE-10

| **Capítulo** | **Rango** | **Descripción** | **Ejemplos** |
|--------------|----------|-----------------|--------------|
| I | A00-B99 | Ciertas enfermedades infecciosas y parasitarias | COVID-19, tuberculosis, VIH |
| II | C00-D48 | Neoplasias | Cáncer de mama, leucemia |
| III | D50-D89 | Enfermedades de la sangre | Anemia, hemofilia |
| IV | E00-E90 | Enfermedades endocrinas | Diabetes, hipotiroidismo |
| V | F00-F99 | Trastornos mentales | Depresión, ansiedad |
| VI | G00-G99 | Enfermedades del sistema nervioso | Epilepsia, Alzheimer |
| VII | H00-H59 | Enfermedades del ojo | Cataratas, glaucoma |
| VIII | H60-H95 | Enfermedades del oído | Otitis media |
| IX | I00-I99 | Enfermedades del sistema circulatorio | Hipertensión, infarto |
| X | J00-J99 | Enfermedades del sistema respiratorio | Neumonía, asma |
| XI | K00-K93 | Enfermedades del sistema digestivo | Gastritis, apendicitis |
| XII | L00-L99 | Enfermedades de la piel | Dermatitis, psoriasis |
| XIII | M00-M99 | Enfermedades del sistema musculoesquelético | Artritis, osteoporosis |
| XIV | N00-N99 | Enfermedades del sistema genitourinario | Infección urinaria |
| XV | O00-O99 | Embarazo, parto y puerperio | Diabetes gestacional |
| XVI | P00-P96 | Afecciones originadas en periodo perinatal | Ictericia neonatal |
| XVII | Q00-Q99 | Malformaciones congénitas | Labio leporino |
| XVIII | R00-R99 | Síntomas y hallazgos anormales | Dolor abdominal, fiebre |
| XIX | S00-T98 | Lesiones traumáticas | Fracturas, quemaduras |
| XX | V01-Y98 | Causas externas de morbilidad | Accidente automovilístico |
| XXI | Z00-Z99 | Factores que influyen en estado de salud | Chequeo médico |
| XXII | U00-U99 | Códigos especiales (COVID-19, emergencias) | U07.1 COVID-19 |

---

## 🗄️ Modelo de Datos

### Tabla `CAT_DIAGNOSTICO_CIE10`

```sql
CREATE TABLE cat_diagnostico_cie10 (
    id VARCHAR(10) PRIMARY KEY,           -- Código CIE-10 (ej. 'E10.9')
    capitulo VARCHAR(2),                  -- Capítulo (I, II, III...)
    capitulo_descripcion TEXT,            -- Nombre del capítulo
    categoria VARCHAR(3),                 -- Categoría (ej. 'E10')
    subcategoria VARCHAR(1),              -- Subcategoría (ej. '9')
    descripcion TEXT NOT NULL,            -- Diagnóstico en español
    descripcion_completa TEXT,            -- Descripción extendida
    sexo_aplicable ENUM('M','F','A'),     -- M=Masculino, F=Femenino, A=Ambos
    edad_minima INT,                      -- Edad mínima para aplicar
    edad_maxima INT,                      -- Edad máxima para aplicar
    cronico BOOLEAN DEFAULT FALSE,        -- Si es enfermedad crónica
    requiere_consentimiento BOOLEAN DEFAULT FALSE, -- Requiere consentimiento informado
    activo BOOLEAN DEFAULT TRUE,          -- Vigente
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

### Tabla de Búsqueda Rápida

```sql
CREATE TABLE idx_cie10_busqueda (
    id SERIAL PRIMARY KEY,
    codigo VARCHAR(10) REFERENCES cat_diagnostico_cie10(id),
    termino_busqueda TEXT,                -- Términos normalizados para búsqueda
    tsvector_busqueda TSVECTOR            -- Para búsqueda全文
);

-- Índice de búsqueda全文
CREATE INDEX idx_cie10_busqueda_vector ON idx_cie10_busqueda USING GIN(tsvector_busqueda);
```

---

## 🔍 Sistema de Búsqueda

### API de Búsqueda

```mermaid
flowchart LR
    subgraph "Entrada"
        A[Médico escribe diagnóstico]
    end
    
    subgraph "Búsqueda"
        B1[Búsqueda por código exacto]
        B2[Búsqueda por texto libre]
        B3[Búsqueda fuzzy]
    end
    
    subgraph "Filtros"
        C1[Por capítulo]
        C2[Por sexo]
        C3[Por edad]
    end
    
    subgraph "Salida"
        D[Sugerencias ordenadas por relevancia]
    end
    
    A --> B1 & B2 & B3
    B1 & B2 & B3 --> C1 & C2 & C3
    C1 & C2 & C3 --> D
```

### Ejemplo de Consulta SQL

```sql
-- Búsqueda por texto
SELECT codigo, descripcion, capitulo_descripcion
FROM cat_diagnostico_cie10
WHERE descripcion ILIKE '%diabetes%'
   OR descripcion ILIKE '%mellitus%'
LIMIT 10;

-- Búsqueda con filtro por sexo y edad
SELECT codigo, descripcion
FROM cat_diagnostico_cie10
WHERE (sexo_aplicable = 'A' OR sexo_aplicable = 'F')
  AND (edad_minima IS NULL OR edad_minima <= 45)
  AND (edad_maxima IS NULL OR edad_maxima >= 45)
  AND descripcion ILIKE '%embarazo%'
LIMIT 5;
```

---

## 🤖 NLP e Integración con IA

### Extracción de Diagnósticos desde Texto Libre

```mermaid
flowchart TD
    A[Texto del médico: paciente con diabetes tipo 2 e hipertensión arterial] 
    --> B[NLP Entity Recognition]
    
    B --> C{Entidades encontradas}
    
    C --> D1["diabetes tipo 2" → E11.9]
    C --> D2["hipertensión arterial" → I10]
    
    D1 & D2 --> E[Búsqueda en catálogo CIE-10]
    
    E --> F[Validar contra paciente]
    
    F --> G1[Diabetes: crónica, requiere seguimiento]
    F --> G2[Hipertensión: crónica, requiere seguimiento]
    
    G1 & G2 --> H[Mostrar sugerencias al médico]
    
    H --> I[Médico confirma o modifica]
```

### Mapeo de Entidades Comunes

| **Texto Común** | **CIE-10 Sugerido** | **Confianza** |
|-----------------|---------------------|---------------|
| "diabetes" | E11.9 (Diabetes tipo 2) | 0.85 |
| "diabetes tipo 1" | E10.9 | 0.95 |
| "hipertensión" | I10 | 0.90 |
| "gastritis" | K29.7 | 0.88 |
| "infección urinaria" | N39.0 | 0.85 |
| "asma" | J45.9 | 0.92 |
| "artritis" | M19.9 | 0.80 |

---

## 📋 Relación con Otras Tablas

```mermaid
erDiagram
    CAT_DIAGNOSTICO_CIE10 ||--o{ DIAGNOSTICO : codifica
    
    DIAGNOSTICO {
        VARCHAR id PK
        VARCHAR consulta_id FK
        VARCHAR codigo_cie10 FK
        ENUM tipo "principal|secundario|diferencial"
        ENUM severidad "leve|moderado|grave"
        VARCHAR condicion
        TEXT descripcion
        DATE fecha
    }
    
    CONSULTA ||--o{ DIAGNOSTICO : registra
    PACIENTE ||--o{ DIAGNOSTICO : tiene
```

---

## 📊 Diagnósticos Frecuentes por Especialidad

| **Especialidad** | **Diagnóstico Frecuente** | **CIE-10** |
|------------------|--------------------------|------------|
| **Medicina Familiar** | Hipertensión esencial | I10 |
| | Diabetes tipo 2 | E11.9 |
| | Dislipidemia | E78.5 |
| **Pediatría** | Infección vías urinarias | N39.0 |
| | Asma bronquial | J45.9 |
| | Otitis media aguda | H66.9 |
| **Ginecología** | Embarazo normal | Z34.9 |
| | Cervicitis | N72 |
| | Síndrome de ovario poliquístico | E28.2 |
| **Cardiología** | Insuficiencia cardíaca | I50.9 |
| | Infarto agudo miocardio | I21.9 |
| **Neumología** | EPOC | J44.9 |
| | Neumonía | J18.9 |

---

## ✅ Validaciones en el Sistema

### Reglas de Negocio

| **Regla** | **Validación** | **Acción** |
|-----------|---------------|-----------|
| Código existe | Verificar en catálogo | Rechazar si no existe |
| Sexo compatible | Comparar con paciente | Advertencia |
| Edad compatible | Comparar con fecha_nacimiento | Advertencia |
| Requiere consentimiento | Verificar consentimiento firmado | Bloquear si no existe |
| Diagnóstico principal único | Solo un diagnóstico principal por consulta | Validar |

### Ejemplo de Validación

```python
def validar_diagnostico(codigo_cie10, paciente, consulta):
    diagnostico = CatalogoCIE10.get(codigo_cie10)
    
    if not diagnostico:
        raise ValidationError(f"Código {codigo_cie10} no existe")
    
    if diagnostico.sexo_aplicable != 'A':
        if diagnostico.sexo_aplicable != paciente.genero:
            raise ValidationWarning("Diagnóstico no típico para este sexo")
    
    if diagnostico.edad_minima:
        edad = calcular_edad(paciente.nacido)
        if edad < diagnostico.edad_minima:
            raise ValidationWarning(f"Edad menor a la mínima ({diagnostico.edad_minima} años)")
    
    if diagnostico.requiere_consentimiento:
        if not tiene_consentimiento(paciente.id, consulta.id):
            raise ValidationError("Requiere consentimiento informado firmado")
    
    return True
```

---

## 🔄 Mantenimiento del Catálogo

### Actualización Anual

```mermaid
flowchart LR
    A[SSA publica actualización] --> B[Equipo revisa cambios]
    B --> C[Nuevos códigos]
    B --> D[Códigos obsoletos]
    B --> E[Descripciones modificadas]
    
    C --> F[Migrar a producción]
    D --> G[Desactivar códigos obsoletos]
    E --> H[Actualizar descripciones]
    
    F & G & H --> I[Documentar cambios]
    I --> J[Notificar usuarios]
```

---

## 📁 Archivos de Carga Inicial

| **Archivo** | **Formato** | **Contenido** |
|-------------|-------------|---------------|
| `cie10_capitulos.csv` | CSV | Lista de 22 capítulos |
| `cie10_diagnosticos.csv` | CSV | ~15,000 diagnósticos |
| `cie10_mappings.json` | JSON | Mapeos para NLP |

### Ejemplo de CSV

```csv
codigo,descripcion,capitulo,sexo,edad_minima,edad_maxima,cronico
A00.0,Cólera debido a Vibrio cholerae,I,A,0,99,false
E10.9,Diabetes mellitus tipo 1 sin complicaciones,IV,A,0,99,true
I10,Hipertensión esencial (primaria),IX,A,18,99,true
O24.4,Diabetes mellitus gestacional,XV,F,15,50,false
```

---

## 🔗 Documentos Relacionados

- [[Modelo Entidad-Relación (ERD)|Modelo de Datos]]
- [[Diccionario de Datos]]
- [[Cumplimiento NOM-004]]
- [[Arquitectura del Sistema]]
- [[API Reference]]

---

## 📅 Historial de Revisiones

| **Versión** | **Fecha** | **Autor** | **Cambios** |
|-------------|-----------|----------|-------------|
| 1.0 | 2026-03-22 | Equipo de Desarrollo | Creación inicial del catálogo CIE-10 |
| 1.1 | Pendiente | - | Carga de datos oficiales SSA |
