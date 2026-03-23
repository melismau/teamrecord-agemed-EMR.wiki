```mermaid
erDiagram
    PACIENTE ||--o{ ANTECEDENTE : tiene
    PACIENTE ||--o{ ALERGIA : presenta
    PACIENTE ||--o{ CONSULTA : recibe

    ALERGIA ||--o{ MEDICAMENTO : prescribe
    ANTECEDENTE ||--o{ MEDICAMENTO : prescribe

    MEDICO ||--o{ CONSULTA : conduce

    DIAGNOSTICO ||--o{ MEDICAMENTO : prescribe
    CONSULTA ||--o{ DIAGNOSTICO : registra
    CONSULTA ||--|| SIGNOS_VITALES : incluye
    CONSULTA ||--|| NOTA_CLINICA : documenta
    
    NLP ||--|| CONSULTA : procesa
    
    NLP {
        VARCHAR id PK
        TEXT prompt
        JSON datos_extraidos
        JSON datos_aprobados
        JSON datos_modificados
        ENUM estado
        DATE fecha
    }
    MEDICO {
        VARCHAR id PK
        INT cedula UK
        VARCHAR nombres
        VARCHAR apellido_paterno
        VARCHAR apellido_materno
        ENUM genero
        VARCHAR correo UK
        VARCHAR telefono UK
        DATE registrado
    }
    PACIENTE {
        VARCHAR id PK
        VARCHAR nombres
        VARCHAR apellido_paterno
        VARCHAR apellido_materno
        ENUM genero
        DATE nacido
        VARCHAR direccion
        VARCHAR correo UK
        VARCHAR telefono UK
        VARCHAR alt_telefono
        VARCHAR seguro
        ENUM sangre
        DATE actualizado
        DATE registrado
    }
    ANTECEDENTE {
        VARCHAR id PK
        VARCHAR paciente_id FK
        VARCHAR condicion
        VARCHAR cie-10
        ENUM tipo
        ENUM severidad
        TEXT descripcion
        DATE fecha
    }
    DIAGNOSTICO {
        VARCHAR id PK
        VARCHAR consulta_id FK
        VARCHAR condicion
        VARCHAR cie-10
        ENUM tipo
        ENUM severidad
        TEXT descripcion
        DATE fecha
    }
    ALERGIA {
        VARCHAR id PK
        VARCHAR paciente_id FK
        VARCHAR alergeno
        ENUM tipo
        ENUM severidad
        VARCHAR reaccion
        DATE fecha
    }
    CONSULTA {
        VARCHAR id PK
        VARCHAR paciente_id FK
        VARCHAR medico_id FK
        VARCHAR nlp_id FK "NULL si se llenó manualmente."
        ENUM tipo
        JSON datos
        BLOB firma_electronica
        ENUM estado
        DATE fecha
    }
    MEDICAMENTO {
        VARCHAR id PK
        VARCHAR fuente FK
        VARCHAR nombre
        ENUM via_administrativa
        FLOAT dosis_mg
        INT frecuencia_horas
        DATE fecha_inicio
        DATE fecha_final
    }
    SIGNOS_VITALES {
        VARCHAR id PK
        VARCHAR consulta_id FK
        INT presion_sistolica
        INT presion_diastolica
        INT frecuencia_cardiaca
        DECIMAL temperatura
        DECIMAL peso_kg
        DECIMAL altura_cm
    }
    NOTA_CLINICA {
        VARCHAR id PK
        VARCHAR consulta_id FK
        TEXT subjetivo
        TEXT objetivo
        TEXT evaluacion
        TEXT plan
        DATE fecha
    }
```