1. The test server swagger should be in `{your repo}./node_modules/@microsoft.azure/autorest.testserver/swagger`. If there is no such directory in your repo, run `npm install`.

2. Script `scripts/testserver_codegen.py` is used to regenerate test code for each check-in. To add a new test case, you just need to add the name swagger file (exclude the file extension '.json' to this array in the script.

    `files=( "head" "body-file" "report" "xms-error-responses" "body-integer")`

3. The generated files will be under a new directory `{your repo}/test/integration/generated`

4. Drag the folder contains the Package.swift of the generated code to the XCode workspace under AutorestSwiftTest to create dependency.

6. Open the `Package.swift` file for AutorestSwift and add a line to `dependencies` for the new test case. It will look like:

    `.package(name: "AutoRestHeadTest", path: "./test/integration/generated/head/"),`

7. Go to the Build Phases tab of the AutorestSwiftTest target and add the new test target to the Dependencies section.

8. Add a new test case in AutorestSwiftTest. The naming convention is {Package name created}Test.swift. Add your test logic to the new test case.