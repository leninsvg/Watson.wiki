# Que es Watson

Watson proporciona servicios adaptables, interactivos y contextuales. Estos servicios proporcionan respuestas basadas en la información que han adquirido con el tiempo. 

Watson actualmente tiene un conjunto de **15 servicios** en los cuales varia su función, uso y lenguajes soportados. Todos estos servicios son privados es decir tiene un costo el cual varia dependiendo del servicio, ademas para el uso de un servicio se necesita de un usuario y password que es generado al crear el servicio. 

El valor monetario de los servicios de Watson varia en función del consumo. Esto quiere decir que cada ves que se use se paga por lo que se haya consumido de servicio y el pago es independiente por servicio. Ademas todos sus servicios son dependientes del Internet.

# Servicios

 1. AlchemyAPY: Utiliza  tecnología de procesamiento de lenguaje natural y algoritmos de aprendizaje para extraer contenido de sobre personas, lugares, empresas, temas, hechos, autores y lenguas.
 1. Concept Expansion: correlaciona eufemismos y términos coloquiales con frases más conocidas. Ej Nueva York -> La gran Manzana
 1. Concept Insights: Correlaciona palabras introducidas por el usuario con los conceptos de dichas palabras en base a la Wikipedia en inglés y  en función de esto sugiere resultados.
 1. Dialog: Proporciona diálogos virtuales con los usuarios por medio de los cuales genera fluidez de contenido.
 1. Document Conversion: Proporciona un convercion de HTML,Doc y Pdf a  txt, json y html.
 1. Language Translation: Permite identificar el idioma en el que se expresa el texto y, a continuación la convercion a otro idioma
 1. Natural Language Classifier: Permite clasificar una entrada de texto en función de una estructura de datos.
 1. Personality Insights: A partir de un texto determina la personalidad de una persona.
 1. Question and Answer: Permite a las aplicaciones enviar preguntas y recibir respuestas.
 1. Relationship Extraction: A partir de una entrada de texto la analiza y extrae la información con mayor relevancia. (Personas, Lugares, etc). Su funcionamiento es parecido al de entity de ApiAlchemy.
 1. Retrieve and Rank:Este Permite encontrar la información más relevante para su consulta con datos almacenados en la nuve.
 1. Speech to Text:Convierte la voz humana en texto escrito.
 1. Text to Speech: A partir de texto genera salidas de audio sintetizadas completas con cadencia y entonación.
 1. Tradeoff Analytics: En función de varios datos ingresados facilitan la toma de decisiones. Por ejemplo en funcion de una base de datos de Celulares ayuda al usuario en función de criterios de búsqueda a tomar una decisión.
 1. Visual Recognition: Permite analizar el aspecto visual de las imágenes o fotogramas de vídeo para entender lo que está sucediendo. Analiza ensenas gráficas.

## AlchemyAPY

AlchemyAPI  utiliza  tecnología de procesamiento de lenguaje natural y algoritmos de aprendizaje automático para extraer  información de personas, lugares, empresas y otras entidades. 

Esta api analiza el contenido de paginas web, texto  e imagenes.

### Lenguajes soportados

**Lenguaje de Maquina**

 1. Python
 1. PHP 
 1. Node.js
 1. Ruby 
 1. Java 
 1. Android OS 
 1. C/C++
 1. Perl 
 1. C# (.NET)

**Lenguaje Naturales**

 1. English
 1. French
 1. German
 1. Italian
 1. Portuguese
 1. Spanish
 1. Russian
 1. Arabic

### Ingreso de informacion

Este servicio permite el acceso de información en tres formatos:

 1. Html
 1. Url
 1. texto

### Forma de uso

**Requisitos**

Para su uso es necesario crear el servicio y adquirir el JDK en función del lenguaje a ser usado.

 1. **Obtención del servicio**

 https://console.ng.bluemix.net/catalog/

 1. **Obtención del SDK**

 http://www.alchemyapi.com/developers/sdks

**Uso C#**

 1. Verificar la conexión a Internet
 1. Descargarnos el SDK
 1. El SDK que descarguemos tendra el api_key.txt. Copiamos nuestra key y la pegamos en este archivo.
 1. Compilamos el SDK y generamos la DLL
 1. Copitamos la DLL y api_key.txt en el proyecto a ser usado

Una vez que hayamos realizado esto ya podremos utilizar esta api. Para su uso es sencillo únicamente llamamos a los métodos e ingresamos datos.

**Sitaxis**

Para su uso es necesario importar la librería y crear un objeto de tipo librería, con esto ya se podrá hacer uso de los métodos de ApiAlchemi.

	using System;
	using System.IO;
	using AlchemyAPI;

	public class TestApp
	{
		static public void Main ()
		{
			// Create an AlchemyAPI object.
			AlchemyAPI.AlchemyAPI alchemyObj = new AlchemyAPI.AlchemyAPI();
			// Load an API key from disk.
			alchemyObj.LoadAPIKey("api_key.txt");
			
			xml = "Iniciando la Prueba";
			Console.WriteLine(xml);
			xml = alchemyObj.TextGetLanguage("Hola me llamo lenin");
			Console.WriteLine(xml);
			xml = alchemyObj.URLGetAuthor("https://github.com/Leningsv/Watson/wiki/AlchemyAPY");
			Console.WriteLine(xml);
			xml = alchemyObj.URLGetText("https://github.com/Leningsv/Watson/wiki/AlchemyAPY");
			Console.WriteLine(xml);
			xml = alchemyObj.URLGetTextSentiment("https://github.com/Leningsv/Watson/wiki/AlchemyAPY");
			Console.WriteLine(xml);
		}
	 
	}

### Tipo de Resultado

El resultado generado es en tres formatos: 

 1. XML
 1. JSON
 1. RDF	

Trabajar con este equipo me estresa, su lentitud me transtorna

curl -i -u "7bb46388-772f-4b88-ac1e-0d4a92166e5c":"1itNQovfvkCk" \
-F training_data=@/home/lenin/Downloads/weather_data_train.csv \
-F training_metadata="{\"language\":\"en\",\"name\":\"TutorialClassifier\"}" \
"https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers"

curl -u "7bb46388-772f-4b88-ac1e-0d4a92166e5c":"1itNQovfvkCk" \
"https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers/56ef4ax33-nlc-762"

curl -G -u "7bb46388-772f-4b88-ac1e-0d4a92166e5c":"1itNQovfvkCk" \
"https://gateway.watsonplatform.net/natural-language-classifier/api/v1/classifiers/56ef4ax33-nlc-762/classify" \
--data-urlencode "text=How hot will it be today?"