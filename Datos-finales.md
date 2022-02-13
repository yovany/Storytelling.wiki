Despues del modelado de datos se obtiene el siguiente layout, resaltamos que el mayor cambio consiste en la conversión de divisas de los montos de los ingresos y la limpieza de los campos de Country y City.


***



|Campo|Tipo|Descripción|
|:------|:------:|:------|
|Timestamp|DATETIME|Fecha y hora del registro|
|How old are you?|VARCHAR|Rango de edad del encuestado|
|Industry|VARCHAR|Sector economico o industrial donde labora el encuestado|
|Job title|VARCHAR|Puesto que desempeña el encuestado|
|Additional context on job title|VARCHAR|Descripción que extiende el contexto del puesto desempeñado|
|Annual salary|INTEGER|Monto del ingreso anual, considerando 40 hrs de trabajo a la semana y 52 semanas por años en pesos colombianos|
|Other monetary comp|INTEGER|Monto de ingresos adicionales considerando tiempo extra, bonos en un año promedio|
|Currency|VARCHAR|Divisa en la cual se persiben los ingresos|
|Currency - other|VARCHAR|Otra divisa en la que perciba ingresos|
|Additional context on income|VARCHAR|Descripción que extiende el contexto de los ingresos adicionales|
|Country|VARCHAR|Pais donde se desempeña laboralmente|
|State|VARCHAR|Estado donde se desempeña laboralmente|
|City|VARCHAR|Ciudad donde se desempaña laboralmente|
|Overall years of professional experience|VARCHAR|Años de experiencia laboral en total|
|Years of experience in field|VARCHAR|Años de experiencia laboral en el campo donde se desempeña|
|Highest level of education completed|VARCHAR|Maximo grado de estudios completados|
|Gender|VARCHAR|Genero|
|Race|VARCHAR|Raza del encuestado|
|Compensation|VARCHAR|Monto de ingresos adicionales considerando tiempo extra, bonos en un año promedio en pesos colombianos|
|Total Income|VARCHAR|Monto del total de los ingresos percibidos anualmente en pesos colombianos|