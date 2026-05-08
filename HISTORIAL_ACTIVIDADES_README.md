# Registro Histórico de Actividades Institucionales

## 📋 Propósito y Alcance

Este repositorio funciona como un **archivo histórico centralizado** de las actividades realizadas por las instituciones participantes de la red. Su objetivo es:

- ✅ Documentar y centralizar todas las actividades institucionales
- ✅ Facilitar la búsqueda y recuperación de información histórica
- ✅ Mantener consistencia en los formatos de registro
- ✅ Generar reportes y análisis de actividades por institución
- ✅ Crear una base de datos versionada y auditable

## 🏗️ Estructura del Repositorio

```
Red-Interdisciplinaria-UC/
├── README.md
├── CONTRIBUYENDO.md
├── CONVENCIONES.md
├── templates/
│   ├── activity-template.csv
│   └── activity-template.json
├── instituciones/
│   ├── INSTITUCION_001/
│   │   ├── 2026/
│   │   │   ├── Q1/
│   │   │   │   └── actividades-2026-Q1.csv
│   │   │   ├── Q2/
│   │   │   ├── Q3/
│   │   │   └── Q4/
│   │   ├── 2025/
│   │   └── 2024/
│   ├── INSTITUCION_002/
│   ├── INSTITUCION_003/
│   └── ...
├── documentos/
│   ├── diccionario-datos.md
│   ├── guia-usuarios.md
│   └── faq.md
├── scripts/
│   ├── validar-datos.py
│   └── generar-reportes.py
└── reportes/
    └── resumen-anual-2025.md
```

## 📊 Tipos de Actividades Soportadas

Este registro puede documentar:

- **Académica**: Clases, seminarios, cursos, talleres
- **Investigación**: Proyectos, publicaciones, colaboraciones
- **Extensión**: Servicios comunitarios, consultoría
- **Administrativa**: Reuniones, capacitaciones internas
- **Evento**: Conferencias, ferias, exposiciones
- **Capacitación**: Cursos, diplomados, certificaciones
- **Otra**: Actividades especiales según la institución

## 🔧 Campos Principales

| Campo | Tipo | Descripción | Obligatorio |
|-------|------|-------------|:-----------:|
| `fecha` | Date | Fecha de la actividad (YYYY-MM-DD) | ✅ |
| `institucion` | String | Código de institución (INSTITUCION_XXX) | ✅ |
| `tipo_actividad` | Enum | Categoría de la actividad | ✅ |
| `titulo` | String | Nombre/título de la actividad | ✅ |
| `descripcion` | Text | Descripción detallada | ✅ |
| `responsable` | String | Persona responsable | ✅ |
| `duracion_horas` | Decimal | Duración en horas | ❌ |
| `participantes` | Integer | Cantidad de participantes | ❌ |
| `ubicacion` | String | Ubicación física/virtual | ❌ |
| `estado` | Enum | Completada / En progreso / Planeada | ✅ |

Ver [documentos/diccionario-datos.md](documentos/diccionario-datos.md) para detalles completos.

## 🚀 Quick Start

### Para Instituciones Participantes

1. **Localiza tu carpeta institucional:**
   ```
   instituciones/INSTITUCION_001/
   ```

2. **Crea la estructura de trimestre (si no existe):**
   ```
   2026/Q1/
   ```

3. **Descarga la plantilla:**
   - [templates/activity-template.csv](templates/activity-template.csv)

4. **Completa tus registros** siguiendo [CONVENCIONES.md](CONVENCIONES.md)

5. **Valida tus datos:**
   ```bash
   python scripts/validar-datos.py instituciones/INSTITUCION_001/2026/Q1/
   ```

6. **Crea un Pull Request:**
   - Título: `Add Q1 2026 activities - INSTITUCION_001`
   - Lee [CONTRIBUYENDO.md](CONTRIBUYENDO.md) para más instrucciones

### Para Administradores

**Generar reporte consolidado:**
```bash
python scripts/generar-reportes.py --año 2026 --trimestre Q1
```

## 📝 Documentación Principal

- **[CONTRIBUYENDO.md](CONTRIBUYENDO.md)** - Guía completa para contribuir
- **[CONVENCIONES.md](CONVENCIONES.md)** - Estándares y nomenclatura
- **[diccionario-datos.md](documentos/diccionario-datos.md)** - Definición de todos los campos
- **[guia-usuarios.md](documentos/guia-usuarios.md)** - Tutorial paso a paso
- **[faq.md](documentos/faq.md)** - Preguntas frecuentes

## 🔒 Privacidad y Confidencialidad

- **NO incluir** datos sensibles como números de identificación personal
- **Cumplir** con regulaciones locales de protección de datos
- **Consultar** [CONTRIBUYENDO.md#privacidad](CONTRIBUYENDO.md) para más información

## 🤝 Soporte

- **Preguntas generales:** Abre un [issue](../../issues/new)
- **Sugerencias:** Usa [Discussions](../../discussions)
- **Reportar errores:** [Nuevo bug report](../../issues/new?labels=bug)

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver [LICENSE](LICENSE) para más detalles.

---

**Última actualización:** 2026-05-08  
**Versión:** 1.0.0
