# Declaración de uso de IA

- **Herramienta:** Claude Code (Anthropic).

## Detalle por celda/sección

| Sección | Qué pidió la IA hacer | Qué dio la IA | Qué se revisó/cambió |
|---|---|---|---|
| 1.a Estadísticas de longitud | Calcular n° de docs, media de caracteres y media de palabras | `df['texto'].str.len().mean()` y `str.split().str.len().mean()` siguiendo la pista del enunciado | Se verificó que los valores (14 docs, 189.1 chars, 30.2 palabras) coincidieran al ejecutar contra el corpus real |
| 1.b Detección de ruido | Regex para HTML (`RE_HTML`) y emojis (`RE_EMOJI`) | `RE_HTML = re.compile(r'</?[a-zA-Z][^>]*>')` y un rango Unicode para emojis | Se contrastó manualmente contra el corpus que d03 (HTML), d01/d11/d14 (emojis) y d01/d07 (URLs) fueran justo los documentos con ese ruido |
| 2.a Tokenización spaCy | Tokenizar con `nlp(ejemplo)` y comparar con split ingenuo | Código de tokenización + primer borrador de comentario sobre diferencias | Se ejecutó y se imprimieron los primeros 12 tokens reales; el comentario inicial no coincidía con lo impreso (hablaba de emoji/puntuación que aparecen más adelante en la secuencia, no en los primeros 12 tokens), así que se corrigió para describir lo que de verdad se ve: los espacios dobles como token propio |
| 2.b `normalizar` | minúsculas + NFC + quitar HTML/URL + colapsar espacios + opción de quitar acentos | Implementación completa usando `RE_HTML`/`RE_URL` ya definidos y `unicodedata.normalize('NFD', ...)` filtrando categoría `Mn` | Se probó contra `corpus_crudo[2]` y se confirmó que el HTML de d03 desaparece del string normalizado |
| 3.a Stopwords | Elegir `CONSERVAR` con criterio de dominio | Propuso conservar `no`, `sin`, `mas`, `nunca` por ser negaciones/intensificadores relevantes en noticias | Se verificó con el conteo (521 → 517) y con la comprobación explícita de que `'no'` ya no está en `MIS_STOPWORDS` |
| 4 `tokens_stemming` / `tokens_lemma` | Pipeline normalizar→tokenizar→filtrar stopwords/puntuación→stem o lema | Implementación reutilizando `normalizar`, `nlp`, `MIS_STOPWORDS` y `SnowballStemmer` | Se ejecutó sobre el corpus completo para confirmar que no lanzaran excepciones y que los tokens fueran palabras razonables |
| 4.a Comparación de vocabularios | Construir `vocab_stem`, `vocab_lemma` y listar 10 pares donde difieran | Bucle sobre `corpus_crudo` acumulando sets y pares distintos | Se revisaron los números resultantes (190 vs. 199) y los 10 ejemplos impresos para confirmar que tenían sentido lingüístico (p. ej. `fuert`→`fuerte`, `inund`→`inundación`) |
| 5 `preprocesar` | Empaquetar la decisión final del equipo | Definida como `tokens_lemma(texto)`, es decir, se adoptó lematización como decisión final | Se ejecutó sobre `corpus_crudo[:3]` y sobre el corpus completo (celda de guardado) para verificar que generara `corpus_procesado.json` sin errores |
| Celdas de decisión justificada (ruido como señal, acentos, stopwords, stemming vs. lema) | Redactar la justificación apoyada en los resultados numéricos obtenidos arriba | Primer borrador de cada respuesta | Se ajustaron para que cada justificación citara los números reales obtenidos en la ejecución (p. ej. 190 vs. 199 términos, 521 vs. 517 stopwords) en lugar de cifras genéricas |

## Validación final

Se ejecutó el notebook completo con `jupyter nbconvert --execute --inplace` para confirmar que las 13 celdas de código corrieran sin errores, que no quedara ningún `raise NotImplementedError`, y que `corpus_crudo.json`/`corpus_procesado.json` se generaran con los 14 documentos esperados.

## Responsabilidad

Yo entrego este notebook y puedo explicar cada celda en la defensa oral. "Lo generó la IA" o "lo dijo el profesor" no son justificaciones válidas según las reglas del curso; esta tabla documenta el punto de partida dado por la IA, pero la explicación de cada decisión (por qué esas stopwords, por qué esos acentos, por qué lematización y no stemming) la sostengo yo.
