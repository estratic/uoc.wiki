# [Carpeta /src](https://github.com/jestebango/uoc/tree/master/src)

* extractDGOJ.py:					extrae operadores con licencia
* scrapCamaras.py: 				        extrae delegaciones
* scrapWiki.R:						extrae datos censales
* TwitterEmpresasJuego.R	                        extrae las variables de Twitter

El código final que se ha utilizado es el siguiente:

Los códigos con los que se ha generado el dataset se han elaborado en lenguaje Python y R.

Para el scraping de la página web de la Dirección General de Ordenación del juego heos utilizado Python. El script utilizado es el siguiente:

```python

import urllib
import ssl
import pandas as pd
from bs4 import BeautifulSoup

# Función para devolver una cadena única separando los elementos por comas a partir de los elementos de una lista
def lista_cadena(lista):
    enCadena=""
    
    if (len(lista)==1):
        enCadena=enCadena+lista[0]
        
    else:
        for elto in lista:    
        
            enCadena=enCadena+elto
            if (elto!=lic[len(lic)-1]):
                enCadena=enCadena+','
            
    return enCadena   
    

# Con archivos locales guardados con el navegador
file1 = "file:///F:\PEC1WEBSCRAPING\Buscador de Operadores _ Dirección General de Ordenación del Juego.html"
file2 = "file:///F:\PEC1WEBSCRAPING\Buscador de Operadores _ Dirección General de Ordenación del Juego2.html"
file3 = "file:///F:\PEC1WEBSCRAPING\Buscador de Operadores _ Dirección General de Ordenación del Juego3.html"

# Creación de contexto SSL 
ctx = ssl.create_default_context()
ctx.check_hostname = False
ctx.verify_mode = ssl.CERT_NONE

# URL remotas
# CONCURSOS
url1 = "https://www.ordenacionjuego.es/es/operadores/buscar?field_got_tid=All&field_gat_tid=All&field_gct_tid=999993&field_dominio="
# APUESTAS
url2 = "https://www.ordenacionjuego.es/es/operadores/buscar?field_got_tid=All&field_gat_tid=999992&field_gct_tid=All&field_dominio="
# OTROS JUEGOS
url3 = "https://www.ordenacionjuego.es/es/operadores/buscar?field_got_tid=999991&field_gat_tid=All&field_gct_tid=All&field_dominio="

urls = (url1,url2,url3)
#urls = {file1,file2,file3}


# CON URL REMOTA

# Dos alternativas:
#   - CASO 1: No almacenar el tipo de licencia singular (concursos, apuestas u otros)
#   - CASO 2: Almacenar el tipo de licencia
# NOTA: Se ha implementado sólo el CASO 1, para el caso 2 habría que crear un campo adicional para almacenar el tipo de 
# licencia; en cada iteración un tipo diferente por lo que habría empresas repetidas con mismo nombre, url pero distintas 
# licencias. 
# Almacenar el tipo de licencia podría ser útil por ejemplo si se desea realizar un estudio más específico por categorías

# CASO 1 (sólo es necesario un diccionario para las tres iteraciones, el diccionario no admite duplicados en el índice)
# ---------------------------------------------------------------------------------------------------------------------
# datURL almacena los nombres y urls 

datURL = dict()

for url in urls:
    
    pagina = urllib.request.urlopen(url,context=ctx)
    soup = BeautifulSoup(pagina,"lxml")
    contenidos = soup.find("div",class_="view-content").find_all("a")

    for empresa in contenidos:
        nombre = empresa.text.strip()
        link = "https://www.ordenacionjuego.es" + empresa.get("href").strip()
        datURL[nombre]=link
        print(nombre,link)
        
#print(datURL)
     
# Web scraping de empresas individuales   
# Con los resultados almacenados en el diccionario datURL, se realiza scraping sobre cada página individual de cada empresa

datasetFinal = []

#url1 = "file:///F:\PEC1WEBSCRAPING\Bluesblock, SA _ Dirección General de Ordenación del Juego.html"

#url1="https://www.ordenacionjuego.es/es/op-antena3juegos"


#if url1 != '':
for url in datURL.values():

    #pagina = urllib.request.urlopen(url)
    pagina = urllib.request.urlopen(url, context=ctx)
    soup = BeautifulSoup(pagina,"lxml")
    contenidos = soup.find(attrs={'id':'operatorContent'})

    # Campo NOMBRE
    nombre = contenidos.find(attrs={'id':'operatorTitle'}).text.strip() # Strip para eliminar posibles espacios

    # Campo LICENCIAS(SINGULARES)
    licencias = contenidos.find(attrs={'id':'operatorSingular'}).find_all('li')
    lic=[]

    for licencia in licencias:
    	lic.append(licencia.text)
        
    # Se procesa para que se almacenen con la forma Concursos,Lotería,... en una cadena de texto única 
    # Se podrían haber almacenado como variables binarias (Concursos=Sí/No, Loterías=Sí/No,...)

    campoLicencias = lista_cadena(lic)
    
    # Campo DOMINIOS
    dominios = contenidos.find(attrs={'id':'opetatorBody'}).find_all('li')
    #print(dominios)
    dom=[]
    #if not dominios:
    #    dom = 'Sin_dominio'
        
    #else:
    #    for dominio in dominios:
    #    	if dominio.find('a'):
	#           	dom.append(dominio.find('a').text)

    if dominios:
        for dominio in dominios:
        	if dominio.find('a'):
	           	dom.append(dominio.find('a').text)
            
    # Se procesan los dominios recuperados para dejarlos en una única cadena
     
    campoDominios = lista_cadena(dom)

    # Se añaden al total de observaciones
    
    datasetFinal.append((nombre,campoLicencias,campoDominios))

# Peculiaridades de los datos almacenados
#   1. Licencias: puede haber operadores que al buscar en el formulario aparezcan como poseedores de licencias, pero que
#      al acceder a su URL específica no muestren ninguna licencia (ej: antena3juegos). Si se consulta la tabla se puede ver
#      que tiene la licencia extinguida. Se especifica como 'Sin licencia vigente'
#   2. Dominios: en el caso de operadores que no tengan dominio, se especifica como 'Sin dominio'
    
# ALMACENAMIENTO EN DATAFRAME
#df['date'] = pd.to_datetime(df['date']) # yyyy-mm-dd

df = pd.DataFrame(datasetFinal, columns=['Nombre','Licencias','Dominios'])
#df.head()
#df.tail()
print(df)
df.to_csv('F:\\operadoresDGOJ.csv',index=False, encoding='utf-8')
#df = pd.read_csv('operadores.csv',encoding='utf-8')

#for valores in zip(datURL.keys(),datURL.values()):
#    print(valores)
```
En el caso de la exploración de Twitter se aprovecha la potencia de las funciones ya existentes en las librerías.:

* library(twitteR)
* library(ROAuth)

Las variables o atributos extraidos con twitter han sido 17:

* description, describe el usuario
* statusesCount, recoge la actividad del usuario, incluyendo retweets
* followersCount, recoge el número de seguidores del usuario
* favoritesCount, recoge los tweets o retweets que han sido marcados como favoritos por el usuario 
* friendsCount, recoge el número de usuarios a los que sigue este usuario
* url, incorpora la dirección web que ha incluido el usuario
* name, recoge el nombre del usuario en su cuenta
* created, indica en que fecha fue creado el usuario
* protected, indica si los tweets e información de la cuenta está o no protegida
* verified, indica si el usuario ha verificado la cuenta
* screenName, indica el nombre o alias del usuario
* location, aparece recogido si existe una localización específica de usuario           
* lang, indica el idioma autoidentificado por el usuario
* id, es el número de identificación único del usuario para twitter
* listedcount, indica el número de listas públicas del que el usuario es parte
* followRequestSent, si se ha enviado solicitud de amistad
* profileImageUrl, sitio donde se encuentra la imagen del perfil del usuario

Asimismo se crea la variable UsuarioTwitter, variable-conexión propia que vincula al usuario con otras tablas de este proyecto, en función de su perfil en twitter. Coincide con la variable name dada por twitter.

El código que ha servido para la extracción es el siguiente:
```R
## Twitter API  (Juego-DataScience, para la práctica)
#Sitio de la API https://apps.twitter.com/app/14410452/show (con login twitter)

#Carga de librerías
library(twitteR)
library(ROAuth)

#Credenciales 
clave_API <- "hashclaveAPI" # From dev.twitter.com
clave_API_Secreta <- "hashclavesecretaAPI" # De dev.twitter.com
token <- "hashtoken" # De dev.twitter.com
token_secreto <- "hashtokensecreto" # De dev.twitter.com

# Conexión con Twitter
setup_twitter_oauth (clave_API, clave_API_Secreta, token, token_secreto)

#Creamos lista completa para toda las empresas (tengan o no usuario de twitter)
listadeusuarios <- c('Bluesblock, SA','CodereApuestas','Concursos_multiplataformas', 'CasinoGranMad','Eurojuego','JS2015Games', 'loterias_es', 'Suertia', 'MARCAapuestas', '888pokerSpain', 'JueggingES', 'Starvegas SA', 'Betfair_ES', 'BetwayES', 'CasinoBcnES', 'sportium', 'ijuego', 'ebingo_es','apuestasRETA','bwin_es','Paston_es','EurobetInternational','circus_es','GoldenPark_Esp','GtechSpain','bet365_es','Interwetten_Esp','Titanbet_Espana','KambiSpain','luckia_es','Marathonbet_es','merkurmagic','Paf consulting','carcaj','StarCasino_ES','PokerStarsSpain','wanabet_es','planetwin365es','Kirolbet_es','WilliamHillES','Yobingo','Casino777es','botemania','Cigagameonline','HillsideEspa_aLeisure','NetEntGamming','PrimaNetworks','PtEntretenimientoonline','enracha','BingoTombola','ventura24','vivelasuerte')

#Lanzamos búsqueda datos sobre usuarios específicos que si tienen cuenta.
#Almacenamos los resultados en una lista
usodetwitter <- lookupUsers(c('CodereApuestas','CasinoGranMad','Eurojuego','loterias_es', 'Suertia', 'MARCAapuestas', '888pokerSpain', 'JueggingES', 'Betfair_ES', 'BetwayES', 'CasinoBcnES', 'sportium','ebingo_es','apuestasRETA','bwin_es','Paston_es','circus_es','GoldenPark_Esp','bet365_es','Interwetten_Esp','Titanbet_Espana','luckia_es','Marathonbet_es','merkurmagic','StarCasino_ES','PokerStarsSpain','wanabet_es','planetwin365es','Kirolbet_es','WilliamHillES','Yobingo','Casino777es','botemania','enracha','BingoTombola','ventura24','vivelasuerte'), includeNA=TRUE)
```