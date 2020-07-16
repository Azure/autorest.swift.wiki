1. [Install autorest on your machine](https://github.com/Azure/autorest/blob/master/docs/installing-autorest.md).

2. Convert your Swagger.json into the code model format using:
```
autorest --input-file=swagger.json --output-folder=ServiceName --namespace=ServiceName --output-artifact=code-model-v4-no-tags --python --use=@autorest/python@5.1.0-preview.4

```
The Python code can be discarded. You only need the file labeled `code-model-v4-no-tags.yaml`. Place that in the Documents folder on your Mac.

3. Open the `autorest.swift` project in XCode and run it. When asked, grant permission to access your Documents folder.