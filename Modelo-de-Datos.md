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

```mermaid
erDiagram
    EXPEDIENTE_CLINICO ||--|| FICHA_DE_IDENTIFICACION : _
    EXPEDIENTE_CLINICO ||--|| ANTECEDENTES_HEREDOFAMILIARES : _
    EXPEDIENTE_CLINICO ||--|| ANTECEDENTES_PATOLOGICOS : _
    EXPEDIENTE_CLINICO ||--|| ANTECEDENTES_NO_PATOLOGICOS : _
    EXPEDIENTE_CLINICO ||--|| PADECIMIENTO : _
    EXPEDIENTE_CLINICO ||--|| INTERROGATORIO : _
    EXPEDIENTE_CLINICO ||--|| EXPLORACION : _
    EXPEDIENTE_CLINICO ||--|| DIAGNOSTICO : _

    FICHA_DE_IDENTIFICACION {
        VARCHAR nombre_completo
        INT num_expediente
        DATE fecha_nacimiento
        ENUM sexo
        ENUM estado_civil
        ENUM escolaridad
        VARCHAR ocupacion
        VARCHAR lugar_nacimiento
        VARCHAR lugar_residencia
        VARCHAR telefono
        VARCHAR domicilio
        VARCHAR persona_responsable
        ENUM es_indigena
        VARCHAR pueblo_indigena
        VARCHAR lengua_indigena
        BOOL interprete
    }

    ANTECEDENTES_HEREDOFAMILIARES {
        ENUM diabetes
        ENUM cardiopatias
        ENUM obesidad
        ENUM hipertension
        ENUM cancer
        ENUM enfermedades_renales
        ENUM enfermedades_pulmonares
        ENUM enfermedades_neurologicas
        TEXT enfermedades_otras
    }

    ANTECEDENTES_PATOLOGICOS {
        TEXT enfermedades_cronicas
        TEXT previas_cirugias
        TEXT previas_hospitalizaciones
        TEXT alergias
        BOOL transfusiones_sanguineas
        BOOL traumatismos_relevantes
        TEXT medicamentos_actuales
        ENUM consumo_tabaco
        ENUM consumo_alcohol
        INT frecuencia_tabaco
        INT frecuencia_alcohol
        INT anos_tabaco
        INT anos_alcohol
        TEXT consumo_frecuencia_anos_otros
    }

    ANTECEDENTES_NO_PATOLOGICOS {
        TEXT alimentacion
        TEXT actividad_fisica
        TEXT vivienda
        TEXT vacunaciones
        TEXT antecedentes_ginico_obstreticos
        TEXT riesgos_laborales
    }

    PADECIMIENTO {
        TEXT motivo_consulta
        TEXT descripcion_padecimiento
        TEXT previos_tratamientos
    }

    INTERROGATORIO {
        BOOL estado_cardiovascular
        BOOL estado_respiratorio
        BOOL estado_digestivo
        BOOL estado_genitourinario
        BOOL estado_musculo_esqueletico
        BOOL estado_neurologico
        BOOL estado_endocrino
        BOOL estado_hematologico
        BOOL estado_piel_anexos
        BOOL estado_mental
        BOOL estado_organos_sentidos
        TEXT alteracion_cardiovascular
        TEXT alteracion_respiratorio
        TEXT alteracion_digestivo
        TEXT alteracion_genitourinario
        TEXT alteracion_musculo_esqueletico
        TEXT alteracion_neurologico
        TEXT alteracion_endocrino
        TEXT alteracion_hematologico
        TEXT alteracion_piel_anexos
        TEXT alteracion_mental
        TEXT alteracion_organos_sentidos
    }

    EXPLORACION {
        TEXT habitus_exterior
        INT signo_temperatura
        INT signo_tension_arterial
        INT signo_frecuencia_cardiaca
        INT signo_frecuencia_respiratoria
        INT signo_peso
        INT signo_talla
        INT signo_imc
        INT signo_saturacion_oxigeno
        TEXT exploracion_cabeza
        TEXT exploracion_cuello
        TEXT exploracion_torax
        TEXT exploracion_abdomen
        TEXT exploracion_miembros
        TEXT exploracion_genitales
    }

    DIAGNOSTICO {
        TEXT estudios_laboratorios
        TEXT estudios_gabinete
        TEXT diagnosticos
        TEXT pronostico
        TEXT indicacion_terapeutica
        VARCHAR nombre_medico
        BLOB firma_medico
        INT cedula_medico
        BLOB firma_paciente
        VARCHAR nombre_responsable
    }
```