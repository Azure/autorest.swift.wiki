1. [Install autorest on your machine](https://github.com/Azure/autorest/blob/master/docs/installing-autorest.md).

2. Convert your Swagger.json into the code model format using:
```
autorest --v3 --inspector --inspector.output-folder=./inspector --inspector.clear-output-folder --use:@autorest/modelerfour@4.15.396 --modelerfour.always-create-content-type-parameter:true --modelerfour.always-create-content-type-parameter:true --input-file=swagger.json
```
This will output a number of files so you can inspect the conversion process. Ultimately, you only need the file labeled `code-model-v4-2.yaml`. Place that in the Documents folder on your Mac.

3. Open the `autorest.swift` project in XCode and run it. When asked, grant permission to access your Documents folder.