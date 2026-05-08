# Guía de Contribución

¡Bienvenido al registro histórico institucional! Esta guía te explica cómo contribuir con tus datos de actividades.

## 📌 Antes de Empezar

Asegúrate de:
- Leer el [README.md](README.md) para entender el propósito del proyecto
- Revisar [CONVENCIONES.md](CONVENCIONES.md) para los estándares
- Consultar el [diccionario de datos](documentos/diccionario-datos.md)

## 🔄 Flujo de Contribución

### 1. Preparar tus Datos

Descarga la plantilla:
- **CSV:** [templates/activity-template.csv](templates/activity-template.csv)
- **JSON:** [templates/activity-template.json](templates/activity-template.json)

### 2. Crear la Estructura de Carpetas

Crea la siguiente estructura siguiendo el patrón:

```
instituciones/
└── INSTITUCION_XXX/
    └── 2026/
        └── Q1/
            └── actividades-2026-Q1.csv
```

Donde:
- `INSTITUCION_XXX` es tu código de institución (ej: `INSTITUCION_001`)
- `2026` es el año
- `Q1` es el trimestre (Q1, Q2, Q3, Q4)

### 3. Completar el Archivo de Actividades

Usa la plantilla CSV y completa todos los campos obligatorios:

```csv
fecha,institucion,tipo_actividad,titulo,descripcion,responsable,duracion_horas,participantes,ubicacion,estado
2026-05-08,INSTITUCION_001,Academica,Seminario Python,Introducción a Python,Dr. Juan Pérez,3,25,Aula 101,Completada
2026-05-15,INSTITUCION_001,Investigacion,Proyecto X análisis,Reunión inicial,Dra. María García,2,8,Virtual,Completada
```

**Campos obligatorios:**
- `fecha` (formato YYYY-MM-DD)
- `institucion` (formato INSTITUCION_XXX)
- `tipo_actividad` (una categoría válida)
- `titulo` (nombre de la actividad)
- `descripcion` (detalle de la actividad)
- `responsable` (persona a cargo)
- `estado` (Completada / En progreso / Planeada)

### 4. Validar tus Datos

**Con Python instalado:**
```bash
python scripts/validar-datos.py instituciones/INSTITUCION_001/2026/Q1/
```

**Sin Python:** Verifica manualmente:
- Todos los campos obligatorios están completos
- Fechas en formato YYYY-MM-DD
- Tipos de actividad válidos
- Estados válidos

### 5. Crear un Pull Request

#### Opción A: GitHub Web (Más fácil)

1. Ve a la carpeta `instituciones/INSTITUCION_XXX/2026/Q1/`
2. Haz clic en "Add file" → "Upload files"
3. Carga tu archivo `actividades-2026-Q1.csv`
4. Haz clic en "Commit changes"
5. Selecciona "Create a new branch for this commit"
6. Nombra la rama: `add-activities-INSTITUCION_001-Q1-2026`
7. Haz clic en "Propose changes"
8. Completa el formulario del Pull Request

#### Opción B: Git CLI (Más control)

```bash
# Clonar el repositorio
git clone https://github.com/danielaherreraufi/Red-Interdisciplinaria-UC-.git
cd Red-Interdisciplinaria-UC-

# Crear una rama
git checkout -b add-activities-INSTITUCION_001-Q1-2026

# Añadir los archivos
git add instituciones/INSTITUCION_001/2026/Q1/actividades-2026-Q1.csv

# Commit
git commit -m "Add Q1 2026 activities - INSTITUCION_001"

# Push
git push origin add-activities-INSTITUCION_001-Q1-2026
```

Luego ve a GitHub y crea el Pull Request.

## 📝 Plantilla de Pull Request

Cuando crees un PR, completa esta información:

```markdown
## Descripción
Añado actividades del Q1 2026 de INSTITUCION_001

## Tipo de Cambio
- [x] Nuevas actividades
- [ ] Actualización de actividades existentes
- [ ] Corrección de errores

## Estadísticas
- Total de actividades: 5
- Participantes totales: 45
- Horas totales: 12

## Checklist de Validación
- [x] He seguido las convenciones de nomenclatura
- [x] He validado los datos
- [x] Todas las fechas están en formato YYYY-MM-DD
- [x] Todos los campos obligatorios están completos
- [x] No he incluido datos sensibles
```

## 🔍 Revisión y Aprobación

1. **Validación automática:** GitHub workflows verificarán automáticamente:
   - Formato de archivos
   - Integridad de datos
   - Cumplimiento de convenciones

2. **Revisión manual:** Un administrador verificará:
   - Calidad de los datos
   - Completitud de información
   - Cumplimiento de políticas

3. **Merge:** Una vez aprobado, tu PR se fusionará a main

## ❌ Errores Comunes

### Error: "Fecha no válida"
**Causa:** Formato de fecha incorrecto  
**Solución:** Usa siempre `YYYY-MM-DD` (ejemplo: `2026-05-08`)

### Error: "Código de institución incorrecto"
**Causa:** Código no válido o no registrado  
**Solución:** Verifica el formato `INSTITUCION_XXX` (3 dígitos)

### Error: "Campo obligatorio vacío"
**Causa:** Falta un campo requerido  
**Solución:** Completa todos los campos marcados como ✅

### Error: "Tipo de actividad no válido"
**Causa:** Valor no reconocido  
**Solución:** Usa uno de estos:
- Academica
- Investigacion
- Extension
- Administrativa
- Evento
- Capacitacion
- Otra

## 🔒 Privacidad y Datos Sensibles

### ⚠️ NO incluyas:
- Números de identificación personal (cédula, pasaporte)
- Correos electrónicos personales
- Información médica o financiera
- Datos que violen la privacidad de individuos

### ✅ Sí incluye:
- Nombres completos (si son públicos)
- Títulos y roles profesionales
- Información general sobre actividades
- Datos estadísticos agregados

## 📞 Ayuda y Soporte

- **Preguntas generales:** Abre un [issue](../../issues/new)
- **Dudas sobre convenciones:** Ver [CONVENCIONES.md](CONVENCIONES.md)
- **Dudas sobre campos:** Ver [diccionario-datos.md](documentos/diccionario-datos.md)
- **Ayuda técnica:** [GitHub Discussions](../../discussions)

## 📄 Licencia

Al contribuir, aceptas que tu trabajo estará bajo la licencia MIT.

---

¡Gracias por contribuir al registro histórico institucional! 🎉
