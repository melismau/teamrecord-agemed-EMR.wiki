# 📋 Cumplimiento con NOM-004-SSA3-2012

## 📌 Información General

| **Campo** | **Valor** |
|-----------|----------|
| **Norma Oficial Mexicana** | NOM-004-SSA3-2012 |
| **Título** | Del Expediente Clínico |
| **Ámbito de Aplicación** | Establecimientos para la atención médica públicos y privados |
| **Última Reforma** | Enero 2026 (Digitalización obligatoria) |
| **Fecha de Vigencia** | 25 de enero de 2026 |
| **Software** | Sistema de Expedientes Médicos Digitales |

---

## 🎯 Objetivo de Cumplimiento

Demostrar que el sistema satisface todos los requisitos establecidos en la NOM-004-SSA3-2012 para la gestión, almacenamiento, seguridad y contenido del expediente clínico.

---

## 📊 Matriz de Cumplimiento

### 5.1 Datos Generales del Establecimiento y del Personal

| **Artículo** | **Requisito** | **Implementación** | **Entidad/Campo** | **Estado** |
|--------------|---------------|-------------------|-------------------|-----------|
| 5.1.1 | Identificación del personal médico | Registro único por cédula profesional | `MEDICO.cedula` (UNIQUE) | ✅ |
| 5.1.2 | Registro de actividades | Timestamps en cada acción | `registrado`, `actualizado` en todas las tablas | ✅ |
| 5.1.3 | Control de accesos | Roles diferenciados | Por implementar (RBAC) | 🚧 |

### 5.2 Datos del Paciente y Contenido del Expediente

| **Artículo** | **Requisito** | **Implementación** | **Entidad/Campo** | **Estado** |
|--------------|---------------|-------------------|-------------------|-----------|
| 5.2.1 | Identificación del paciente | CURP como identificador único | `PACIENTE.curp` (UNIQUE) | ✅ |
| 5.2.1 | Datos demográficos | Nombre, edad, sexo, domicilio | `PACIENTE.nombres`, `apellido_paterno`, `apellido_materno`, `nacido`, `genero`, `direccion` | ✅ |
| 5.2.2 | Interrogatorio por aparatos y sistemas | Antecedentes estructurados | `ANTECEDENTE` con tipos | ✅ |
| 5.2.3.1 | Exploración física | Signos vitales | `SIGNOS_VITALES` | ✅ |
| 5.2.3.3 | Registro de alergias | Sección visible y destacada | `ALERGIA` con severidad | ✅ |
| 5.2.3.4 | Nota de evolución | Estructura SOAP | `NOTA_CLINICA` (subjetivo/objetivo/evaluación/plan) | ✅ |
| 5.2.3.5 | Diagnósticos | Códigos CIE-10 | `DIAGNOSTICO.codigo_cie10` | ✅ |
| 5.2.3.6 | Tratamiento | Prescripciones | `MEDICAMENTO` | ✅ |
| 5.2.7 | Consentimiento informado | Procedimientos quirúrgicos e invasivos | Pendiente (`CONSENTIMIENTO`) | 🚧 |

### 5.3 Integración del Expediente Clínico

| **Artículo** | **Requisito** | **Implementación** | **Entidad/Campo** | **Estado** |
|--------------|---------------|-------------------|-------------------|-----------|
| 5.3.1 | Folio único por consulta | Identificador único | `CONSULTA.id` + `CONSULTA.folio_consulta` | ✅ |
| 5.3.2 | Vinculación de notas | Relación consulta-notas | `NOTA_CLINICA.consulta_id` FK | ✅ |
| 5.3.3 | Resultados de estudios | Almacenamiento de resultados | Pendiente (`ESTUDIO`) | 🚧 |

### 5.4 Conservación y Manejo

| **Artículo** | **Requisito** | **Implementación** | **Entidad/Campo** | **Estado** |
|--------------|---------------|-------------------|-------------------|-----------|
| 5.4.1 | Conservación mínima 5 años | Soft deletes, no eliminación física | `activo` flags, `estado` campos | ✅ |
| 5.4.2 | Resguardo en archivo clínico | Copias de seguridad automáticas | Por implementar | 🚧 |

### 5.5 Confidencialidad

| **Artículo** | **Requisito** | **Implementación** | **Entidad/Campo** | **Estado** |
|--------------|---------------|-------------------|-------------------|-----------|
| 5.5.1 | Protección de datos personales | Encriptación en tránsito y reposo | TLS + Encriptación BD | 🚧 |
| 5.5.2 | Acceso restringido | Autenticación por usuario | Autenticación JWT | 🚧 |
| 5.5.3 | Bitácora de accesos | Auditoría de consultas | Pendiente (`AUDITORIA`) | 🚧 |

### 5.6 Integridad y Autenticidad

| **Artículo** | **Requisito** | **Implementación** | **Entidad/Campo** | **Estado** |
|--------------|---------------|-------------------|-------------------|-----------|
| 5.6.1 | Firma electrónica avanzada | Firma de notas y consultas | `CONSULTA.firma_electronica` (BLOB) | 🚧 |
| 5.6.2 | Prohibición de tachaduras o alteraciones | Ediciones con trazabilidad | `NLP.datos_modificados` + auditoría | ✅ |
| 5.6.3 | Registro de fecha y hora | Timestamps en cada registro | `registrado`, `actualizado`, `fecha_hora` | ✅ |

---

## 🚧 Requisitos Pendientes

| **Requisito** | **Artículo** | **Acción Requerida** | **Prioridad** |
|---------------|--------------|---------------------|---------------|
| Consentimiento informado | 5.2.7 | Crear entidad `CONSENTIMIENTO` con firma digital | Alta |
| Resultados de estudios | 5.3.3 | Crear entidad `ESTUDIO` | Media |
| Control de accesos por roles | 5.1.3 | Implementar RBAC (Admin, Médico, Recepción) | Alta |
| Bitácora de auditoría | 5.5.3 | Crear entidad `AUDITORIA` con registro de accesos | Alta |
| Encriptación de datos | 5.5.1 | Configurar TLS + encriptación en reposo | Media |
| Firma electrónica certificada | 5.6.1 | Integración con SAT o proveedor certificado | Alta |

---

## 📝 Notas Técnicas

### Cálculo de Edad
- No se almacena campo `edad`
- Se calcula dinámicamente a partir de `PACIENTE.nacido` usando:
  ```sql
  SELECT EXTRACT(YEAR FROM AGE(CURRENT_DATE, nacido)) AS edad;
  ```

### Soft Deletes
- Ningún registro se elimina físicamente
- Se utiliza flag `activo` o `estado` para marcar registros inactivos
- Período mínimo de conservación: **5 años** desde la última consulta

### Trazabilidad
- Toda creación tiene `registrado` (timestamp)
- Toda modificación tiene `actualizado` (timestamp)
- Toda consulta (vista/exportación) debe registrarse en `AUDITORIA`

---

## 🔗 Documentos Relacionados

- [Modelo Entidad-Relación (ERD)](./Modelo%20Entidad-Relación.md)
- [Diccionario de Datos](./Diccionario%20de%20Datos.md)
- [Política de Seguridad y Confidencialidad](./Seguridad.md)
- [Flujo de Firma Electrónica](./Firma%20Electrónica.md)

---

## 📅 Historial de Revisiones

| **Versión** | **Fecha** | **Autor** | **Cambios** |
|-------------|-----------|----------|-------------|
| 1.0 | 2026-03-22 | Equipo de Desarrollo | Creación inicial de la matriz de cumplimiento |
| 1.1 | Pendiente | - | Actualización tras implementación de requisitos pendientes |

---

## ✅ Checklist de Validación

- [ ] Todos los campos requeridos por NOM-004 existen en el modelo
- [ ] Las relaciones entre entidades reflejan el flujo clínico real
- [ ] La firma electrónica se implementa según estándares SAT
- [ ] El sistema no permite eliminación física de registros
- [ ] La bitácora de auditoría registra todos los accesos
- [ ] El consentimiento informado es capturado antes de procedimientos invasivos