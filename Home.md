# Que es Watson

Watson proporciona servicios adaptables, interactivos y contextuales. Estos servicios proporcionan respuestas basadas en la información que han adquirido con el tiempo. 

Watson actualmente tiene un conjunto de **15 servicios** en los cuales varia su función, uso y lenguaje soportado.

# Servicios

## 

Lenguajes soportados.

Los Lenguajes soportados por Watson varían dependiendo del servicio. 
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