# Revista Kgosni — espejo del archivo

Espejo del archivo digital de la revista **Kgosni** (Túmin), tomado de la carpeta pública
de Google Drive «08) KGOSNI» el **2026-12-08**.

## Por qué existe este espejo
La carpeta principal del archivo en Drive (`1lgbhoYKeOnbFdj-gpWPp1Jv_JEQTDjtw`) **dejó de
existir** el 2026-12-08: los enlaces de descarga de `monedatum.in` y `tumintenoxca.org`
empezaron a fallar. Este repositorio guarda copia de lo que se pudo rescatar, en tres
lugares: aquí en GitHub, en el disco externo CLAUDE y en una carpeta de Drive propia.

## Contenido
- `kgosni-449.jpg`, `kgosni-450.jpg`, `kgosni-451.jpg` — portadas. **Se quedan en la raíz
  porque los correos ya enviados apuntan a su URL actual**
  (`https://raw.githubusercontent.com/kgosni/Revista-Kgosni/main/kgosni-NNN.jpg`).
  Las portadas de números nuevos se suben a la raíz con ese mismo nombre.
- `numeros/` — PDF de cada edición.
- `indice.json` — nombre, tamaño en bytes e ID de Drive de cada archivo.

## Estado del archivo (2026-12-08)
- Rescatadas de la carpeta pública que sigue viva: **ediciones 65 a 449** (397 archivos, incluidos el audio de la 449 y una portada).
- **Faltan**: 303 y 400 (no están en la carpeta pública) y **450 y 451** (solo estaban en
  la carpeta que desapareció). Pendientes con Juan Castro.
- Numeración anterior a la 65: pendiente de localizar.

## Cómo se actualiza
1. `kgosni-bajar-servidor` baja lo que falte desde la carpeta pública de Drive.
2. `kgosni-verifica` comprueba que cada archivo pese lo mismo que en Drive.
3. `kgosni-a-claude` copia al disco CLAUDE y verifica SHA-256.
4. Se empuja este repo (`git@github-kgosni:kgosni/Revista-Kgosni.git`).

Los scripts viven en `~/IA/herramientas/` de la MacBook de Tlapianitzin.
