Esta Api Permite la convercion de un documento.

Los formatos de entrada del documento son HTML,Doc y Pdf. Luego del proceso de conversion se tiene como resultado documentos de tipo txt, json y html.

Credencial

	{
	  "credentials": {
		"url": "https://gateway.watsonplatform.net/document-conversion/api",
		"password": "CREaoIiDOrbc",
		"username": "02a15278-c7ea-4540-8227-2561c854fb9f"
	  }
	}




curl -X POST -u "8ffc0485-3d2f-4846-a348-bcc81ffde06b":"3mko89DXfpi0" -F config="{\"conversion_target\":\"ANSWER_UNITS\"}" -F file=@sample.pdf "https://gateway.watsonplatform.net/document-conversion/api/v1/convert_document?version=2015-12-15"

curl -X POST -u "8ffc0485-3d2f-4846-a348-bcc81ffde06b":"{3mko89DXfpi0}" -F config="{\"conversion_target\":\"ANSWER_UNITS\"}" -F "file=@sample.pdf;type=application/pdf" "https://gateway.watsonplatform.net/document-conversion/api/v1/convert_document?version=2015-12-15"