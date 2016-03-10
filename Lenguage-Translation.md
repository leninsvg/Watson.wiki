Esta Api permite traducir un texto de una idioma a otro idioma. Para ser usado como un Nodo.js es nesesario:

 1. Adquirir el servio desde el siguiente link
 https://console.ng.bluemix.net/catalog/services/language-translation/

Una ves que se tiene el servicio es necesario averiguar la credencial que nos asigno. Para eso accedemos al panel de control de blumix por medio del siguiente link

https://console.ng.bluemix.net/?direct=classic/#/resources/orgGuid=a822728d-31f0-41bc-88aa-fda0e2bb67b2&spaceGuid=87b369bd-e406-4c98-b443-057d3907699e

 1. Una vez que estemos ahi nos dirigimos a la pestana de servicios > "Nuestro servicio de Transalation" >Credenciales de Servicio. En mi caso tengo la siguiente credencial

	{
	  "credentials": {
		"url": "https://gateway.watsonplatform.net/language-translation/api",
		"password": "20yf3vj72wPw",
		"username": "52db13e1-04ef-4941-b067-6bc9819330cf"
	  }
	}

 1. Con la credencial se puede utilizar el servicio de traduccion. Para esto ocupare un nodo js el cual tendra la siguiente estructura.

	var watson = require('watson-developer-cloud');
	var language_translation = watson.language_translation({
		username: '52db13e1-04ef-4941-b067-6bc9819330cf',
		password: '20yf3vj72wPw',
		version: 'v2'
	});
	language_translation.translate({
		text: 'hello am lenin and like to play in the summer',
		source: 'en',
		target: 'es'
	}, function (err, translation) {
		if (err)
			console.log(err)
		else
			console.log(translation);
	});

 1. Para que corra este programa necesitaremos importar una librería de IBM. **watson-developer-cloud**

Para mayor informcacion les dejo el siguiente link:
https://console.ng.bluemix.net/docs/services/WatsonLanguageTranslation/index.html#gettingstarted



**Nota:** Cabe destacar que la maryoria de productos watson funcionan a partir de un usuario y credencial la cual se genera a medida que se adquiere un servicio.