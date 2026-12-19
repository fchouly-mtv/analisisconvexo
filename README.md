# Notas de curso: análisis convexo

Notas de curso de análisis convexo en nivel de posgrado, escritas en
español y en LaTeX minimalista, 100 % portables (`pdflatex` / Overleaf, sin macros
propias ni dependencias exóticas). 

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo/XXXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXXX)
<!-- Reemplazar XXXXXXXX por el concept-DOI de Zenodo tras la primera release. -->

## Compilación

Solo se necesitan los paquetes estándar (`babel spanish`, `amsmath`,
`amssymb`, `fontenc`/`inputenc`). Cualquier distribución TeX reciente funciona:

```bash
pdflatex notas.tex        # dos pasadas para referencias cruzadas
pdflatex notas.tex
```

También puede abrirse directamente en [Overleaf](https://www.overleaf.com)
(sin compilación local).

## Uso y reutilización

- Estas notas se usan en cursos de la **Facultad de Ciencias, Universidad de la
  República (Udelar), Uruguay** (y PEDECIBA Matemática).
- Se publican bajo licencia **MIT**: puede copiarlas, adaptarlas y
  dictar cursos con ellas, citando la fuente.
- Los errores y sugerencias son bienvenidos: abra un *issue* en este repositorio.

## Cómo citar

El archivo [`CITATION.cff`](CITATION.cff) contiene la cita recomendada
(reconocida automáticamente por GitHub y Zenodo). Forma textual:

> F. Chouly, *Análisis convexo*, versión 1.0.0,
> 2026. DOI: 10.5281/zenodo.XXXXXXXX (actualizar con el DOI de la versión).

Cada **release** de este repositorio recibe automáticamente un DOI de versión
en [Zenodo](https://zenodo.org), gracias a la integración GitHub ↔ Zenodo.
El **concept-DOI** (arriba, en el badge) siempre apunta a la última versión.

## Autor

**Franz Chouly** — Universidad de la República (Udelar), Montevideo, Uruguay.
- Perfil ORCID: `0000-0002-9087-3301`
- Página personal: https://fchouly.perso.math.cnrs.fr/

## Nota de transparencia

Partes de estas notas fueron redactadas con asistencia de IA (Vibe, modelo GLM,
Mistral AI) durante 2026, bajo dirección y revisión del autor. Ante cualquier
discrepancia, hace fe la versión revisada por el autor; cítense siempre las
fuentes originales indicadas en la bibliografía de cada documento.

## Proyectos de estudiantes

11 dec 2026. Proyectos de estudiantes: 
- https://github.com/santi7b/AFEM-obstaculo
- https://gitlab.fing.edu.uy/manuel.pereira.gazzola/sensado-comprimido-a-traves-de-lasso-con-fista




