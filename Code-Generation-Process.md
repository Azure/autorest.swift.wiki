1. [Install autorest on your machine](https://github.com/Azure/autorest/blob/master/docs/installing-autorest.md).

2. Convert your Swagger.json to code using:
```
autorest --verbose --input-file=~/Documents/swagger.json 
  --output-folder=~/Documents/generated/sdk/NAME 
  --namespace=NAMESPACE --use=~/repos/autorest.swift/
```

3. If desired, go to the root of the generated code and run `jazzy` to generate documentation.

4. Run `. /scripts/git_sync.sh` to copy the generated files to the private repo branch for review.