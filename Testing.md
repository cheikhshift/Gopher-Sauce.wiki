Run the command `$GOPATH/bin/gos --test` to open the server test console.
 

## List of commands : 
Test a GoS method (func) : m <method name> args...(Can use golang statements as well)
Test a template : t <template name> <json_of_interface(optional)>
Test a server path (API | page) : p </path/to/resource/without/hostname/> <json_of_request(optional)> <method_of_request(optional)> 
Test a func in current main package : f <func name> args...(Use golang statements as well)

## Example

To test a method declared within GoS named `Sample`, the console input would be `m Sample.`
