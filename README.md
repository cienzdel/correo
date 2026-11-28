# Correo de la Universidad: adiós al boletín diario

Guía del Consejo de Estudiantes de la Facultad de Ciencias para quitar el «Boletín informativo diario»
de la bandeja de entrada y para que el correo `NIP@unizar.es` llegue a Gmail. Servida con GitHub Pages en
https://cienzdel.github.io/correo/ e incrustada con un iframe en
[cienzdel.unizar.es/correo-universitario](https://cienzdel.unizar.es/correo-universitario).

- `index.html` + `estilo.css`: la guía (HTML, CSS y JS estáticos, sin dependencias). Botones para copiar los
  criterios y enlace a los filtros de Gmail con `?authuser=NIP@unizar.es`.
- `filtros/*.xml`: filtros de Gmail para «Importar filtros» (De `comunica@unizar.es`, Asunto
  `Boletín informativo diario`): archivar, archivar y marcar leído, con etiqueta «Boletín Unizar», eliminar.
- `drupal/correo-universitario.html`: cuerpo (filtered_html) de la página de Drupal.
- `drupal/preguntas-frecuentes-nuevas.html`: dos preguntas para añadir a /preguntas-frecuentes.
- `img/`: capturas de Gmail del tutorial original en PDF.

Si cambia el asunto del boletín, hay que tocar los cuatro XML, `index.html` (botones y enlace de búsqueda)
y el póster en LaTeX (`Cienzdel/07_Web_y_comunicacion/Boletin/boletin_poster.tex`).

Comprobado el 18/11/2026 con las cabeceras reales: `From: iUnizar <comunica@unizar.es>`,
`To: est.unizar@listas.unizar.es`, `Subject: [Est.unizar] Boletín informativo diario, DD-MM-AAAA`
(el del PDI llega igual, con `[Pdi.unizar]`).
