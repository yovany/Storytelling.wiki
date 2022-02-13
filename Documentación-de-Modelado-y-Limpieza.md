Para la elaboración del estudio se desarrollo una serie de pasos que permitieron entre otras cosas

* Limpieza de la información
* Calculo de nuevas métricas
* Exportación de la nueva base de datos

Este proceso se realizo en Python 3

**Cargamos las librerias a usar**


```python
import pandas as pd
import numpy as np
from sklearn import datasets
```

**Cragamos la fuente de datos**


```python
url = "/Users/yovany/Downloads/Salary_Survey_2021.csv"
df = pd.read_csv(url,sep='\t')
```

**Describimos los campos contenidos en el archivo original**

|Campo|Tipo|Descripción|
|:------|:------:|:------|
|Timestamp|DATETIME|Fecha y hora del registro|
|How old are you?|VARCHAR|Rango de edad del encuestado|
|Industry|VARCHAR|Sector economico o industrial donde labora el encuestado|
|Job title|VARCHAR|Puesto que desempeña el encuestado|
|Additional context on job title|VARCHAR|Descripción que extiende el contexto del puesto desempeñado|
|Annual salary|INTEGER|Monto del ingreso anual, considerando 40 hrs de trabajo a la semana y 52 semanas por años|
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

**Hacemos la limpieza del campo Country**


```python
df['Country']=df['Country'].str.upper()
df['Country']=df['Country'].str.strip()
df['City']=df['City'].str.strip()
```


```python
paises=['UNITED STATES','US','USA','U.S.','UNITED STATES OF AMERICA','U.S>','ISA'
,'UNITED STATE','U.S.A','U.S.A.','AMERICA'
,'CANADA','BERMUDA','THE UNITED STATES','UNITED STATE OF AMERICA'
,'UNITED STATED','USA-- VIRGIN ISLANDS','UNITED STATWS','U.S'
,"WE DON'T GET RAISES, WE GET QUARTERLY BONUSES, BUT THEY PERIODICALLY ASSES INCOME IN THE AREA YOU WORK, SO I GOT A RAISE BECAUSE A 3RD PARTY ASSESSMENT SHOWED I WAS PAID TOO LITTLE FOR THE AREA WE WERE LOCATED"
,'UNITES STATES','U. S.','UNITED SATES'
,'UNITED STATES OF AMERICAN','UNIITED STATES'
,'WORLDWIDE (BASED IN US BUT SHORT TERM TRIPS AROUDN THE WORLD)'
,'UNITED SATES OF AMERICA','UNITED STATES (I WORK FROM HOME AND MY CLIENTS ARE ALL OVER THE US/CANADA/PR','UNTED STATES','UNITED STATESP','UNITED STATTES'
,'UNITED STATEA','UNITED STATEES'
,'I AM LOCATED IN CANADA BUT I WORK FOR A COMPANY IN THE US'
,'UNIYED STATES','UNIYES STATES','UNITED STATES OF AMERICAS','U.A.'
,'PUERTO RICO','US OF A','U.SA'
,'UNITED STATUS','CURRENTLY FINANCE','UXZ'
,'USS','UNITEED STATES' 
,'UNITED STARES','I.S.','UNITE STATES','THE US'
,'FOR THE UNITED STATES GOVERNMENT, BUT POSTED OVERSEAS','IS' "COTE D'IVOIRE" 'FROM ROMANIA, BUT FOR AN US BASED COMPANY'
,'UNITEDSTATES'
,'UNITED STATEW','UAE' 
,'BONUS BASED ON MEETING YEARLY GOALS SET W/ MY SUPERVISOR' 
,'INTERNATIONAL','JAPAN, US GOV POSITION'
,"I EARN COMMISSION ON SALES. IF I MEET QUOTA, I'M GUARANTEED ANOTHER 16K MIN. LAST YEAR I EARNED AN ADDITIONAL 27K. IT'S NOT UNCOMMON FOR PEOPLE IN MY SPACE TO EARN 100K+ AFTER COMMISSION."
,'UNITED STATUES','UNTIED STATES'
,'USA (COMPANY IS BASED IN A US TERRITORY, I WORK REMOTE)','USAB'
,'UNITIED STATES','UNITED STTES','REMOTE' 
,'I WAS BROUGHT IN ON THIS SALARY TO HELP WITH THE EHR AND VERY QUICKLY WAS PROMOTED TO CURRENT POSITION BUT COMPENSATION WAS NOT ALTERED.'
,'UNITER STATEZ','U. S','USA TOMORROW'
,'UNITED STATEDS','US GOVT EMPLOYEE OVERSEAS, COUNTRY WITHHELD'
,'SAN FRANCISCO','USAT','🇺🇸','UNITEF STATED','UA','USAA','UNITED STATES- PUERTO RICO'
,'Y','UNITED Y','CALIFORNIA','FROM ROMANIA, BUT FOR AN US BASED COMPANY'
,'USD' "USA, BUT FOR FOREIGN GOV'T" 'UNITED STATSS'
,'I WORK FOR A UAE-BASED ORGANIZATION, THOUGH I AM PERSONALLY IN THE US.'
,'UNITED  STATES','UNITED STATSS','USD','IS',"USA, BUT FOR FOREIGN GOV'T"
,'UNITED STATES IS AMERICA']
```


```python
df=df.replace(to_replace =paises, value ="USA")
df=df.replace(to_replace ='REMOTE (PHILIPPINES)', value ="PHILIPPINES")
```


```python
paises=['UNITED KINGDOM','UK','SCOTLAND','ENGLAND','GREAT BRITAIN',
 'NORTHERN IRELAND','ENGLAND/UK','ENGLAND, UK.','BRITAIN',
 'UNITED KINGDOM (ENGLAND)','UNITED KINGDOM.','U.K.','UNITED KINDOM',
 'ENGLAND, UK','JERSEY, CHANNEL ISLANDS',
 'UK (NORTHERN IRELAND)','UK FOR U.S. COMPANY','UNITED KINGDOMK',
 'WALES (UNITED KINGDOM)','ENGLAND, GB','U.K. (NORTHERN ENGLAND)','U.K',
 'ENGLAND, UNITED KINGDOM','ENGLANG','WALES','UK (ENGLAND)',
 'UK, REMOTE','SCOTLAND, UK','UNITES KINGDOM',
 'WALES, UK','WALES (UK)','ISLE OF MAN',
 'NORTHERN IRELAND, UNITED KINGDOM',
 'UK, BUT FOR GLOBALLY FULLY REMOTE COMPANY']
```


```python
df=df.replace(to_replace =paises, value ="UK")
```


```python
df=df.replace(to_replace ='$2,175.84/YEAR IS DEDUCTED FOR BENEFITS', value ='NA')
df=df.replace(to_replace ='ITALY (SOUTH)', value ='ITALY')
df=df.replace(to_replace =['CANDA','CANADA AND USA','CANADA, OTTAWA, ONTARIO','CANADW','CAN','CANDA' 'CANADA AND USA','CSNADA','CANAD','COMPANY IN GERMANY. I WORK FROM PAKISTAN.','CANADÁ'], value ="CANADA")
df=df.replace(to_replace ='CZECHIA', value ='CZECH REPUBLIC' )
df=df.replace(to_replace =['NEW ZEALAND AOTEAROA','NZ','FROM NEW ZEALAND BUT ON PROJECTS ACROSS APAC','AOTEAROA NEW ZEALAND'], value ="NEW ZEALAND")
df=df.replace(to_replace =['AUSTRALI', 'AUSTRALIAN'], value ="AUSTRALIA")
df=df.replace(to_replace =['NL','THE NETHERLANDS','NEDERLAND'], value ="NETHERLANDS")
df=df.replace(to_replace ='AUSTRIA, BUT I WORK REMOTELY FOR A DUTCH/BRITISH COMPANY', value ="AUSTRIA")
df=df.replace(to_replace ='BRASIL', value ="BRAZIL")
df=df.replace(to_replace ='N/A (REMOTE FROM WHEREVER I WANT)', value ="NA")
df=df.replace(to_replace ='ARGENTINA BUT MY ORG IS IN THAILAND', value ="THAILAND")
df=df.replace(to_replace ="I WORK FOR AN US BASED COMPANY BUT I'M FROM ARGENTINA.", value ="ARGENTINA")
df=df.replace(to_replace ='N/A', value ="NA")
df=df.replace(to_replace ='MÉXICO', value ="MEXICO")
df=df.replace(to_replace ='DANMARK', value ="DENMARK")
```


```python
df['Country']=df['Country'].str.capitalize()
```

**Para el estudio es necesario convertir las cifras a pesos colmbianos por lo que se hace la conversión de divisas**


```python
def convierte(row):
    result = 0.0
    if row['Currency']=='USA':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*3925.99
    elif row['Currency']=='GBP':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*5318.93
    elif row['Currency']=='CAD':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*3080.92
    elif row['Currency']=='EUR':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*4453.53
    elif row['Currency']=='AUD/NZD':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*2800.78
    elif row['Currency']=='CHF':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*4246.72
    elif row['Currency']=='ZAR':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*258.00
    elif row['Currency']=='SEK':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*420.28
    elif row['Currency']=='HKD':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*503.34
    elif row['Currency']=='JPY':
        result = pd.to_numeric(row['Annual salary'].replace(",", ""),errors='coerce')*34.05    
    return result
```


```python
def convierte_compensacion(row):
    result = 0.0
    if row['Other monetary comp']!='nan':
        row['Other monetary comp']=0.0
    if row['Currency']=='USA':
        result = pd.to_numeric(row['Other monetary comp'])*3925.99
    elif row['Currency']=='GBP':
        result = pd.to_numeric(row['Other monetary comp'])*5318.93
    elif row['Currency']=='CAD':
        result = pd.to_numeric(row['Other monetary comp'])*3080.92
    elif row['Currency']=='EUR':
        result = pd.to_numeric(row['Other monetary comp'])*4453.53
    elif row['Currency']=='AUD/NZD':
        result = pd.to_numeric(row['Other monetary comp'])*2800.78
    elif row['Currency']=='CHF':
        result = pd.to_numeric(row['Other monetary comp'])*4246.72
    elif row['Currency']=='ZAR':
        result = pd.to_numeric(row['Other monetary comp'])*258.00
    elif row['Currency']=='SEK':
        result = pd.to_numeric(row['Other monetary comp'])*420.28
    elif row['Currency']=='HKD':
        result = pd.to_numeric(row['Other monetary comp'])*503.34
    elif row['Currency']=='JPY':
        result = pd.to_numeric(row['Other monetary comp'])*34.05    
    return result
```

**Se crean los campos Annual salary, Compensation y Total income**


```python
df["Annual salary"] = df.apply(convierte, axis=1)
```


```python
df["Compensation"] = df.apply(convierte_compensacion, axis=1)
```


```python
df["Total income"] = df["Compensaciones"]+df["Salario_Anual"]
```

**Se hace una ligera limpieza del campo ciudad, sin embargo por la cantidad de errores en el archivo se requiere de otras medidas para homologar este campo**


```python
df=df.replace(to_replace ="**Too small a sample size, can't share", value ="NA")
df=df.replace(to_replace ='(Anonymous)', value ="NA")
df=df.replace(to_replace ='(Province of Alberta)', value ="NA")
df=df.replace(to_replace ='(Rural)', value ="NA")
df=df.replace(to_replace ='-', value ="NA")
df=df.replace(to_replace ='--', value ="NA")
df=df.replace(to_replace ='---', value ="NA")
df=df.replace(to_replace ='-----', value ="NA")
df=df.replace(to_replace ='.', value ="NA")
df=df.replace(to_replace ='..', value ="NA")
df=df.replace(to_replace ='/', value ="NA")
df=df.replace(to_replace ='0000', value ="NA")
df=df.replace(to_replace ='12043', value ="NA")
df=df.replace(to_replace ='46901', value ="NA")
df=df.replace(to_replace ='60k Small City', value ="NA")
df=df.replace(to_replace ='A Coruña', value ="NA")
df=df.replace(to_replace ='A city in the UK', value ="NA")
df=df.replace(to_replace ='A city small enough to not answer this question', value ="NA")
df=df.replace(to_replace ='A large city', value ="NA")
df=df.replace(to_replace ='A major Canadian city', value ="NA")
df=df.replace(to_replace ='A major one', value ="NA")
df=df.replace(to_replace ='A small city', value ="NA")
df=df.replace(to_replace ='A very large city', value ="NA")
df=df.replace(to_replace ='Albany-Schenectady-Troy Metro Area', value ="Albany")              
df=df.replace(to_replace ='Alsace (remote to Paris)', value ="Alsace")
df=df.replace(to_replace ='An exact answer would out me', value ="NA")                            
df=df.replace(to_replace ='Anaheim-Santa Ana-Irvine metro region', value ="Anaheim")
df=df.replace(to_replace ='Ann Arbor area', value ="Ann Arbor")
df=df.replace(to_replace =['Annapolis Junction','Annapolis Valley'], value ="Annapolis")
df=df.replace(to_replace =['Arlington Heights','Arlington, VA','Arlington, VA (Washington D.C. metro area)'], value ="Arlington")
df=df.replace(to_replace =['AtlantA','Atlanta Metro','Atlanta metro area','Atlanta suburb','Atlanta, GA','Atlanta, Georgia','Atlanta/Decatur'], value ="Atlanta")
df=df.replace(to_replace ='Auburn Hills', value ="Auburn")
df=df.replace(to_replace =['Augusta - remote','Augusta IL'], value ="Augusta")
df=df.replace(to_replace =['Austin / New York','Austin Metro Area','Austin metro area','Austin, TX','Austin, Texas'], value ="Austin")
df=df.replace(to_replace ='Australia not Sydney', value ="Australia")
df=df.replace(to_replace ='Belfast - for context, our organization has country-based payscales, not city/state', value ="Belfast")
df=df.replace(to_replace ='Bellingham (remote)', value ="Bellingham")
df=df.replace(to_replace =['Bellevue, WA,','Bellevue, wa, usa'], value ="Bellevue")
df=df.replace(to_replace ='Bellingham (remote)', value ="Bellingham")
df=df.replace(to_replace ='Belmont, CA (SF Bay Area)', value ="Belmont")
df=df.replace(to_replace =['Benton Harbor','Benton harbor'], value ="Benton")
df=df.replace(to_replace ='Bergen County', value ="Bergen")
df=df.replace(to_replace =['Berkeley, CA','Berkley Heights'], value ="Berkley")
df=df.replace(to_replace =['Berlin (remote for US clients)','Berlin, Germany'], value ="Berlin")
df=df.replace(to_replace ='Bethesda MD', value ="Bethesda")
df=df.replace(to_replace ='Bethlehem, PA', value ="Bethlehem")
df=df.replace(to_replace =['Beverly Hills','Beverly Hills, CA'], value ="Beverly")
df=df.replace(to_replace ='Birmingham UK', value ="Birmingham")
df=df.replace(to_replace ='Bloomfield Hills', value ="Bloomfield")
df=df.replace(to_replace =['Boston (Somerville specifically)','Boston (greater Boston metro area)','Boston (suburb)','Boston Area','Boston MA','Boston Massachusetts','Boston Metro','Boston Metro Area','Boston Metro area','Boston Suburb','Boston area','Boston metro','Boston suburbs','Boston(ish)','Boston/Cambridge'], value ="Boston")
df=df.replace(to_replace =['Boulder City','Boulder but we are remote','Boulder, CO'], value ="Boulder")

df=df.replace(to_replace ='Brigham City', value ="Brigham")
df=df.replace(to_replace ='Brighton & Hove', value ="Brighton")
df=df.replace(to_replace ='Bristol UK', value ="Bristol")
df=df.replace(to_replace =['British Columbia (Province)','British Columbia (not a city, but I am rural)','British columbia'], value ="British Columbia")              
```


```python
df['City']=df['City'].str.upper()
df['City']=df['City'].str.strip()
```


```python
cities=df['City']
columna=[]
for i in range(0,len(cities)):    
    try:
        cadena=cities[i].split(',')
        columna.append(cadena[0])
    except:
        columna.append('NA')
df = df.assign(City = columna)
```


```python
cities=df['City']
columna=[]
for i in range(0,len(cities)):    
    try:
        cadena=cities[i].split('(')
        columna.append(cadena[0])
    except:
        columna.append('NA')
df = df.assign(City = columna)
```


```python
cities=df['City']
columna=[]
for i in range(0,len(cities)):
    if len(cities[i]) > 20:
        columna.append('NA')
    else:
        columna.append(cities[i])
df = df.assign(City = columna)
```

**Por último de hace la exportación del archivo para generar el reporte**


```python
df.to_csv('Salary_Survey_2021_Clean1.csv')
```

**Adicional a los cambio implementados en este codigo, durante la implementación se identificó la necesidad de desarrollar métricas adicionales que se implementaron directamente dentro del reporteador, a continuación se detallan las métricas creadas y el codigo implementado**

**Country count:**

COUNT_DISTINCT(Country)

**Industry count**

COUNT_DISTINCT(Industry)


```python

```
