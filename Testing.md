Run the command `$GOPATH/bin/gos --test` to open the server test console.
 

## List of commands : 

- Test a GoS method (func) : `m <method name> args...(Can use golang statements as well)`
- Test a template : `t <template name> <json_of_interface(optional)>`
- Test a server path (API | page) : `p </path/to/resource/without/hostname/> <json_of_request(optional)> <method_of_request(optional)>` 
- Test a func in current main package : `f <func_name> args...(Use golang statements as well)`


## Debug a Template
Within your test console, run `t <template_name>`. To test with an interface declare a json of the interface field parameters you wish to pass. `t <template_name> {"Field" : "Value"}`

## Debug a path
Within your test console, run `p <path>` to test it. `<path>` is the request path to the resource you wish to test. For example to test http://localhost:8080/path, the command would be `p /path`.

## Debug a method

To test a method declared within GoS named `Sample`, the console input would be `m Sample.` If your method requires a string input for example, the command would be `m Sample "string_arg"`.
