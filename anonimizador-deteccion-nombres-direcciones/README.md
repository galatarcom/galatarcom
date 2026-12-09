# Botones «Detectar nombres» y «Detectar direcciones» en el anonimizador

**Fecha:** 2026-12-09 · **Proyecto:** `galatar/pdfmaster` (herramienta *Anonimizar y censurar PDF*)

> ⚠️ **Dónde está el cambio.** El anonimizador vive en `galatar/pdfmaster`, no en
> `galatarcom/galatarcom`, que solo contiene el README del perfil.

## Estado de la rama y del PR en pdfmaster

Rama preparada y **commiteada en local** sobre `main` de pdfmaster (`e718cea`):

```
feature/deteccion-nombres-direcciones
  └── 0fc3426  feat(anonimizar): botones para detectar nombres de personas y direcciones postales
      Galabot <hola@galatar.com> · 6 archivos · +628 / −16
```

**El push a `galatar/pdfmaster` falla con 403.** Comprobaciones realizadas: la escritura funciona
en la cuenta personal (`galatarcom/galatarcom`) y la API permite **crear issues** en pdfmaster,
pero las tres vías de contenido git fallan en los repos de la organización `galatar` (push,
creación de rama por API y fork: `Resource not accessible by integration`). Es decir, la
instalación de la GitHub App tiene escritura en la cuenta pero no en la organización. Con la
instalación de la org activa (o un token con acceso de escritura), basta un `git push`.

**Canal de entrega alternativo:** el cambio está publicado además como issue en pdfmaster, con
las instrucciones de aplicación en dos comandos:
<https://github.com/galatar/pdfmaster/issues/3>.

Mientras tanto, la rama está empaquetada aquí:

| Archivo | Para qué sirve |
| --- | --- |
| `parches/pdfmaster-feature-deteccion-nombres-direcciones.bundle` | Bundle de git con el commit exacto (autor, mensaje y fecha reales). Se sube con un solo comando. |
| `parches/0001-pdfmaster-deteccion-nombres-y-direcciones.patch` | Parche plano equivalente, por si se prefiere `git apply`. |

### Cómo subirla cuando haya permiso

```bash
# Opción A: desde el bundle (conserva hash y autor del commit)
git clone https://github.com/galatar/pdfmaster.git
cd pdfmaster
git fetch /ruta/pdfmaster-feature-deteccion-nombres-direcciones.bundle \
  feature/deteccion-nombres-direcciones:feature/deteccion-nombres-direcciones
git push -u origin feature/deteccion-nombres-direcciones
gh pr create --base main --head feature/deteccion-nombres-direcciones \
  --title "Anonimizar: botones para detectar nombres de personas y direcciones postales" \
  --body-file pr-body.md
```

```bash
# Opción B: desde el parche
git switch -c feature/deteccion-nombres-direcciones origin/main
git apply /ruta/0001-pdfmaster-deteccion-nombres-y-direcciones.patch
git add -A && git commit -F mensaje.txt && git push -u origin HEAD
```

El cuerpo del PR está redactado en `pr-body.md` y se puede reutilizar tal cual.

---

## Qué se ha hecho

Dos botones nuevos en el panel **«2. Buscar datos personales»** del anonimizador:

| Botón | Qué busca | Cómo se comporta |
| --- | --- | --- |
| **Detectar nombres** | Nombres de personas en todo el documento | Añade las coincidencias a la lista de revisión (ámbar en la página) |
| **Detectar direcciones** | Direcciones postales (vía + número + piso + C.P. + localidad) | Lo mismo: propuestas, no censura automática |

- La detección es **100 % local**, sin descargas ni peticiones externas (se respeta la regla
  del proyecto: nada sale del navegador). Son heurísticas, no un modelo NER.
- Al terminar, un aviso resume el resultado y distingue **confianza alta** (encaja con el
  diccionario) de **confianza baja** («se han propuesto N, revísalas»).
- Las coincidencias se acumulan con las que ya hubiera: puedes pulsar *Detectar nombres*,
  revisar, *Detectar direcciones* y censurar después solo lo marcado.
- Los botones **activan su categoría** al pulsarlos, así que el estado de los chips no los
  bloquea.
- Se respeta lo que ya existía: la búsqueda principal ahora se llama **«Analizar tipos
  marcados»** y sigue funcionando igual (con las dos categorías nuevas incluidas).
- Categorías nuevas `name` y `address` con su etiqueta y color en la lista, y **OCR**: las
  heurísticas también corren sobre el texto reconocido en escaneados.

## Cómo se detecta (heurísticas)

### Nombres de personas (`detectPersonNamesInText`)

1. **Etiquetas de contexto** (prioridad alta): `Titular:`, `Firmado por:`, `Nombre y
   apellidos`, `A la atención de`, `Trabajador:`, `Solicitante`, `Don`/`Doña`, `Sr.`/`Sra.`,
   `Dr.`/`Dra.`… Tras una etiqueta vale incluso un nombre suelto (`Titular: Gómez`).
2. **Diccionario** de nombres de pila y apellidos frecuentes en español (~1.400 y ~2.600
   entradas, sin tildes), más partículas (`de`, `del`, `la`, `y`, `san`…).
3. **Forma**: 2–4 palabras con inicial mayúscula, también en documentos escritos en
   MAYÚSCULAS (`JUAN GARCIA PEREZ`).
4. **Filtros anti-falsos-positivos**: lista de palabras no-nombre (`Ministerio`, `Factura`,
   `Total`, `Observaciones`…), lugares y empresas conocidas (`Madrid`, `Universidad`,
   `Santander`…), números romanos, siglas y líneas en minúscula.

### Direcciones postales (`detectPostalAddressesInText`)

1. **Tipo de vía** (insensible a mayúsculas): `Calle`, `Avda.`/`Avenida`, `C/`, `Plaza`,
   `Paseo`, `Camino`, `Carretera`/`Ctra`, `Ronda`, `Travesía`, `Urbanización`, `Polígono`,
   `Barrio`, `Paraje`, `Carrer`, `Rúa`, `Glorieta`, `Rambla`… + nombre de la vía (hasta 8
   palabras) + piso/puerta opcional + **C.P. de 5 dígitos con localidad** opcional.
2. **Código postal etiquetado**: `C.P. 41007 Sevilla`, `CP 28013`, `código postal 08001`
   (valida que la provincia esté entre 01 y 52).
3. **Línea «lugar y fecha»** típica de documentos oficiales: `En Sevilla, a 5 de mayo de 2026`.
4. **Filtros**: no dispara con `la calle está sucia` (exige mayúscula en el nombre de la vía
   salvo que el documento esté íntegro en mayúsculas) ni con números sueltos que parezcan CP.

## Archivos tocados

```
CLAUDE.md                   |   2 +-   nota de arquitectura de las heurísticas
README.md                   |   6 +     documentación para usuarios
src/types.ts                |   2 +-   PiiCategory += 'name' | 'address'
src/lib/pii.ts              | 440 ++++  detectores, diccionarios y helpers
src/lib/pii.test.ts         |  59 +     6 tests nuevos
src/tools/AnonymizeTool.tsx | 135 +     botones, aviso, runDetection('all'|'name'|'address'), colores
```

## Aplicarlo en pdfmaster

```bash
git clone https://github.com/galatar/pdfmaster.git
cd pdfmaster
git switch -c feature/deteccion-nombres-direcciones
git apply --check /ruta/al/parche   # comprobar antes
git apply /ruta/al/parche
npm install
npm test        # 30 tests ✓ (24 previos + 6 nuevos)
npm run build   # tsc --noEmit + vite build ✓
```

## Verificación realizada

- `npm test` → **30/30 tests OK** (incluye los 24 que ya existían, sin cambios de
  comportamiento: los detectores nuevos son opcionales vía `categories`).
- `npm run build` → **OK** (TypeScript estricto sin errores).
- Prueba de extremo a extremo con un PDF real generado en memoria:
  entradas `Titular: Maria Garcia Lopez`, `Domicilio: Calle Mayor 12, 3 B, 28013 Madrid`,
  `DNI: 12345678Z` → detecta el nombre, la dirección completa y **respeta** el DNI en su
  categoría; cada coincidencia produce cajas normalizadas sobre la página.
- Casos negativos comprobados: `Ministerio de Hacienda`, `Universidad de Salamanca`,
  `Sociedad Española de Cardiología`, `la calle está sucia`, párrafos en minúscula.

Ejemplos de salida del motor:

```
"Titular: María García López"                      → name:    María García López
"Don JOSÉ Álvarez y doña Maria-José Nuñez"         → name:    JOSÉ Álvarez · Maria-José Nuñez
"JUAN GARCIA PEREZ"                                → name:    JUAN GARCIA PEREZ
"Firmado por: Juan Pérez Ruiz"                     → name:    Juan Pérez Ruiz
"Calle Mayor 12, 3ºB, 28013 Madrid"                → address: Calle Mayor 12, 3ºB, 28013 Madrid
"Avda. de la Constitución 45, 41001 Sevilla"       → address: Avda. de la Constitución 45, 41001 Sevilla
"C.P. 41007 Sevilla"                               → address: C.P. 41007 Sevilla
"En Sevilla, a 5 de mayo de 2026"                  → address: En Sevilla, a 5 de mayo de 2026
"CALLE MAYOR 12"                                   → address: CALLE MAYOR 12
```

## Limitaciones conocidas (y por qué se revisan antes de censurar)

- **Falsos positivos**: un nombre sin diccionario ni etiqueta puede colarse si parece nombre
  (`Reunión Anual`), y una dirección sin tipo de vía (`Recogidas 5, 4º`) no se detecta sin C.P.
  Por eso los botones **proponen** y el usuario revisa; el aviso de confianza baja lo señala.
- **Falsos negativos**: apodos, iniciales (`M. J. Álvarez`), nombres extranjeros poco comunes,
  direcciones volcadas en una tabla sin palabra de vía.
- Si se quiere dar el salto a calidad NER, la estructura ya lo permite: `detectPersonNamesInText`
  es la única pieza a sustituir y la interfaz no cambia (el aviso de confianza baja encaja con
  un modelo que no use diccionario).

## Notas de implementación

- Los detectores devuelven **offsets sobre el texto original** y se integran en
  `detectPiiInText` con el mismo sistema de tramos reclamados: un nombre dentro de un email o
  un DNI nunca se duplica.
- Cuidado al tocar estos regex: el primer prototipo colgaba la app por dos motivos que ya están
  corregidos y documentados en `CLAUDE.md` — **backtracking catastrófico** por grupos
  solapados (`(?:\s+partícula){0,2}` + palabras) y **olvidar la bandera `g`** en un bucle
  `while (re.exec(...))`, que repite la misma coincidencia para siempre.
