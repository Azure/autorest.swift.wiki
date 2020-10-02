1. The test server swagger should be in `{your repo}./node_modules/@microsoft.azure/autorest.testserver/swagger`. If there is no such directory in your repo, run `npm install`.

2. Script `scripts/testserver_codegen.sh` is used to regenerate test code for each check-in. To add a new test case, you just need to add the name swagger file (exclude the file extension '.json' to this array in the script.

    `files=( "head" "body-file" "report" "xms-error-responses" "body-integer")`

3. The generated files will be under a new directory `{your repo}/test/integration/generated`

4. cd to directory from #3 and create a XCode project using command:
   
    `swift package generate-xcodeproj`

5. Keep 1 target to build the package (the one that corresponds to the simple package name) and remove all other targets in the XCode project created in step 4.

6. Add the xcodeproj under AutorestSwiftTest.

7. Open the `Package.swift` file for AutorestSwift and add a line to `dependencies` for the new test case. It will look like:

    `.package(name: "AutoRestHeadTest", path: "./test/integration/generated/head/"),`

8. Go to the Build Phases tab of the AutorestSwiftTest target and add the new test target to the Dependencies section.

9. Add a new test case in AutorestSwiftTest. The naming convention is {Package name created}Test.swift. Add your test logic to the new test case.

When compile AutorestSwiftTest project and you get 'AzureCore module doesn't exist' error, Go to 'Azure Core' schema and compile 'AzureCore' and then go back to AutoRestSwift and build for test.