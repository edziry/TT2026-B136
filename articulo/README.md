# Artículo técnico — TT 2026-B136

Artículo técnico del Trabajo Terminal con el formato del ejemplo de la
CATT (`articuloTecnicoTT.pdf`): carta, dos columnas, Times de 10 pt
justificado sin división de palabras, secciones en versalitas con
numeración romana y referencias con la norma IEEE, en un máximo de
6 cuartillas.

## Estructura

| Archivo | Contenido |
|---|---|
| `main.tex` | Documento principal; solo incluye las demás partes. |
| `preambulo.tex` | Página, tipografía, encabezados, pies de figura y de tabla. |
| `secciones/encabezado.tex` | Título, autores, resumen y palabras clave. |
| `secciones/introduccion-metodologia.tex` | I. Introducción y II. Metodología. |
| `secciones/resultados-conclusiones.tex` | III. Resultados, IV. Conclusiones y reconocimientos. |
| `secciones/referencias.tex` | Referencias. |
| `figures/qadra-verificacion.png` | Recorte de `manual-usuario/figures/capturas/A-24-resultado-verificacion.png`. |

## Compilar

```bash
cd articulo
latexmk -lualatex main.tex
latexmk -c          # borra auxiliares
```

Se compila con LuaLaTeX y la fuente TeX Gyre Termes, equivalente a Times.
El PDF generado no se versiona.

Las cifras provienen del capítulo de pruebas del reporte
(`latex/chapters/05-cobertura.tex`), las conclusiones resumen
`latex/chapters/06-conclusiones.tex` y los reconocimientos resumen
`latex/frontmatter/agradecimientos.tex`. Si esos apartados cambian, el
artículo debe actualizarse.
