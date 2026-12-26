# Práctica Web Semántica

- **Universidad:** Universidade da Coruña — Facultad de Informática
- **Titulación:** Máster Universitario en Ingeniería Informática (MUEI)
- **Asignatura:** Recuperación de Información y Web Semántica (RIWS)
- **Curso:** 2026/2027
- **Convocatoria:** Enero (1ª Edición Ordinaria)
- **Fecha límite de entrega:**  23:59 del lunes 28 de diciembre de 2026.
- **Versión:** v2, 2026-12-12.

## Identificación del grupo

Esta práctica se realiza en grupos de **2 personas**. Rellenad vuestros datos sin eliminar los comentarios delimitadores:

- **Alumno 1 (Apellidos, Nombre):** <!-- INICIO RESPUESTA -->Pérez Gómara, Miguel<!-- FIN RESPUESTA -->
- **Alumno 2 (Apellidos, Nombre):** <!-- INICIO RESPUESTA -->He, Siyuan<!-- FIN RESPUESTA -->

---

## Instrucciones de formato y entrega
1. **Estructura de la entrega:** Uno solo de los integrantes del grupo subirá al Campus Virtual un único archivo `.zip` nombrado sin espacios ni tildes con el formato `<Alumno1_Apellido1>_y_<Alumno2_Apellido1>_PrWS.zip` (ej. `Smith_y_Perez_PrWS.zip`) con la siguiente estructura:
   ```text
   <Alumno1_Apellido1>_y_<Alumno2_Apellido1>_PrWS.zip
   ├── PrWS.md
   └── img/
       ├── ej01_resultado.png
       ├── ej02.01_resultado.png
       ├── ej02.02_resultado.png
       └── ...
   ```
2. **Edición del documento:** Escribid todas vuestras respuestas **exclusivamente** entre los delimitadores `<!-- INICIO RESPUESTA -->` y `<!-- FIN RESPUESTA -->`. No modifiquéis los títulos ni los enunciados.
3. **Código reproducible:** Incluid cada consulta en un bloque de código ```` ```sparql ```` (y los datos del Ejercicio 8 en bloques ```` ```turtle ```` y ```` ```json ````) para permitir su copia y ejecución directa.
4. **Capturas de pantalla obligatorias:** Todas las capturas deben guardarse en `img/` en formato `.png` respetando los nombres indicados. Como evidencia de ejecución real:
   - En ejecuciones locales (**Jena ARQ / RIOT**), la captura debe mostrar el **prompt completo del terminal** (usuario/directorio de trabajo), el comando ejecutado y la salida obtenida.
   - En ejecuciones web (**endpoints SPARQL**), la captura debe incluir la **barra de direcciones del navegador**, la consulta y los resultados.

---

## Recursos

- **Datasets `sparqlIn11Minutes.zip` y `ex012.ttl`:** [https://www.learningsparql.com/2ndeditionexamples/](https://www.learningsparql.com/2ndeditionexamples/)
- **DBpedia SPARQL Endpoint:** [https://dbpedia.org/sparql](https://dbpedia.org/sparql)
- **Endpoints públicos recomendados (Ej. 7):**
  - Wikidata Query Service: [https://query.wikidata.org/](https://query.wikidata.org/)
  - Datos Abiertos España (datos.gob.es): [https://datos.gob.es/sparql](https://datos.gob.es/sparql) (guía y ejemplos: [https://datos.gob.es/ejemplos-sparql](https://datos.gob.es/ejemplos-sparql))
- **Vocabulario Schema.org (Ej. 8):**
  - Jerarquía completa: [https://schema.org/docs/full.html](https://schema.org/docs/full.html)
  - Validador online (JSON-LD): [https://validator.schema.org/](https://validator.schema.org/)

---

## Ejercicio 1

> Utilizando **Jena ARQ** sobre el archivo `sparqlIn11Minutes.ttl`, plantead una consulta para obtener: **nombre, apellidos y cargo** en la empresa de todos los empleados que **no realizaron** el curso de orientación.

<!-- INICIO RESPUESTA -->
```sparql
PREFIX vcard: <http://www.w3.org/2006/vcard/ns#>
PREFIX sn: <http://www.snee.com/hr/>

SELECT ?Nombre ?Apellidos ?Cargo
FROM <sparqlIn11Minutes.ttl>
WHERE{
   ?person vcard:given-name ?Nombre .
   ?person vcard:family-name ?Apellidos . 
   ?person vcard:title ?Cargo . 
   FILTER NOT EXISTS
    { ?person sn:completedOrientation ?oDate . }
}
```

![Resultado Ejercicio 1](img/ej01_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 2

> Utilizando **Jena ARQ** sobre `sparqlIn11Minutes.ttl`, plantead una consulta para obtener: **`"Apellido, Nombre"`** (en ese formato y en una única columna), **cargo** en la empresa y **fecha** del curso de orientación, para todos los empleados que hayan realizado dicho curso **con posterioridad al 1 de marzo de 2015**.

<!-- INICIO RESPUESTA -->
```sparql
PREFIX vcard: <http://www.w3.org/2006/vcard/ns#>
PREFIX sn: <http://www.snee.com/hr/>

SELECT (CONCAT(?familyName, ", ", ?givenName) AS ?Empleado) ?Cargo ?Fecha
FROM <sparqlIn11Minutes.ttl>
WHERE {
   ?person vcard:given-name ?givenName .
   ?person vcard:family-name ?familyName .
   ?person vcard:title ?Cargo .
   ?person sn:completedOrientation ?Fecha .
   FILTER(?Fecha > "2015-03-01")
}
```

**Breve nota sobre el tipo de dato de la fecha: Las fechas son strings, es decir, textos literales entonces se comprar como cadena con el formato AAAA-MM-DD.**

![Resultado Ejercicio 2](img/ej02_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 3

> Utilizando **Jena ARQ** sobre `sparqlIn11Minutes.ttl` y los operadores vistos en clase, plantead (**enunciado y código**) una consulta de interés propia.

<!-- INICIO RESPUESTA -->
**Enunciado propuesto: Número de cursos de orientación de cada empleado y fecha del último, ordenado de más a menos cursos**

```sparql
PREFIX vcard: <http://www.w3.org/2006/vcard/ns#>
PREFIX sn: <http://www.snee.com/hr/>

SELECT ?Nombre ?Apellidos (COUNT(?fecha) AS ?NumCursos) (MAX(?fecha) AS ?UltimoCurso)
FROM <sparqlIn11Minutes.ttl>
WHERE {
  ?person vcard:given-name ?Nombre ;
          vcard:family-name ?Apellidos .
  OPTIONAL { ?person sn:completedOrientation ?fecha . }
}
GROUP BY ?person ?Nombre ?Apellidos
ORDER BY DESC(?NumCursos) ?Apellidos
```

![Resultado Ejercicio 3](img/ej03_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 4

> Utilizando **Jena ARQ** sobre el archivo `ex012.ttl`, plantead una consulta para obtener **nombre y dirección de correo** de todos los contactos que tengan una dirección de correo de **Gmail**.

<!-- INICIO RESPUESTA -->
```sparql
PREFIX ab: <http://learningsparql.com/ns/addressbook#>

SELECT ?firstName ?lastName ?email
FROM <https://www.learningsparql.com/2ndeditionexamples/ex012.ttl>
WHERE {
   ?person ab:firstName ?firstName .
   ?person ab:lastName ?lastName .
   ?person ab:email ?email .
   FILTER(REGEX(?email, "@gmail\\.com$", "i"))
}
```

![Resultado Ejercicio 4](img/ej04_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 5

> Sobre **DBpedia** (`[https://dbpedia.org/sparql](https://dbpedia.org/sparql)`), plantead una consulta para obtener la **URI, el nombre completo** (etiqueta legible filtrada por idioma) y la **fecha de nacimiento** de **10 tenistas**, ordenados por fecha de nacimiento.

<!-- INICIO RESPUESTA -->
```sparql
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?tenista ?nombre ?fechaNacimiento
WHERE {
   ?tenista a dbo:TennisPlayer .
   ?tenista rdfs:label ?nombre .
   ?tenista dbo:birthDate ?fechaNacimiento .
   FILTER(LANG(?nombre) = "es")
}
ORDER BY ?fechaNacimiento
LIMIT 10
```

![Resultado Ejercicio 5](img/ej05_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 6

> Sobre **DBpedia**, plantead (**enunciado y código**) una consulta sobre un tema de vuestro interés. Se valorará el uso de `rdfs:label` con filtrado de idioma, el correcto manejo de tipos de datos, el formato de salida y la complejidad de la consulta (filtros, `OPTIONAL`, agregaciones o modificadores).

<!-- INICIO RESPUESTA -->
**Enunciado propuesto: Obtener las 10 películas con mayor duración registrada en DBpedia, excluyendo sagas, series y trilogías. Mostrar el título en español, la duración en horas y minutos y, si tiene, un director, ordenadas de mayor a menor duración.**

```sparql
PREFIX dbo: <http://dbpedia.org/ontology/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?titulo
       (CONCAT(STR(?horas), " h ", STR(?total - ?horas * 60), " min") AS ?duracion)
       ?director
WHERE {
  {
    SELECT ?peli ?titulo (xsd:integer(MAX(?segundos) / 60) AS ?total)
           (SAMPLE(?nombreDirector) AS ?director)
    WHERE {
      ?peli a dbo:Film ;
            dbo:runtime ?segundos .
      FILTER (?segundos > 14400)
      ?peli rdfs:label ?titulo .
      FILTER (LANG(?titulo) = "es")
      FILTER (!REGEX(?titulo, "serie|saga|trilog", "i"))
      OPTIONAL {
        ?peli dbo:director ?d .
        ?d rdfs:label ?nombreDirector .
        FILTER (LANG(?nombreDirector) = "es")
      }
    }
    GROUP BY ?peli ?titulo
  }
  BIND (xsd:integer(FLOOR(?total / 60)) AS ?horas)
}
ORDER BY DESC(?total) ?titulo
LIMIT 10
```

![Resultado Ejercicio 6](img/ej06_resultado.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 7

> Buscad y analizad **dos conjuntos de datos RDF** disponibles en Internet distintos de DBpedia (por ejemplo, Wikidata, datos.gob.es u otros datasets activos del LOD Cloud). Para cada conjunto de datos:
> 1. Describid su utilidad/propósito, clases o propiedades principales y dirección del endpoint SPARQL (junto con cualquier configuración necesaria).
> 2. Plantead (**enunciado y código**) una consulta de interés y adjuntad la captura de su ejecución.

### 7.1. Dataset 1

<!-- INICIO RESPUESTA -->
- **Nombre y propósito:** Wikidata, base de conocimiento libre, colaborativa y de propósito general, de la Fundación Wikimedia. Ofrece datos estructurados reutilizables.
- **Endpoint SPARQL:** `https://query.wikidata.org/sparql` (es un editor web para hacer consultas online).
- **Vocabularios / campos principales:** `wd:` (elementos) y `wdt:` (propiedades). La clase es videoconsola `wd:Q8076`; `P31` instancia de, `P279` subclase de, `P176` fabricante, `P577` fecha de publicación, `P571` fecha de creación, `P2664` unidades vendidas.
- **Enunciado de la consulta:** las 10 videoconsolas más vendidas entre las lanzadas antes de 2026, con su fabricante si tiene, año de lanzamiento y unidades vendidas.

```sparql
SELECT ?NombreConsola ?Fabricante ?año ?vendidas
WHERE {
  {
    SELECT ?consola (SAMPLE(?f) AS ?fab)
           (YEAR(MIN(?fecha)) AS ?año) (MAX(?unidades) AS ?vendidas)
    WHERE {
      ?consola (wdt:P31|wdt:P279)/wdt:P279* wd:Q8076 ;
               wdt:P2664 ?unidades ;
               wdt:P577|wdt:P571 ?fecha .
      OPTIONAL { ?consola wdt:P176 ?f }
    }
    GROUP BY ?consola
    HAVING (MIN(?fecha) < "2026-01-01T00:00:00Z"^^xsd:dateTime)
    ORDER BY DESC(?vendidas)
    LIMIT 10
  }
  OPTIONAL { ?consola rdfs:label ?cEs  FILTER(LANG(?cEs) = "es") }
  OPTIONAL { ?consola rdfs:label ?cMul FILTER(LANG(?cMul) = "mul") }
  OPTIONAL { ?consola rdfs:label ?cEn  FILTER(LANG(?cEn) = "en") }
  OPTIONAL { ?fab rdfs:label ?fEs  FILTER(LANG(?fEs) = "es") }
  OPTIONAL { ?fab rdfs:label ?fMul FILTER(LANG(?fMul) = "mul") }
  OPTIONAL { ?fab rdfs:label ?fEn  FILTER(LANG(?fEn) = "en") }
  BIND (COALESCE(?cEs, ?cMul, ?cEn) AS ?NombreConsola)
  BIND (COALESCE(?fEs, ?fMul, ?fEn) AS ?Fabricante)
}
ORDER BY DESC(?vendidas)
```

![Resultado Ejercicio 7.1](img/ej07_dataset1.png)
<!-- FIN RESPUESTA -->

### 7.2. Dataset 2

<!-- INICIO RESPUESTA -->
- **Nombre y propósito:**
- **Endpoint SPARQL:**
- **Vocabularios / campos principales:**
- **Enunciado de la consulta:**

```sparql
# Escribid aquí la consulta SPARQL
```

![Resultado Ejercicio 7.2](img/ej07_dataset2.png)
<!-- FIN RESPUESTA -->

---

## Ejercicio 8

> Sobre un dominio de vuestro interés (películas, videojuegos, libros, productos, eventos, cursos, etc.):
> 1. Generad manualmente un conjunto de datos en formato **Turtle** reutilizando **Schema.org** (`@prefix schema: [https://schema.org/](https://schema.org/) .`), complementado opcionalmente con otros vocabularios (`dcterms:`, `foaf:`, etc.). Incluid múltiples entidades relacionadas entre sí, tipos de datos `xsd:` explícitos (fechas, números) y, al menos, un enlace externo (`schema:sameAs`) a Wikidata o DBpedia.
> 2. Validad la sintaxis del archivo con **`riot --validate`** (Apache Jena) y convertidlo a **JSON-LD** mediante **`riot --output=JSONLD`** (podéis comprobar opcionalmente la estructura resultante en [https://validator.schema.org/](https://validator.schema.org/)). Adjuntad la captura de los comandos en terminal y el JSON-LD generado.
> 3. Plantead (**enunciado y código**) una consulta SPARQL de interés sobre vuestro grafo (usando cláusulas vistas en clase como `FILTER`, `OPTIONAL`, `ORDER BY` o agregaciones), ejecutadla con **Jena ARQ** y adjuntad la captura del resultado.
>
> *Nota:* Sed coherentes con el namespace de Schema.org (`[https://schema.org/](https://schema.org/)`) tanto en vuestro archivo `.ttl` como en el `PREFIX` de la consulta SPARQL.

<!-- INICIO RESPUESTA -->
**Descripción del dominio y tipos/propiedades de Schema.org utilizados:**

```turtle
# Escribid aquí vuestro grafo RDF en formato Turtle
```

**Salida en JSON-LD generada con `riot --output=JSONLD`:**

```json
// Pegad aquí el JSON-LD generado
```

![Validación y conversión RIOT Ejercicio 8](img/ej08_validacion.png)

**Enunciado de la consulta propuesta:**

```sparql
# Escribid aquí la consulta SPARQL
```

![Resultado Ejercicio 8](img/ej08_resultado.png)
<!-- FIN RESPUESTA -->