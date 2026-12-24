# Trayectoria de la regulación de edificación en suelo residencial en el Gran Santiago, 1997 a 2024

Sitio: https://chile-zoning.github.io/

**Versión 2, diciembre de 2026.** Reemplaza a la serie anterior (ver "Versiones").

Autores: Hugo E. Silva, Kenzo Asahi y Diego Gil, Pontificia Universidad Católica de Chile.
Contacto: husilva@uc.cl.

Mapa interactivo con dos medidas del nivel de restrictividad de la regulación de edificación
urbana, por comuna y año, para 34 comunas del Gran Santiago. Las medidas sólo se aplican en
suelo que admite uso residencial.

1. **Índice de flexibilidad** (3 a 12, más alto es más flexible). Cada polígono recibe un
   puntaje de 1 a 3 en altura máxima efectiva, coeficiente de constructibilidad y densidad
   máxima según cortes fijos, y 4 si la norma no tiene tope. Los cortes son 10 y 14 m de
   altura, 1,0 y 1,6 de constructibilidad, y 250 y 450 hab/ha de densidad. El índice es la
   suma; el promedio comunal pondera por área residencial. Las densidades en viviendas por
   hectárea se convierten con el supuesto de 4 personas por vivienda.
2. **Suelo residencial que admite edificios altos**: fracción del área residencial donde la
   altura máxima efectiva (régimen más favorable entre aislado, continuo y pareado) permite al
   menos 4, 6 o 10 pisos, o no tiene tope. Un edificio de N pisos requiere 2,5 m × N + 1,5 m
   (11,5 m para 4 pisos, 16,5 m para 6 y 26,5 m para 10). También se mide la fracción donde
   sólo se permiten edificaciones de hasta 3 pisos (tope de 10,5 m o menos).

Fuente: panel de normas urbanísticas a nivel de polígono-año. Reúne los planes reguladores
comunales y, donde no hay uno vigente, el Plan Regulador Metropolitano de Santiago (PRMS) y la
ley. Desde el 15 de agosto de 2018, el artículo 28 quinquies de la Ley General de Urbanismo y
Construcciones (LGUC) limita la altura donde no hay plan comunal ni seccional: el promedio de la
manzana, con un máximo de diez pisos. Usamos ese máximo, medido como 35 m, donde sólo rige el
PRMS y éste no fija altura.

Los polígonos con normas caso a caso quedan fuera de ambas medidas. La excepción es la altura:
si un régimen es caso a caso y otro tiene un valor en metros, se usa ese valor.

## Archivos

- `index.html`: la página (necesita conexión para d3 y tipografías).
- `data/simple.csv`: la serie comuna-año, versión 2. Columnas: `comuna`, `comuna_label`, `year`,
  `indice` (3 a 12), y las fracciones del área residencial (0 a 1) `h4`, `h6`, `h10` (admite
  4, 6 o 10 pisos), `hlibre` (altura sin tope en algún régimen) y `hcasas` (tope de 10,5 m o
  menos en todos los regímenes, es decir, hasta 3 pisos). La fila `GRAN SANTIAGO` es el
  promedio ponderado por área.
- `data/simple_v1.csv`: la serie anterior (versión 1), con las mismas columnas. **Está
  reemplazada.** Se conserva para quienes ya la usaron. No mezclar las dos series.

## Versiones

- **Versión 2, diciembre de 2026.** Corrige normas de los planes e incorpora topes del PRMS y
  el artículo 28 quinquies de la LGUC. Los cortes de puntaje no cambian. El índice del Gran
  Santiago pasa de 9,1 a 8,6 en 1997 y de 6,7 a 6,6 en 2024.
- **Versión 1, hasta diciembre de 2026.** Publicada en `data/simple_v1.csv`. Desde el 17-11-2026
  `hcasas` usa un tope de 10,5 m; antes usaba 9 m ("sólo casas").

## Uso de los datos

Los datos por comuna y año de este sitio se pueden usar libremente citando la fuente (ver
"Cómo citar"). Los datos a nivel de polígono no se distribuyen.

## Cómo citar

Silva, H. E., K. Asahi y D. Gil (2026). *Trayectoria de la regulación de edificación en suelo
residencial en el Gran Santiago, 1997 a 2024*. Versión 2, diciembre de 2026: https://chile-zoning.github.io/

Los datos se usan en: Gil, D., Silva, H. E., & Asahi, K. (2026). Wealth, homeownership, and
land use regulatory changes. *Urban Studies, 0*(0). https://doi.org/10.1177/00420980261498609.
Versión en SSRN: https://papers.ssrn.com/abstract=7586760

## Agradecimientos

Los autores agradecen a Diego Benavides, Damián Maffioletti y José Portales por su excelente
asistencia de investigación, y a Andrea Herrera, Javier Peñafiel y Camila Carrasco por sus
contribuciones en las etapas iniciales del proyecto. También agradecen el financiamiento de
ANID a través de los proyectos FONDECYT Regular 1230839 y 1262470.
