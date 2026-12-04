# Esquema de la wiki técnica MATRIX v2

## Evidencia y privacidad

- Usa solo fuentes Markdown anonimizadas y autorizadas.
- Cada afirmación factual debe terminar con una cita existente `[R-######]`.
- No inventes causas, síntomas, procedimientos, resultados, frecuencias ni relaciones.
- Si una fuente no registra un dato, escribe `no registrado`.
- No copies datos personales ni contenidos de `raw/`, `limpio/` o `datos_privados/`.
- Si detectas información identificable en una fuente anonimizada, detén la ingesta.
- Mantén en español la documentación de la wiki y conserva las variantes textuales
  sin convertir errores de escritura en hechos técnicos.

## Tipos de página y nombres canónicos

Los tipos permitidos son `falla`, `modelo`, `maquina`, `procedimiento`, `repuesto`,
`pendiente` y `frecuencia`. Toda página declara `tipo`, `catalogo_id`,
`nivel_conocimiento`, `para_capacitacion` y `origen` en su encabezado YAML.

El nombre de archivo se forma con el tipo, el ID y el nombre canónico del catálogo,
por ejemplo `falla-mot-01-franjas-blancas.md`. Los nombres de fallas provienen de
`motivos.json`; modelos y máquinas, de `equipos.json`; repuestos, de `repuestos.json`.
Los demás tipos solo se crean asociados a un ID controlado de T03/T04. Nunca derives
el nombre de una página del texto libre de un reporte.

Mantén una sola página por ID canónico y tipo. Las frases alternativas se conservan
como citas dentro de esa página; no generan páginas duplicadas.

## Niveles de conocimiento

- `registrado`: evidencia en al menos un reporte.
- `frecuente`: evidencia en al menos tres reportes distintos.
- `estándar`: evidencia en al menos cinco reportes distintos.

Estos umbrales son una propuesta pendiente de validación técnica. Solo `estándar`
puede marcarse `para_capacitacion: true`; los otros niveles siempre deben marcarse
`false`. No eleves un nivel ni fabriques citas para alcanzar un umbral.

## Estructura de página

```markdown
---
tipo: falla
catalogo_id: MOT-01
nivel_conocimiento: registrado
para_capacitacion: false
origen: sintético
---
# Franjas blancas
## Evidencia
- Síntoma descrito por la fuente. [R-######]
## Enlaces
- [[modelo-eqm-01-modelo-sintetico-dtf-1-cabezal-300-mm]]
```

Cada cita debe existir como archivo fuente y cada enlace `[[pagina]]` debe resolver
a un Markdown de la misma bóveda. Usa el ID de catálogo para las entidades; el texto
libre citado no altera la identidad de la página.

## Tipos y contenido

| Tipo | Contenido previsto |
|---|---|
| `falla` | Un motivo canónico, sus frases citadas, casos y resultados observados. |
| `modelo` | Modelo del catálogo, línea y especificaciones registradas. |
| `maquina` | Historial de un código de máquina anonimizado, asociado a su modelo. |
| `procedimiento` | Pasos y resultados que aparecen en reportes, con citas. |
| `repuesto` | Repuesto canónico, categoría propuesta y reportes de respaldo. |
| `pendiente` | Recomendación o acción pendiente, sin presentarla como realizada. |
| `frecuencia` | Conteo reproducible, reportes incluidos y periodo si está registrado. |

No uses ejemplos de bombas o compresores en esta versión del esquema. Los fixtures
de validación de T06 usan exclusivamente impresoras sintéticas.

## Verificación

Desde la raíz del proyecto:

```powershell
python scripts/verificar_esquema.py
```

El comando usa por defecto el wiki sintético de `pruebas/datos_esquema/` y verifica
JSON, identidad de este archivo con `CLAUDE.md`, IDs y nombres canónicos, niveles,
citas y enlaces. Para revisar otro conjunto, indica explícitamente `--wiki` y
`--fuentes`; no uses carpetas privadas como fuentes.
