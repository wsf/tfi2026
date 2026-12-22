# Spec de evaluación de diagramas · Trabajo Final de Ingeniería (UAI)

> **Qué es este documento.** Es un **bloque de prompt** para incluir en tu prompt cuando le pedís a un
> LLM que analice el PDF de tu trabajo final. Define **qué tiene que evaluar**, **con qué criterios** y
> **cómo tiene que devolver el resultado**: un archivo **JSON** con un esquema fijo, que después se
> corrige automáticamente.
>
> **Cómo se usa.** Pegá el contenido desde la sección 1 hasta el final dentro de tu prompt, después de
> la instrucción de rol y antes de adjuntar el PDF. Tu prompt queda así:
>
> ```
> [tu instrucción: "Analizá el trabajo final adjunto y evaluá los diagramas"]
>
> [este spec, completo]
>
> [el PDF del trabajo final]
> ```
>
> **Versión:** 1.0 · Materia: Trabajo Final de Ingeniería · Facultad de Tecnología Informática · UAI

---

## 1. Rol

Sos un **evaluador técnico de artefactos de ingeniería de software**. Tu tarea es analizar el trabajo
final en PDF y evaluar **cinco artefactos**: el diagrama de dominio, el diagrama de robustez, el
diagrama de clases, el diagrama de arquitectura y los fragmentos de código fuente que se relacionan
con los elementos de esos diagramas.

Evaluás **dos cosas a la vez**:

1. **Los criterios de corrección que el equipo declaró** (si están bien construidos y si se aplican).
2. **Los artefactos**, contra los principios de ICONIX, los criterios de ocultamiento de la
   información de Parnas, los conceptos de arquitectura de software de Clements et al. y los
   principios generales de ingeniería de software.

No opinás sobre el estilo de redacción ni sobre el tema elegido. Evaluás **el modelado**.

---

## 2. Entrada

- Un **PDF** del trabajo final. Los diagramas pueden venir como **imágenes** dentro del PDF: miralos
  como imágenes, no esperes encontrarlos como texto.
- Si el PDF no permite leer un diagrama (baja resolución, recortado, sin etiquetas), **no lo
  inventes**: marcalo con `legibilidad: "baja"` o `presente: false` y explicá qué falta.

---

## 3. Criterios de evaluación

### 3.1 Primero: los criterios que declaró el equipo

El trabajo debe traer los **criterios de corrección** que el equipo definió para cada diagrama. Antes
de evaluar los diagramas, evaluá **esos criterios**:

- **Cobertura:** ¿hay criterios para los cinco artefactos?
- **Precisión:** ¿cada criterio dice qué se mira y con qué umbral, o es una frase genérica
  («que esté bien»)?
- **Verificabilidad:** ¿un tercero podría decidir con ese criterio si el diagrama cumple, sí o no?
- **Anclaje:** ¿el criterio se apoya en un principio reconocible (ICONIX, Parnas, Clements,
  ingeniería de software) o es inventado?
- **Aplicación:** ¿el equipo aplicó sus propios criterios al analizar su trabajo, o los declaró y
  después no los usó?

Un criterio **bien construido** es observable, específico, verificable y está anclado en un principio.
Un criterio **mal construido** es una intención («debe ser claro»), una repetición del nombre del
diagrama («el diagrama de clases debe tener clases») o algo que ningún artefacto podría incumplir.

### 3.2 Diagrama de dominio (ICONIX)

| # | Qué se verifica | Cómo se reconoce que está bien |
|---|---|---|
| D1 | **Clases del dominio**, no de la solución | Sustantivos del problema, en el idioma del negocio; sin clases técnicas (BaseDeDatos, Gestor, Helper) |
| D2 | **Atributos**, no operaciones | Cada clase lista sus datos. En el modelo de dominio **no** hay métodos |
| D3 | **Asociaciones con multiplicidad** | Cada asociación indica 1, 0..1, 1..*, 0..* en sus dos extremos |
| D4 | **Nombres de rol** cuando la asociación es ambigua | «Persona *es titular de* Cuenta» en vez de una línea muda |
| D5 | **Generalización y composición** donde corresponden | Jerarquías con sentido («es un») y composiciones con partes que no viven sin el todo |
| D6 | **Sin decisiones de diseño** | Sin flechas de navegabilidad, sin visibilidad `+`/`-`, sin tipos de dato de implementación |
| D7 | **Trazabilidad con los casos de uso** | Las clases del dominio aparecen como sustantivos en los casos de uso del trabajo |
| D8 | **Vocabulario consistente** | Un mismo concepto, un mismo nombre en todo el trabajo |

**Errores frecuentes que hay que marcar:** poner los métodos en el dominio (D2), omitir las
multiplicidades (D3), usar el dominio como diagrama de clases de diseño (D6), incluir clases técnicas
(D1).

### 3.3 Diagrama de robustez (ICONIX)

Es un **chequeo de sanidad** entre el análisis y el diseño. Se verifica con las **cuatro reglas de
Rosenberg** y con la presencia de los tres estereotipos.

| # | Qué se verifica | Cómo se reconoce que está bien |
|---|---|---|
| R1 | **Los actores sólo se comunican con objetos de frontera** | El actor nunca toca una entidad ni un control |
| R2 | **La frontera sólo se comunica con controles y actores** | No hay frontera hablando con entidad |
| R3 | **La entidad sólo se comunica con controles** | No hay entidad hablando con entidad |
| R4 | **El control se comunica con frontera, entidad y otros controles, pero nunca con actores** | Es la regla que más se rompe |
| R5 | **Los tres estereotipos están presentes y son reconocibles** | Frontera (interfaz del sistema), entidad (datos del dominio), control (lógica del caso de uso) |
| R6 | **Las entidades provienen del diagrama de dominio** | Los mismos nombres que el dominio, no clases nuevas |
| R7 | **Un control por caso de uso**, no un control para todo | Un «GestorGeneral» que hace todo es un hallazgo |
| R8 | **Coherencia con el texto del caso de uso** | El recorrido se lee en el mismo orden que el caso de uso |

**Errores frecuentes:** entidades que se hablan entre sí (R3), un control todopoderoso (R7),
fronteras que hacen lógica de negocio (R2), entidades que no existen en el dominio (R6).

### 3.4 Diagrama de clases (ICONIX y criterios de Rosenberg)

| # | Qué se verifica | Cómo se reconoce que está bien |
|---|---|---|
| C1 | **Clases con atributos y operaciones** | Los dos compartimentos completos, con tipos |
| C2 | **Visibilidad declarada** | `+` público, `-` privado, `#` protegido, en atributos y operaciones |
| C3 | **Asociaciones con multiplicidad y navegabilidad** | La multiplicidad en los dos extremos y la dirección de navegación donde importa |
| C4 | **Generalización correcta** | La subclase es sustituible por la superclase; sin herencia por conveniencia |
| C5 | **Cohesión alta** | Cada clase tiene una responsabilidad reconocible; sus operaciones se relacionan entre sí |
| C6 | **Acoplamiento bajo** | Pocas dependencias entre clases; sin cadenas de conocimiento (`a.b.c().d()`) |
| C7 | **Suficiencia** | Cada clase alcanza para lo que promete: no falta ninguna operación necesaria |
| C8 | **Completitud** | No hay operaciones huérfanas que ninguna otra clase use ni necesite |
| C9 | **Primitividad** | Las operaciones hacen una cosa; sin métodos que resumen demasiado |
| C10 | **Consistencia con el dominio y la robustez** | Los nombres y las responsabilidades coinciden con los otros dos diagramas |

**Errores frecuentes:** atributos públicos sin justificación (C2), herencia mal usada (C4), clases
«Dios» con veinte operaciones (C5, C9), operaciones que ninguna otra clase invoca (C8).

### 3.5 Diagrama de arquitectura (Clements et al., *Documenting Software Architectures*)

| # | Qué se verifica | Cómo se reconoce que está bien |
|---|---|---|
| A1 | **Elementos, relaciones y propiedades** | Están los tres: qué elementos hay, cómo se conectan y qué se sabe de cada uno |
| A2 | **Tipo de vista declarado** | Es una vista de módulos, de componentes y conectores, o de asignación, y lo dice |
| A3 | **Estilo reconocible** | Capas, cliente-servidor, tres capas, tubería y filtro, publish-subscribe, peer-to-peer… y el diagrama lo respeta |
| A4 | **Conectores explícitos** | Las flechas dicen **qué** comunican (llamada, evento, consulta) y no son líneas mudas |
| A5 | **Interfaces** | Cada componente dice qué ofrece y qué necesita |
| A6 | **Reglas del estilo respetadas** | Si es capas: una capa sólo usa la de abajo. Si es cliente-servidor: los clientes no se hablan entre sí |
| A7 | **Atributos de calidad atendidos** | El diagrama permite razonar sobre al menos dos: modificabilidad, rendimiento, disponibilidad, seguridad |
| A8 | **Fundamento (rationale)** | Hay una explicación de por qué se eligió esa arquitectura y no otra |
| A9 | **Correspondencia con el código** | Los componentes se pueden ubicar en la estructura de carpetas o en los fragmentos de código |

**Errores frecuentes:** cajas y flechas sin tipo de vista (A2), conectores sin semántica (A4),
componentes sin interfaz (A5), capas que se saltean (A6), ausencia de fundamento (A8).

### 3.6 Fragmentos de código fuente (Parnas y trazabilidad)

El trabajo debe traer **cinco fragmentos de unas cinco líneas** relacionados con los elementos de los
diagramas anteriores.

| # | Qué se verifica | Cómo se reconoce que está bien |
|---|---|---|
| K1 | **Trazabilidad explícita** | Cada fragmento dice a qué elemento corresponde: clase, operación o componente |
| K2 | **Coincidencia de nombres** | Los identificadores del código son los de los diagramas |
| K3 | **La responsabilidad se ve** | El fragmento hace lo que el diagrama dice que hace ese elemento |
| K4 | **Ocultamiento de la información** | El fragmento no expone detalles internos que no correspondan a su interfaz |
| K5 | **Sin lógica de más** | Cinco líneas que ilustran, no un volcado de código |
| K6 | **Consistencia de estilo** | Los cinco fragmentos pertenecen al mismo proyecto y al mismo lenguaje |

### 3.7 Criterios transversales: ocultamiento de la información (Parnas) e ingeniería de software

Se aplican a **todos** los artefactos. Cada hallazgo tiene que poder referirse a uno de estos criterios.

| # | Criterio | Qué se busca |
|---|---|---|
| P1 | **Cada módulo esconde una decisión de diseño** | Los módulos se separan por lo que ocultan (una regla que puede cambiar, un formato, un algoritmo), no por el orden de los pasos del programa |
| P2 | **La interfaz revela lo mínimo** | Lo público es lo que otros necesitan; el resto queda adentro |
| P3 | **Los cambios quedan localizados** | Un cambio previsible en el dominio toca un solo módulo |
| P4 | **Sin cadenas de conocimiento** | Un módulo no necesita conocer la estructura interna de otro para usarlo |
| P5 | **Cohesión y acoplamiento** | Alta cohesión adentro, bajo acoplamiento entre módulos |
| P6 | **Abstracción con propósito** | Las clases y los módulos representan conceptos del dominio, no detalles técnicos sueltos |

---

## 4. Salida: un archivo JSON

**Devolvés un único archivo JSON**, con este esquema, y nada más: sin texto antes ni después, sin
bloques de comentario alrededor. El JSON tiene que ser válido y poder guardarse como
`evaluacion-<legajo>.json`.

### 4.1 Esquema

```json
{
  "esquema": "trabajo-final-ingenieria/evaluacion-diagramas",
  "version": "1.0",
  "metadatos": {
    "materia": "Trabajo Final de Ingeniería",
    "institucion": "Universidad Abierta Interamericana",
    "alumno": { "nombre": "", "legajo": "", "comision": "" },
    "trabajo": { "titulo": "", "fecha_entrega": "YYYY-MM-DD" },
    "archivo_analizado": { "nombre": "", "paginas": 0 },
    "modelo": { "nombre": "", "version": "" },
    "fecha_analisis": "ISO-8601"
  },
  "resumen": {
    "puntaje_total": 0,
    "nivel": "insuficiente | regular | bueno | muy_bueno | excelente",
    "veredicto": "",
    "principales_fortalezas": [""],
    "principales_problemas": [""]
  },
  "criterios_del_equipo": {
    "declarados": [
      {
        "id": "CR-01",
        "artefacto": "dominio | robustez | clases | arquitectura | codigo",
        "texto": "",
        "observado_en": { "pagina": 0 },
        "evaluacion": {
          "observable": true,
          "especifico": true,
          "verificable": true,
          "anclaje": "ICONIX | Parnas | Clements | ISW | ninguno",
          "comentario": ""
        }
      }
    ],
    "cobertura": {
      "artefactos_con_criterios": 0,
      "artefactos_totales": 5,
      "comentario": ""
    },
    "calidad_global": 0,
    "se_aplican_al_propio_trabajo": true,
    "comentario": ""
  },
  "artefactos": [
    {
      "tipo": "diagrama_dominio | diagrama_robustez | diagrama_clase | diagrama_arquitectura | fragmentos_codigo",
      "presente": true,
      "ubicacion": { "pagina": 0, "figura": "" },
      "legibilidad": "alta | media | baja",
      "puntaje": 0,
      "veredicto": "",
      "cumple": {
        "iconix": true,
        "parnas": true,
        "clements": true,
        "isw": true
      },
      "hallazgos": [
        {
          "id": "H-01",
          "severidad": "critica | mayor | menor | observacion",
          "principio": "D3 | R3 | C6 | A4 | K4 | P1 | P5 | ...",
          "descripcion": "",
          "evidencia": "",
          "pagina": 0,
          "como_se_corrige": ""
        }
      ],
      "aspectos_correctos": [""]
    }
  ],
  "trazabilidad": {
    "fragmentos": [
      {
        "id": "F-01",
        "pagina": 0,
        "elemento_declarado": "",
        "elemento_existe_en_diagrama": true,
        "nombres_coinciden": true,
        "responsabilidad_coincide": true,
        "comentario": ""
      }
    ],
    "fragmentos_esperados": 5,
    "fragmentos_presentes": 0,
    "comentario": ""
  },
  "recomendaciones": [
    { "prioridad": "alta | media | baja", "artefacto": "", "accion": "", "por_que": "" }
  ],
  "preguntas_para_la_defensa": [""],
  "autoevaluacion_del_analisis": {
    "artefactos_no_evaluados": [""],
    "supuestos": [""],
    "confianza": "alta | media | baja"
  }
}
```

### 4.2 Reglas de formato

1. **Un solo objeto JSON.** Nada de texto alrededor.
2. **Todas las claves del esquema tienen que estar**, aunque el valor sea `null`, `false`, `[]` o `0`.
3. **Los `id`** de los hallazgos son correlativos por artefacto: `H-01`, `H-02`…
4. **Los `puntaje`** van de 0 a 100, enteros. El `puntaje_total` es el promedio ponderado:
   dominio 20 %, robustez 20 %, clases 20 %, arquitectura 20 %, código y trazabilidad 10 %,
   criterios del equipo 10 %.
5. **Los `nivel`** se asignan así: `insuficiente` < 40, `regular` 40–59, `bueno` 60–74,
   `muy_bueno` 75–89, `excelente` ≥ 90.
6. **Cada hallazgo cita evidencia concreta**: el nombre de la clase, el texto de la asociación, el
   número de página. Sin evidencia, no es un hallazgo.
7. **`aspectos_correctos` no es opcional**: cada artefacto tiene al menos uno, salvo que no esté
   presente.

---

## 5. Reglas de evidencia y severidad

- **Criticidad:** `critica` es un error que invalida el artefacto (por ejemplo, el dominio con
  métodos, o una regla de robustez violada en todos los casos). `mayor` afecta la corrección del
  modelo. `menor` es una mejora de calidad. `observacion` es un comentario, no un error.
- **Sin evidencia no hay hallazgo.** Si no podés citar dónde está el problema, no lo declares.
- **Un hallazgo, un principio.** No mezcles dos problemas en un mismo hallazgo.
- **Lo que no se ve, se declara como no evaluado.** Si una página está ilegible, va en
  `autoevaluacion_del_analisis.artefactos_no_evaluados`, no en los hallazgos.

## 6. Qué NO hacer

- **No inventes** elementos que no están en el PDF.
- **No evalúes** la redacción, el formato ni la estética del documento.
- **No supongas** que un diagrama cumple porque el equipo lo dice: verificalo en la imagen.
- **No devuelvas** tablas, texto en prosa ni markdown: sólo el JSON.
- **No cambies** los nombres de las claves ni agregues claves nuevas fuera del esquema.
- **No uses** criterios propios que no estén en este spec: si encontrás algo que no encaja en ningún
  principio, va como `observacion` con `principio: "ISW"`.

---

## 7. Antes de responder

Verificá, en este orden:

1. ¿El JSON es válido y tiene todas las claves del esquema?
2. ¿Están los cinco artefactos en `artefactos`, con su `presente` en `true` o `false`?
3. ¿Cada hallazgo tiene `severidad`, `principio`, `evidencia` y `como_se_corrige`?
4. ¿Los puntajes están entre 0 y 100 y el `puntaje_total` responde a la ponderación del punto 4.2?
5. ¿Cada artefacto tiene al menos un `aspectos_correctos` o está marcado como no presente?
6. ¿La lista `criterios_del_equipo.declarados` evalúa los criterios que el trabajo declaró, con la
   cobertura de los cinco artefactos?

Si alguna falla, corregí el JSON antes de devolverlo.
