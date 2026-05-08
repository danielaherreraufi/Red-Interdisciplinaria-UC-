# Convenciones y Estándares

Este documento define los estándares, nomenclatura y convenciones para el registro histórico de actividades institucionales.

## 📛 Códigos de Institución

### Formato

```
INSTITUCION_XXX
```

### Reglas

- Palabra "INSTITUCION" en mayúsculas
- Seguido de guion bajo `_`
- Número de 3 dígitos (001, 002, 003, etc.)
- Siempre en mayúsculas

### Ejemplos Válidos

```
INSTITUCION_001
INSTITUCION_002
INSTITUCION_050
INSTITUCION_999
```

### Ejemplos Inválidos

```
Institucion_001    ❌ Mayúsculas inconsistentes
INST_001           ❌ Código muy corto
INSTITUCION_01     ❌ Solo 2 dígitos
INST-001           ❌ Guion en lugar de guion bajo
```

## 📁 Estructura de Carpetas

### Estructura Estándar

```
instituciones/
└── INSTITUCION_XXX/
    ├── 2026/
    │   ├── Q1/
    │   │   └── actividades-2026-Q1.csv
    │   ├── Q2/
    │   ├── Q3/
    │   └── Q4/
    ├── 2025/
    └── 2024/
```

### Niveles Jerárquicos

1. `instituciones/` - Carpeta raíz
2. `INSTITUCION_XXX/` - Código de institución
3. `YYYY/` - Año (formato 4 dígitos)
4. `QX/` - Trimestre (Q1, Q2, Q3, Q4)

### Reglas

- No usar espacios en nombres de carpetas
- No usar caracteres especiales (excepto guion bajo)
- Nombres en mayúsculas o minúsculas consistentes
- Años en formato YYYY (2026, no 26)
- Trimestres en formato Q# (Q1, no q1)

## 📄 Nomenclatura de Archivos

### Formato Principal

```
actividades-YYYY-Q#.csv
```

### Ejemplos

```
actividades-2026-Q1.csv
actividades-2026-Q2.csv
actividades-2025-Q1.csv
```

### Formato Alternativo (por mes)

```
actividades-YYYY-MM-DD.csv
```

### Ejemplos Alternativos

```
actividades-2026-05-08.csv
actividades-2026-01-15.csv
```

### Reglas

- Usar guiones `-` como separadores
- Fechas en formato ISO 8601
- Extensión: `.csv` para datos tabulares
- Nombres en minúsculas
- NO incluir caracteres especiales

## 📅 Formato de Fechas

### Estándar Internacional (ISO 8601)

```
YYYY-MM-DD
```

### Componentes

- `YYYY` - Año (4 dígitos): 2026
- `MM` - Mes (2 dígitos con cero): 01, 05, 12
- `DD` - Día (2 dígitos con cero): 01, 08, 31

### Ejemplos Válidos

```
2026-05-08
2026-01-01
2026-12-31
2025-03-15
```

### Ejemplos Inválidos

```
05-08-2026    ❌ Formato MM-DD-YYYY
2026/05/08    ❌ Barras en lugar de guiones
26-05-08      ❌ Año de 2 dígitos
2026-5-8      ❌ Dígitos sin cero inicial
```

## 🏷️ Tipos de Actividad

### Categorías Estándar

| Código | Nombre | Descripción |
|--------|--------|-------------|
| Academica | Académica | Clases, seminarios, cursos, talleres |
| Investigacion | Investigación | Proyectos, publicaciones, colaboraciones |
| Extension | Extensión | Servicios comunitarios, consultoría |
| Administrativa | Administrativa | Reuniones, capacitaciones internas |
| Evento | Evento | Conferencias, ferias, exposiciones |
| Capacitacion | Capacitación | Cursos, diplomados, certificaciones |
| Otra | Otra | Actividades que no caben en categorías previas |

### Formato

- PascalCase (primera letra mayúscula)
- Sin espacios
- Sin acentos en el código

### Ejemplos Correctos

```
Academica
Investigacion
Capacitacion
Extension
```

### Ejemplos Incorrectos

```
academica       ❌ Minúsculas
ACADEMICA       ❌ Mayúsculas
Académica       ❌ Acentos
Actividad Academica  ❌ Espacios
```

## 🔄 Estados de Actividad

### Valores Permitidos

| Estado | Descripción |
|--------|-------------|
| Completada | Actividad ya realizada |
| En progreso | Actividad en desarrollo o ejecución |
| Planeada | Actividad programada para el futuro |

### Formato

- PascalCase para palabras simples (Completada)
- Minúsculas para frases (En progreso)

## 📊 Formato de Datos

### Archivos CSV

#### Delimitador
- Carácter: `,` (coma)
- Encoding: UTF-8

#### Encabezados
- Primera fila: nombres de campos
- Separados por comas
- Sin espacios alrededor de comas

#### Ejemplo Válido

```csv
fecha,institucion,tipo_actividad,titulo,descripcion,responsable,duracion_horas,participantes,ubicacion,estado
2026-05-08,INSTITUCION_001,Academica,Seminario Python,Introducción a Python,Dr. Juan Pérez,3,25,Aula 101,Completada
2026-05-15,INSTITUCION_001,Investigacion,Proyecto X,Reunión inicial,Dra. María García,2,8,Virtual,Completada
```

#### Valores con Comas

Si un valor contiene comas, debe ir entre comillas dobles:

```csv
fecha,institucion,tipo_actividad,titulo
2026-05-08,INSTITUCION_001,Academica,"Seminario: Python, R, y Julia"
```

### Archivos JSON

#### Estructura

```json
{
  "actividades": [
    {
      "fecha": "2026-05-08",
      "institucion": "INSTITUCION_001",
      "tipo_actividad": "Academica",
      "titulo": "Seminario de Python",
      "descripcion": "Introducción a Python para estudiantes",
      "responsable": "Dr. Juan Pérez",
      "duracion_horas": 3,
      "participantes": 25,
      "ubicacion": "Aula 101",
      "estado": "Completada"
    }
  ]
}
```

#### Reglas

- Usar comillas dobles `"` para strings
- Indentación: 2 espacios
- Encoding: UTF-8

## 🔢 Campos Específicos

### Duración en Horas

- Tipo: Número decimal
- Formato: 0.5, 1, 1.5, 2, etc.
- Rango sugerido: 0.25 a 8 horas
- Opcional

### Cantidad de Participantes

- Tipo: Número entero
- Formato: 1, 5, 25, 100, etc.
- Mínimo: 1
- Opcional

### Ubicación

- Tipo: String
- Máximo: 100 caracteres
- Ejemplos: "Aula 101", "Campus Virtual", "Videoconferencia Zoom"
- Opcional

## ✅ Checklist de Validación

Antes de enviar un PR, verifica:

- [ ] Estructura de carpetas: `instituciones/INSTITUCION_XXX/YYYY/QX/`
- [ ] Nombre de archivo: `actividades-YYYY-Q#.csv`
- [ ] Fechas en formato: YYYY-MM-DD
- [ ] Códigos de institución: INSTITUCION_XXX (3 dígitos)
- [ ] Tipos de actividad válidos
- [ ] Estados válidos: Completada, En progreso, Planeada
- [ ] Todos los campos obligatorios completos
- [ ] Sin caracteres especiales en nombres de archivo
- [ ] Encoding UTF-8
- [ ] CSV bien formado (comillas en valores con comas)
- [ ] Valores numéricos sin comillas

## 📚 Referencias

- [ISO 8601 - Dates and times](https://en.wikipedia.org/wiki/ISO_8601)
- [RFC 4180 - CSV Format](https://tools.ietf.org/html/rfc4180)
- [JSON Specification](https://www.json.org/)

---

**Última actualización:** 2026-05-08  
**Versión:** 1.0.0
