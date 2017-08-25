Run the command `$GOPATH/bin/gos --bench` to open the server benchmark console.
 

## List of commands : 

- Benchmark a GoS method (func or template pipeline) : `m <method name> args...(Can use golang statements as well)`
- Benchmark a template : `t <template name> <json_of_interface(optional)>`
- Benchmark a server path (API | page) : `p </path/to/resource/without/hostname/> <json_of_request(optional)> <method_of_request(optional)>` 
- Benchmark a func in current main package : `f <func_name> args...(Use golang statements as well for [..args] )`


## Benchmark a Template
Within your Benchmark console, run `t <template_name>`. To benchmark with an interface declare a json of the interface field parameters you wish to pass. `t <template_name> {"Field" : "Value"}`

## Benchmark a path
Within your benchmark console, run `p <path>` to test it. `<path>` is the request path to the resource you wish to benchmark. For example to benchmark http://localhost:8080/path, the command would be `p /path`.

## Benchmark a method (template pipeline)

To benchmark a method declared within GoS named `Sample`, the console input would be `m Sample.` If your method requires a string input for example, the command would be `m Sample "string_arg"`. 
Any declared method has a local `func` with format `net_<method name>`. For example method `Sample` would be invoked in golang statement as `net_Sample()`
