## Qué hace este PR

Añade al anonimizador dos botones de un clic: **«Detectar nombres»** y **«Detectar direcciones»**, con detección automática de **nombres de personas** y **direcciones postales** en todo el documento.

## Cambios

- `src/types.ts`: `PiiCategory` incluye `'name'` y `'address'`.
- `src/lib/pii.ts`:
  - `detectPersonNamesInText`: etiquetas de contexto (`Titular:`, `Firmado por:`, `Nombre y apellidos`, `Don`/`Doña`, `Sr.`/`Sra.`, `Dr.`/`Dra.`…), diccionario de nombres y apellidos frecuentes en español, forma del dato (2–4 palabras capitalizadas, también en MAYÚSCULAS) y filtros anti-falsos-positivos (entidades, lugares, siglas, números romanos).
  - `detectPostalAddressesInText`: tipo de vía (insensible a mayúsculas), piso/puerta, código postal con localidad y la línea «lugar y fecha» de documentos oficiales.
  - Ambos integrados en `detectPiiInText` con el sistema de tramos reclamados: nunca duplican un email, DNI o teléfono ya detectado.
- `src/tools/AnonymizeTool.tsx`: los dos botones, aviso de resultado con confianza alta/baja, ejecución por categorías (`runDetection('all' | 'name' | 'address')`), ejecución acumulativa con detecciones previas, etiquetas y colores nuevos.
- `src/lib/pii.test.ts`: 6 tests nuevos.
- `README.md` y `CLAUDE.md`: documentación de usuario y de arquitectura.

## Comportamiento

- 100 % local: ni descargas ni peticiones externas (se mantiene la promesa del producto).
- Funciona también sobre texto de OCR en escaneados.
- Los botones **proponen** coincidencias (lista ámbar) para revisar; no censuran nada por sí solos.
- Al pulsarlos se activa su categoría, así que el estado de los chips no los bloquea.

## Verificación

- `npm test` → **30/30 OK** (24 previos sin cambios de comportamiento + 6 nuevos).
- `npm run build` (`tsc --noEmit` + `vite build`) → **OK**.
- Prueba de extremo a extremo con un PDF real generado en memoria: detecta nombre y dirección completos y respeta el DNI en su categoría, con cajas normalizadas por página.
- Casos negativos comprobados: `Ministerio de Hacienda`, `Universidad de Salamanca`, `Sociedad Española de Cardiología`, `la calle está sucia`, párrafos en minúscula.

## Limitaciones conocidas

- Son heurísticas (no un modelo NER): hay falsos positivos y negativos; de ahí que se presenten siempre como propuestas a revisar y que el aviso señale la confianza baja.
- No detectan iniciales (`M. J. Álvarez`), apodos ni direcciones sin palabra de vía.
- La estructura permite sustituir el motor por un NER local más adelante sin cambiar la interfaz.
