1. The test server swagger should be in `{your repo}./node_modules/@microsoft.azure/autorest.testserver/swagger`. If there is not such directory in your repo, run `npm install`.

2. Script `scripts/testserver_codegen.sh` is used to regenerate test code for each checkin. To add new test case, you just need to add the name swagger file (exclude the file extension '.json' to this array in the script.

`files=( "head" "body-file" "report" "xms-error-responses" "body-integer")`

3. The generated file will be under a new directory `{your repo}/test/integration/generated`

4. cd to directory from #3 and create a xcode project using command
   
   swift build  

5. Remove all other targets in the xcode project created in step 4 and only keep 1 to build the package 

6. Add the new project to under AutorestSwiftTest

7. Add a new Test Case in AutorestSwiftTest, the naming convention is {Package name created}Test.swift



