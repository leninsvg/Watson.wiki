# Introduccion

AlchemyAPI  utiliza  tecnología de procesamiento de lenguaje natural y algoritmos de aprendizaje automático para extraer  información sobre personas, lugares, empresas, temas, hechos, relaciones, autores y lenguas. Y en funcion de esto dar una respuesta.

Esta API facilita el análisis de contenido en páginas web accesibles desde **Internet, publicado contenido HTML o texto**. 

# Instalacion

Para la instalacion se necesitan varios requisitos:

 1. Key
 1. SDK

## Key

Para utilizar esta herramienta se requiere el uso de una key para generarla se tiene que acceder al siguiente link y generarla. 

http://www.alchemyapi.com/api/register.html

Una vez que llenen el formulario les llegara un correo que contiene la Key.

## SDK

Esto se enfoca en el leguage de programacion a ser usado. Para cada tipo de lenguage existe un SDK. Puenden descargarlo desde el siguiente link.

http://www.alchemyapi.com/developers/sdks

## Uso

Una ves que hayamos adquirido el SDK. Generalmente es un proyecto el cual genera una DLL, o una clase que contiene un conjuntos de metodos. Para ejecutar la clase o compilar la DLL es nesesario de la Key, la cual debera ser pegada en el archivo **api_key.txt**. Luego de esto de ejecutar la clase o compilarla se puede usar los metodos que esta contiene.

En el siguiente link esta un ejemplo y los pasos para su uso. http://www.alchemyapi.com/developers/getting-started-guide/using-alchemyapi-with-python

Para su uso en el caso de Python utilise la terminal en el ubunto 14.4 con resultados exitosos.

Ademas para ejecutar un proyecto implementado por nuestra parte es nesesario copiar dos archivos en nuestro proyecto, en mi caso  fueron:

 1. alchemyapi.py 
 1. api_key.txt

Estos archivos deben estar en el mismo directorio que estan las clases de nuestro proyecto

## Resultados.

Esta herramienta interpreta el texto asimilando el lenguje natural, ademas de esto soporta multiples lenguajes y varias fuentes de informacion. Para esto probe texto, texto en imagenes y paginas web. Cabe destacar que esta libreria  analizaba los sentimientos infundidos en cada pagina y en funcion de esto lo categoriza en funcion de un tipo de sentimiento.

Para este analisis utlitise los siguiente: 

        from alchemyapi import AlchemyAPI
        alchemyapi = AlchemyAPI()
        myText = "I'm excited to get started with AlchemyAPI!"
        response = alchemyapi.sentiment("text", myText)
        print "Sentiment: ", response["docSentiment"]["type"]
        myText = "Mi computadora es una basura"
        response = alchemyapi.sentiment("text", myText)
        print "Sentiment: ", response["docSentiment"]["type"]
        myText = "http://www.npr.org/2013/11/26/247336038/dont-stuff-the-turkey-and-other-tips-from-americas-test-kitchen"
        response = alchemyapi.sentiment("url", myText)
        print "Sentiment: ", response["docSentiment"]["type"]
        myText = "https://github.com/Leningsv/Watson/wiki"
        response = alchemyapi.sentiment("url", myText)
        print "Sentiment: ", response["docSentiment"]["type"]
        myText = "http://www.aporrea.org/regionales/n274175.html"
        response = alchemyapi.sentiment("url", myText)
        print "Sentiment: ", response["docSentiment"]["type"]
        myText = "http://tusimagenesde.com/wp-content/uploads/2014/12/imagenes-con-mensajes-6.jpg"
        response = alchemyapi.sentiment("url", myText)
        print "Sentiment: ", response["docSentiment"]["type"]
        myText = "http://frasesparaelamor.com/wp-content/uploads/2013/03/felicidad1.jpg"
        response = alchemyapi.sentiment("url", myText)
        print "Sentiment: ", response["docSentiment"]["type"]


Y como resultado luego de analizar toda la informacion ingresada, obtuve

	Sentiment:  positive
	Sentiment:  negative
	Sentiment:  positive
	Sentiment:  negative
	Sentiment:  neutral
	Sentiment:  negative
	Sentiment:  neutral