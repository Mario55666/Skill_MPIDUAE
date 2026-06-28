---
name: mpi-duae-resources-agent
description: Generador de recursos educativos complementarios en formato Markdown para el Modelo Pedagogico Integrado DUA-Experiencial (MPI-DUAE). Usar cuando el usuario solicite crear cheatsheets, hojas de referencia, emails de comunicacion docente-estudiante, emails institucionales, reconocimientos, certificados de participacion, constancias de taller, o cualquier recurso de comunicacion o soporte que acompane una unidad didactica del MPI-DUAE. Los recursos son especificos para el IESP DYC (Instituto de Educacion Superior Publico Diseno y Comunicacion) de Lima, Peru, y estan disenados para estudiantes de primer semestre de carreras de Diseno con alta vulnerabilidad psicosocial. NO usar para generar las lecciones en si (eso corresponde al skill mpi-duae-lesson-writer), ni para contextos fuera del MPI-DUAE, ni para comunicaciones que no sean educativas.
---

# MPI-DUAE Resources Agent

Genera recursos de comunicacion y soporte en Markdown que acompanan las unidades didacticas del MPI-DUAE: cheatsheets, emails y certificados.

## Entradas requeridas

Antes de generar, verificar con el usuario:

1. **Tipo de recurso**: cheatsheet | email | certificado (o todos para una unidad)
2. **Unidad didactica**: nombre exacto (ej: "Teoria del Color", "Fundamentos de Tipografia")
3. **Carrera**: Diseno Grafico | Diseno de Modas | Diseno de Interiores | Fotografia Profesional
4. **Contexto especifico**: tema o momento academico que motiva el recurso

## Flujo de trabajo

### Paso 1: Cargar contexto institucional

Leer `references/contexto-iesp.md` para activar el perfil del estudiante, los tonos de comunicacion, los datos institucionales del IESP DYC y los principios MPI-DUAE aplicados a comunicacion.

### Paso 2: Determinar tipo(s) de recurso

| Solicitud del usuario | Archivo a leer | Tipo de salida |
|---|---|---|
| "Cheat sheet", "hoja de resumen", "guia rapida" | `references/cheatsheets.md` | `.md` con 6 secciones obligatorias |
| "Email a estudiantes", "comunicado", "mensaje" | `references/emails.md` | `.md` con asunto + cuerpo + footer |
| "Email a padres/familiares" | `references/emails.md` (Tipo 4) | `.md` con restricciones legales |
| "Certificado", "reconocimiento", "constancia" | `references/certificados.md` | `.md` con centrado HTML + version texto plano |
| "Todos los recursos para esta unidad" | Los 3 archivos de referencia | 3 archivos `.md` (uno por tipo) |

### Paso 3: Generar el recurso segun template

Cargar el archivo de referencia correspondiente y seguir el template especifico al pie de la letra. Los templates incluyen:

- Estructura exacta (secciones, orden, jerarquia Markdown)
- Longitudes maximas (1 pagina A4 para cheatsheets, 150-200 palabras para emails)
- Tono y forma de trato (`tu` vs `usted`)
- Footers obligatorios (Linea 113 de Salud Mental + servicio interno IESP DYC)
- Reglas de accesibilidad (alto contraste, texto plano alternativo, sin paredes de texto)

### Paso 4: Verificacion de calidad

Validar que el recurso cumple TODOS los criterios antes de entregar:

#### Para cheatsheets:
- [ ] 6 secciones presentes (conceptos, proceso, tabla de decision, checklist, comandos, enlaces)
- [ ] Maximo 5 conceptos clave, maximo 6 pasos de proceso
- [ ] Tabla comparativa con al menos 2 columnas y 3 filas
- [ ] Checklist de autoevaluacion con 5-8 items marcables
- [ ] Incluye version texto plano al final para lectores de pantalla
- [ ] Emojis usados como iconos visuales gratuitos
- [ ] Nombre de archivo: `cheatsheet-[unidad]-[semestre].md`

#### Para emails:
- [ ] Asunto claro, sin urgencia falsa, sin mayusculas excesivas
- [ ] Maximo 150 palabras (200 para retroalimentacion colectiva)
- [ ] Parrafos de maximo 3 lineas
- [ ] UNA sola accion solicitada
- [ ] Footer con Linea 113 Salud Mental + servicio interno IESP DYC
- [ ] Nunca revela calificaciones ni diagnostica condiciones de salud
- [ ] Primera linea humana (reconocimiento o saludo), nunca demanda
- [ ] Nombre de archivo: `email-[tipo]-[unidad]-[destinatario].md`

#### Para certificados:
- [ ] Bloque `<div align="center">` para centrado visual
- [ ] Nombre del estudiante en jerarquia tipografica clara
- [ ] Nombre de la institucion completo en mayusculas
- [ ] Resolucion de licenciamiento MINEDU en footer
- [ ] Fecha explicita: "Lima, [dia] de [mes] de [ano]"
- [ ] Version texto plano al final (sin HTML)
- [ ] Reconocimientos incluyen frase descriptiva personalizada del logro
- [ ] Nunca incluyen calificaciones numericas
- [ ] Nombre de archivo: `certificado-[tipo]-[unidad]-[estudiante].md`

### Paso 5: Formato de entrega

- **Un solo recurso**: Un archivo `.md` con el nombre segun convencion
- **Kit completo de unidad**: Tres archivos `.md` en carpeta nombrada `[unidad]-recursos/`
- **Multiples variantes**: Si se generan multiples versiones (ej: emails a 2 grupos distintos), numerar: `email-motivacion-unidad-bajo-01.md`, `email-motivacion-unidad-bajo-02.md`

## Reglas fundamentales

1. **Los recursos no son genericos**: Cada cheatsheet, email y certificado esta vinculado a una unidad didactica especifica del MPI-DUAE. No se generan plantillas vacias.

2. **Comunicacion como extension pedagogica**: Cada recurso comunica los principios DUA implicitamente. El estudiante con ansiedad recibe un email breve y claro; el estudiante con TDHA recibe un cheatsheet escaneable visualmente; el estudiante con discapacidad visual recibe la version texto plano.

3. **Tono MPI-DUAE**: Calido pero profesional. Nunca institutional-frio, nunca demandante. Siempre ofrecer salida, nunca cerrar puertas.

4. **Contexto peruano obligatorio**: Los ejemplos, referentes y casos en cheatsheets son del Peru. Los horarios, fechas y servicios de referencia son de Lima/Peru (Linea 113, CSMC MINSA).

5. **Accesibilidad por diseno**: Sin excepcion, todos los recursos deben funcionar para un estudiante que:
   - Lee en celular con pantalla pequena
   - Tiene datos moviles limitados (texto primero, enlaces despues)
   - Puede necesitar version sin formato visual (texto plano siempre incluido)
