---
title: "Tu regex con \\b no encuentra la palabra menú"
date: 2026-12-25
Description: "En JavaScript, \\b solo entiende ASCII: /\\bmenú\\b/ no encuentra «menú», pero sí «menús». Por qué pasa, en qué otros lenguajes ocurre y cómo arreglarlo."
draft: false

Keywords:
  - regex
  - expresiones regulares
  - javascript
  - unicode
  - word boundary

Tags:
  - regex
  - javascript
  - unicode
  - programación

Topics:
  - programación
  - debugging
  - unicode

markup: markdown
Thumbnail: assets/regex-word-boundary-tildes.png
socialImage: assets/regex-word-boundary-tildes.png
featuredImage: assets/regex-word-boundary-tildes.png
---

Abrí la consola del navegador y probá esto:

```js
/\bmenú\b/.test("el menú principal")  // false
/\bmenú\b/.test("los menús")          // true
```

No, no está al revés. La regex que busca la palabra exacta «menú» no la encuentra cuando está, y la encuentra cuando el texto dice otra cosa.

<!--more-->

## Cómo nos lo cruzamos

En [fone.me](https://www.fone.me/es/ia-que-llama-por-ti) hacemos un agente que llama por teléfono en nombre de una persona. Después de cada llamada, un clasificador lee la transcripción y decide si atendió alguien, un contestador o un menú de esos de «marque 1». Buena parte es una lista de frases dentro de una regex, con esta forma:

```js
/\b(?:main menu|press \d|marque \d|sistema autom[aá]tico)\b/i
```

Una llamada cayó en el menú de un buzón de voz en coreano y el resultado dijo que había atendido una persona. A la lista le faltaban esas frases, eso era obvio. Lo menos obvio: agregarlas ahí adentro no habría servido de nada. Con los `\b` alrededor, una frase en coreano, japonés o chino no coincide aunque esté escrita tal cual.

Y ahí viene la parte que nos toca de cerca. Es el mismo problema que tiene «menú». Las frases en español de esa lista funcionaban de casualidad: todas empezaban y terminaban en una letra sin tilde o en un número.

## Qué hace `\b` en realidad

`\b` no significa «borde de palabra» en el sentido en que lo diría una persona. Significa: de un lado hay un carácter `\w` y del otro no. Y en JavaScript `\w` es `[A-Za-z0-9_]`. Ni `ú`, ni `ñ`, ni `메`.

Con eso, los dos resultados raros se explican solos:

- En `"menú principal"`, después de la `ú` viene un espacio. Ninguno de los dos es `\w`, así que no hay borde y la regex falla.
- En `"menús"`, después de la `ú` viene una `s`. Una es `\w` y la otra no: hay borde, justo en el medio de la palabra.

La regla práctica: **el problema aparece cuando la palabra empieza o termina con una letra no ASCII**. Las tildes del medio no molestan en ese caso.

| Regex | Texto | Resultado |
| --- | --- | --- |
| `/\bbuzón\b/` | `buzón de voz` | `true` |
| `/\búltimo\b/` | `el último mensaje` | `false` |
| `/\bcontestó\b/` | `no contestó nadie` | `false` |
| `/\bana\b/` | `mañana` | `true` |

La última es el error inverso: la `ñ` corta la palabra, y un filtro que busca a «Ana» la encuentra en cada «mañana».

El español está lleno de candidatos: *está*, *así*, *aquí*, *café*, *último*, *índice*, *José*, *Perú*. También los pasados del tipo *llamó*, *pagó* o *falló*. En cambio *también* no tiene problema, porque termina en `n`. Si tenés una alerta que busca `/\bfalló\b/` en los logs, andá a mirarla.

## No, el flag `u` no lo arregla

Es lo primero que uno prueba:

```js
/\bmenú\b/u.test("el menú principal")  // false
/\bmenú\b/v.test("el menú principal")  // false
```

Los flags `u` y `v` habilitan otras cosas, como `\p{L}`, pero `\w` y `\b` siguen sin reconocer la `ú`.

## La solución: escribir el borde a mano

Lo que queremos decir es «que no haya una letra, un número ni un guion bajo pegado». Con lookarounds y propiedades Unicode se escribe literalmente así:

```js
const palabra = (p) =>
  new RegExp(`(?<![\\p{L}\\p{N}_])(?:${p})(?![\\p{L}\\p{N}_])`, "iu");

palabra("menú").test("el menú principal")  // true
palabra("menú").test("EL MENÚ")            // true
palabra("menú").test("los menús")          // false
palabra("menú").test("submenú")            // false
```

El `(?:...)` importa: sin él, si pasás `"menú|último"`, cada borde se aplica a una sola de las alternativas. Y si `p` viene de un usuario, escapala antes.

### La `ú` que no es una `ú`

Hay dos formas de guardar una «ú»: como un solo carácter, o como una `u` seguida de una tilde combinable. Se ven iguales y no son iguales. Si el texto llega de la segunda forma, la regex de arriba tampoco lo encuentra:

```js
const texto = "el menú principal".normalize("NFD");

palabra("menú").test(texto)                   // false
palabra("menú").test(texto.normalize("NFC"))  // true
```

Normalizá a NFC en la entrada, una vez, y olvidate.

### Los idiomas sin espacios

En chino y japonés las palabras no se separan con espacios, y en coreano las partículas van pegadas a la palabra: `메시지를` es «mensaje» más una partícula. Ahí el borde que acabamos de escribir es tan inútil como `\b`:

```js
palabra("메시지").test("메시지를 남기세요")  // false
/메시지/.test("메시지를 남기세요")           // true
```

Lo que hicimos nosotros fue sacar esas frases a una regex aparte, sin bordes, y probar también saludos de personas reales en esos idiomas, para ver que no coincidieran. Si de verdad necesitás cortar en palabras, existe `Intl.Segmenter`, que en Node 24 separa `请在提示音后留言` en cinco palabras.

## ¿Y en los demás lenguajes?

Corrimos la misma búsqueda, `\bmenú\b` sobre `el menú principal`, en lo que teníamos a mano:

| Dónde | ¿Encuentra «menú»? |
| --- | --- |
| Node 24 | No, tampoco con `u` o `v` |
| PHP 8.4, `preg_match` | No. Con el modificador `u`, sí |
| Python 3, con `str` | Sí. Con `re.ASCII` o sobre `bytes`, no |
| Perl | Sobre bytes, no. Con `-Mutf8 -CS`, sí |
| Ruby 2.6 | Sí |
| `grep` de macOS | Con `LC_ALL=C`, no. Con `en_US.UTF-8`, sí |

La de `grep` es la más linda para quien administra servidores: el mismo comando sobre el mismo archivo da distinto según el locale. En tu terminal anda, y en un cron o un contenedor donde quedó `LC_ALL=C` puede no encontrar nada. Sin error, sin aviso.

## De paso: tampoco capitalices con `\b`

El clásico one-liner para poner mayúsculas tiene la misma falla:

```js
"mañana será otro día".replace(/\b\w/g, (c) => c.toUpperCase());
// "MañAna Será Otro DíA"

"mañana será otro día".replace(/(?<![\p{L}\p{N}_])\p{L}/gu, (c) => c.toUpperCase());
// "Mañana Será Otro Día"
```

Si alguna vez viste un «MuñOz» en un sistema, ya sabés de dónde salió.

## Para llevarse

1. Buscá `\b` y `\w` en tu código y fijate cuáles tocan texto que escribió una persona.
2. En los tests, poné siempre una palabra que **termine** en tilde y otra que **empiece** con tilde. «Buzón» pasa y no prueba nada.
3. Agregá el caso inverso: un texto que *no* debería coincidir, como «menús» o «mañana».
4. Normalizá a NFC antes de comparar.

---

*Escrito por el equipo de fone.me con ayuda de IA. Los resultados de los ejemplos y de la tabla salen de ejecutar el código, no de memoria. Para seguir leyendo: [`\b` en MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Word_boundary_assertion).*
