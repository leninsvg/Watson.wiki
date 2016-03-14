# Que es Watson

Watson proporciona servicios adaptables, interactivos y contextuales. Estos servicios proporcionan respuestas basadas en la información que han adquirido con el tiempo. 

Watson actualmente tiene un conjunto de **15 servicios** en los cuales varia su función, uso y lenguajes soportados.

# Servicios

## AlchemyAPY

AlchemyAPI  utiliza  tecnología de procesamiento de lenguaje natural y algoritmos de aprendizaje automático para extraer  información sobre personas, lugares, empresas, temas, hechos, relaciones, autores y lenguas. Y en funcion de esto dar una respuesta.

Esta API facilita el análisis de contenido en páginas web. Y permite analizar contenido Html, Url y texto.

### Lenguajes soportados

 1. Python
 1. PHP 
 1. Node.js
 1. Ruby 
 1. Java 
 1. Android OS 
 1. C/C++
 1. Perl 
 1. C# (.NET)

### Ingreso de informacion

Este servicio permite el acceso de información en tres formatos:

 1. Html
 1. Url
 1. texto

Lenguajes soportados.


Introducción de datos para análisis.
Forma de consultar la data.
Funcionalidades que brinda.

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