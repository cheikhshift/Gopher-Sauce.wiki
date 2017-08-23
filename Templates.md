# Templates
This section covers how to declare templates outside of your web root. This allows you to create template files that are not served within your server. This allows for the creation of template classes, that for example send emails and returns a success alert as feedback in the form of HTML. 
This allows for easy html template view generation, and binary compilation of file to ensure security of code and file  invisibility. 

### Attributes
	
	name - This is the name of the template within your application. You can load a template by simply calling `{{<template name>}}`
	
	tmpl - This specifies the path to the template file with the declared template root in mind. For example if our file was in `$GOPATH/PACKAGENAME/tmpl/file.tmpl` the tmpl attribute will be `file` because GoS will append the needed suffix to find and compile the template file. 
	
	struct - This specifies a declared `struct` to be used as the template's interface. 

In the example below, a struct will be declared for an alert. The example will initialize the template in three ways: by initializing the struct and then building it, initializing it with static Json parameters and without any parameters at all. Remember within any template file in your project you may load the template by typing its `name` attribute. 

The examples below will declare a struct and use that struct's parameters within the template. It is possible to build a template from static JSON init and even via object initialization, mutating and then compiling it to `HTML code` 

The example is using a template file with path 	`bootstrap/alert`.
*Due to the canonical nature of GoS asset to binary tools, file paths must be in lower case.

Server.gxml
	
	<gos>
		...
		<header>
			<struct name="Bootstrap_alert">
					Strong string
					Text string
					Type string
			</struct> 
			...
		</header>
		...
		<templates>
			...
			 <template name="Bootstrap_alert" tmpl="bootstrap/alert" struct="Bootstrap_alert" /> 
		</templates>
	</gos>

tmpl/bootstrap/alert.tmpl :

		
	 <div class="alert alert-{{.Type}} alert-dismissible fade in" role="alert">
	<strong>{{.Strong}}</strong> <p>{{.Text}}</p>
	</div>

Now to use the template within other templates there are three ways of doing this. (With the example above in mind)
				
		<!-- No parameters -->
		{{Bootstrap_alert}}
		<!-- Static JSON -->
		{{Boostrap_alert /{`Type`:`danger`,`Strong`: `Strong`,`Text` :`Test`  }/ }}
		<!--Struct object Init, Static Json parameters can be supplied as well!! Add  `c` to your template name to initialize its struct; And add `b`(b<template name> $var) to your template name to output the html -->
		{{ $struct := cBootstrap_alert }}
                <!-- following tag should return a valid interface vis-a-vis your template -->
		{{ $struct | dbOperation "queryvalue"  }}
		{{bBootstrap_alert $struct}}
		