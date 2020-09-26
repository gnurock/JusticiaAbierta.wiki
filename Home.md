# Justicia Abierta


## Nombre detallado del proyecto.
Justicia Abierta : Análisis de sentencias judiciales con Inteligencia Artificial 
## Eje rector de impacto social 
Justicia
**Alineación o impacto hacia los Objetivos de Desarrollo Sostenible (ODS) de la Organización de las Naciones Unidas (ONU)**


## Paz, justicia e instituciones sólidas
De acuerdo con la ONU (Organización de las Naciones Unidas, 2020) las instituciones débiles y  el acceso limitado a la justicia es una grave amenaza para el desarrollo sostenible, las leyes y las políticas deben aplicarse sin ningún tipo de discriminación y las controversias deben resolverse mediante sistemas de justicia y política que funcionen bien. El presente proyecto busca analizar y mejorar una de las principales instituciones identificadas por la ONU : el poder judicial. En específico, el caso de México, dado que es uno de los países latinoamericanos con mayor índice de impunidad según el Índice de Escalas de Impunidad en el mundo (UDLAP, 2019),   en donde hace falta fortalecer el Estado de derecho, garantizar el acceso a la justicia y proteger los derechos humanos.

## Igualdad de género 
La ONU reconoce que existen leyes y normas sociales discriminatorias contra las mujeres, que siguen siendo generalizadas. En el caso particular de los litigios,  el acceso de las mujeres a la justicia se ve obstaculizado por prejuicios y asociaciones implícitas al género.

## Reducción de las desigualdades 
Adicional  a la categoría género, existen otras cualidades por las que las personas son juzgadas con sentencias discriminatorias. La ONU reconoce poblaciones vulnerables en riesgo de ser excluidas,  tales como: refugiados, migrantes, personas pertenecientes a pueblos indígenas, ancianos,personas con discapacidad y niños. 

## Descripción del problema específico
El Poder Judicial y sus sentencias son una ”caja negra” en México; hasta antes de Agosto de 2020, las leyes mexicanas permitían que el Poder Judicial publicara sólo las sentencias de “interés público”, un término ambiguo sujeto a interpretación que permitía que no se tuviera que publicar sentencia alguna. A partir de este año y gracias a una reforma a la Ley de Transparencia impulsada desde la > Sociedad Civil, el Poder Judicial de cada entidad está obligado a publicar TODAS las sentencias en el margen temporal de medio año a partir de la publicación de la modificación legislativa. 

Ahora bien,  en materia de perspectiva de género, en 2016 la Suprema Corte de Justicia de la Nación emitió un criterio obligatorio para aplicar justicia con perspectiva de género,  lo cual de acuerdo a (Equis Justicia para las mujeres, 2020) implica “hacer realidad el derecho a la igualdad, remediando las relaciones asimétricas de poder y situaciones estructurales de desigualdad, así como visualizando la presencia de estereotipos discriminatorios de género en la producción e interpretación normativa y en la valoración de hechos y pruebas”.


El hecho de tener todas las sentencias públicas representa una gran oportunidad para auditar al Poder Judicial , identificar si se está juzgando con perspectiva de género y en su defecto identificar áreas de mejora; pero también representa un reto, puesto que es una gran cantidad de información a analizar.  Tradicionalmente, el proceso de análisis de sentencias se hace manual, es decir , en base a la lectura e interpretación por parte de expertos en leyes y derechos humanos.  En esta línea, (Equis Justicia para las Mujeres, 2017) publicó una metodología de análisis de sentencias que consiste en 8 pasos, implementarlos en las miles de sentencias que serán publicadas entre 2020 y 2021 llevaría años y los recursos humanos disponibles difícilmente serían suficientes. 

Es en este sentido, el problema se puede resolver en gran medida al  hacer uso de la Inteligencia Artificial y las técnicas de procesamiento natural del lenguaje (NLP por sus siglas en inglés) para implementar un proyecto en dos fases :  

FASE I : Producto Mínimo Viable 
Esta fase es la que se ejecutaría dentro de  Saturdays AI y consiste en lo siguiente: 

1. Predecir fallos de sentencias en base a las palabras que utilizan los jueces. 
2. Hacer un análisis de las palabras más utilizadas por los jueces en casos sujetos de igualdad de género. 
3. Predecir si una sentencia será o no juzgada con perspectiva de género

## FASE II : Escalabilidad
Esta fase se pondría en marcha una vez que la gran mayoría de las sentencias sean publicadas, en  2021 y el alcance sería el siguiente:
1. Hacer un primer análisis que determine cuales son las sentencias prioritarias a analizar por los expertos en la materia.
2. Identificar patrones de discriminación en base al uso del lenguaje
3. Encontrar áreas de mejora para garantizar el acceso a la justicia 
4. Evaluar el desempeño de los diferentes Poderes Judiciales y/o jueces 

Este no es un problema nuevo en el campo de la Inteligencia Artificial , anteriormente se han utilizado técnicas de NLP para analizar juicios y predecir sentencias legales, destancando el estudio del articulo sobre prohibición y discriminación No. 14 de la Corte Europea de Derechos Humanos (Medvedeva,Vols,Wieling, 2019), también se han estudiado de manera teórica y empírica la toma de decisiones de jueces en relación al género y trasfondo político (Epstein L, et al. 2013; Rachlinski and Wistrich 2017; Frankenreiter 2018).  

## Hipótesis
El análisis del procesamiento natural del lenguaje de las sentencias judiciales emitidas por el Poder Judicial Mexicano puede predecir (a) un fallo positivo o negativo en una resolución judicial y (b) si la sentencia está juzgada o no con perspectiva de género. 

## Población objetivo/Unidad de análisis
Mujeres y niñas mexicanas que son parte en los juicios, ya sea la parte actora (la que demanda) o demandada. 

## Fuentes de información
En la primera fase del proyecto se analizarán las 76 resoluciones judiciales publicadas en el apartado de Igualdad de Género del Portal de Sentencias de la Suprema Corte de Justicia de la Nación, las cuales son sentencias pertenecientes a las distintas entidades federativas de México en las  diferentes materias (p.ej. civil, mercantil, penal, laboral, agraria, administrativa, fiscal y constitucional) . Las sentencias están publicadas en formato PDF (del inglés Portable Document Format) y se pueden descargar con herramientas de extracción de datos o Web Scraping para automatizar procesos. si la sentencias de este set nos brinda la calidad de contenido sobre otras fuentes, habría que medir y prever el esfuerzo en horas trabajo para extraer la información debido a que los formatos variar de pdf en pdf y aumentan su complejidad para extracción. 
En el dado caso de que por alguna razón no fuera factible utilizar este grupo de sentencias, se procedería a trabajar con el set de resoluciones de alguna de las entidades federativas, tales como Durango, uno de los estados que tiene más sentencias publicadas a la fecha. 





 
















 
