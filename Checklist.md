## Definition of Ready
- [ ] Tenemos la información de cliente (Refining)
- [ ] Tenemos los wireframes definidos

## Definition of Done
- [ ] Hemos revisado nuestro trabajo con la persona de nuestro perfil
- [ ] Hemos revisado con carga de contenido en las distintas posibles opciones
- [ ] Hemos hecho una revisión previa con diseño
- [ ] Hemos hecho cross-browser testing y también en dispositivos reales
- [ ] Hemos hecho un deploy en PRE
- [ ] Hemos añadido contenido para poder revisar el funcionamiento
- [ ]  Todos los feedbacks están solucionados y revisados
- [ ] Hemos cumplido todas las **Front-end DoD**


# Front-end DoD
**DRY — Don’t Repeat Yourself  !important**

## HTML
- [ ] El HTML está minificado, si es HTML generado
- [ ] Reutilizamos componentes (Atomic)
- [ ] El naming del componente corresponde con su respectivo CSS
- [ ] Mantenemos una estructura semántica
- [ ] Utilizamos correctamente los elementos HTML (h1, h2, ul, …)
- [ ] Añadimos alt a todas las imágenes
- [ ] … añadir a11y básico …

## CSS
- [ ] Al reutilizar un proyecto o arquetipo, limpiamos los estilos que no sean necesarios
- [ ] Mantenemos organizada la estructura de archivos
- [ ] Nuestro CRP está optimizado para cada tipología de página
- [ ] No cargamos estilos innecesarios en nuestro CRP
- [ ] No cargamos los mismo estilos en nuestro archivo css ya incluidos en el CRP
- [ ] Reutilizamos estilos para reducir el peso
- [ ] Hemos revisado la especificidad de estilos (incluido crp)
- [ ] Cargamos los estilos al final de la página
- [ ] El archivo está minificado
- [ ] El naming del archivo corresponde con su respectivo componente HTML

## Javascript
- [ ] Cargamos los scripts al final de la página y de preferencia con `async defer`
- [ ] El archivo está minificado
- [ ] Separamos funcionalidades en archivos separados dentro de una carpeta components
- [ ] Controlamos los eventos desde un único archivo `app.js`
- [ ] Revisar las librerías externas que utilizamos
- [ ] Se ha hecho una revisión con otra persona front o back
- [ ] Reaprovechamos funcionalidades y reducimos al mínimo las necesarias
- [ ] No utilizamos jQuery 
- [ ] Si necesitamos validar formularios, se cargará el archivo correspondiente solamente en la página que la utilice

## Performance
- [ ] La carga de las páginas es < 2 segundos
- [ ] Revisamos perfrmance en pagespeed, varvy y webpagetest.org
- [ ] Las imágenes que subimos tienen el tamaño correcto y están optimizadas (imageOptim)
- [ ] Cargamos distintos tamaños de imágenes para dispositivos
- [ ] Mantenemos la estructura de archivos acordada o la misma del proyecto

## Tipografías
- [ ] Usamos 1 o 2 tipografías como máximo
- [ ] Usamos 2 variantes como máximo por cada tipografía _(intentar reducirlo al máximo)_
- [ ] Cargamos la tipografías desde un cloud (Google Fonts u otro)
- [ ] Utilizamos solo los idiomas que necesitamos
- [ ] Utilizamos Font face observer para validar la carga completa de las tipografías
- [ ] Tenemos tipografías fallback en caso que no carguen las personalizadas
- [ ] Priorizamos la carga de las tipografías (head)