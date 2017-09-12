# XML Tags

## Index
- [Tags](#tags)
	1. [Deploy](#deploy)
	2. [Web](#web-tag)
	3. [Tmpl](#tmpl-tag)
	2. [Port](#port)
	3. [Output](#output)
	4. [Key](#key)
	5. [Init](#init)
	6. [Main](#main)
	7. [Var](#var)
	8. [Header](#header)
		1. [Structs](#struct)
		2. [Objects](#objects)
	9. [Methods](#methods)
10. [Timers](#timers)
11. [Templates](#templates)
12. [API Generation](#api-generation)
13.  [Imports](#imports)
- [XML Schema](#xml-schema)

### Tags
Throughout this page `GoS` refers to Gopher Sauce.
This section covers documentation of GoS XML template tags. Unless specified these tags are at the root of your `<gos/>` tag.

## Deploy
Deploy specifies the manner that GoS should compile your application. Use `webapp` to have GoS generate a webserver for you. To export this package to an app use `package` instead of `webapp`. This tag should always be within the root of the `<gos/>` tag.

### Available Deploy types

 - webapp : Will add Go's default Http Listener to your package's `main()` function.
 - package : Make your package's template's and web resources exportable. 

*This tag is required

	<gos>
		...
		<deploy>webapp</deploy>
		...
	</gos>

## Web tag
Specifies the name of the folder that contains your web resources within your GoS exportable package. The folder path is relative to your current working directory.

	<gos>
		...
		<web>foldername</web>
		...
	</gos>

## Tmpl tag
Specifies the name of the folder containing your template files within your GoS exportable package. The folder path is relative to your current working directory.

	<gos>
		...
		<tmpl>foldername</tmpl>
		...
	</gos>


## Package 
This is only applicable to applications of type `package`. It specifies the web and template folder prefix for your exportable GoS package.

	<gos>
		...
		<package>packageName</package>
		...
	</gos>

## Port
(if applicable) Specifies the port your application should listen on. 

	<gos>
		...
		<port>8080</port>
		...
	</gos>
## Output
The name of the file that GoS will save.
*This tag is required
	
	<gos>
		...
		<output>server_out.go</output>
		...
	</gos>
## Key

(if applicable) used as cookie store key within your web app.

	<gos>
		...
		<key>my-key-braah</key>
		...
	</gos>
## Init
GoS will wrap the data within this tag into the usual Go `init()` function
For example :
		
		<gos>
			...
			<init> 
				fmt.Println("Logging from init function")	
			</init>
			...
		</gos>
Will translate into

	func init(){
		fmt.Println("Logging from init function")
	}

## Main
GoS will wrap the data within this tag into the go `main()` function.
For example : 

		<gos>
			...
			<main> 
				fmt.Println("Logging from main function")	
			</main>
			...
		</gos>
Will translate into

	func main(){
		...
		fmt.Println("Logging from Main function")
		...
	}


## Variables
To declare public variables that are accessible to your program use the `var` tag. Use the type parameter to specify the variable type. Use the `*` qualifier as appropriate.
For example 

		<var type="string">FreeServer</var>
Will become (within your Go program)

		var FreeServer string 
## Header

### Structs
The `<struct/>` tag will declare a new Go interface within within your generated Go src.
#### Attributes
- name - The name of this structure
- Innerxml - Struct field declarations.

The example below declares a Go struct named DemoGos with a sub structure called DemoChild. The struct DemoGos has attributes SomeAttr and Child. 


Whenever this interface is initialized within a template (`{{ $var := Struct_name }}`), these variables are accessible as that object's properties.

	<gos>
		...
		<header>
			<struct name="DemoChild">
				SomeOtherAttr string
			</struct>
			<struct name="DemoGos">
				SomeAttr string
				Child *DemoChild
			</struct>
		</header>
		...
	</gos>
### Objects
The `<object/>` tag declares a GoS object. It needs a struct name to have a field map, which is used whenever this object is initialized within a template. Please keep in mind that the struct specified for this object must be returned all the time if the object is not a `reader`.
#### Attributes
	struct - the name of a struct available to the application
	name - name of object
The example below will declare an object called `myDemoObject`. The inner content of this tag is where object methods are declared. (remember to jumpline after each declaration!!!) 
These functions also need to be declared within your GoS application xml template or another imported xml template.
 

	<gos>
		...
		<header>
		<object struct="DemoGos" name="myDemoObject">
			Hackfmt(save string)
			WhatsMyAttr(save string,end string) string
			WhatsMyAttrLength() string
		</object>
		</header>
		...
	</gos>
By declaring an object :
 - GoS will create a Go lang `type` with the object's name linked to its respective struct
 - GoS will create a local and template accessible method to initialize this object. Local method :  `net_myDemoObject(args ...interface{}) (d DemoGos)`. Template method : {{$emptyObject :=  myDemoObject}}.

-  Invoking object with static parameters : `{{$object := myDemoObject /{`\`SomeAttr\`:\`ValueIn\`}/ }}`. To pass initialization variables we can use a static json escape holders `/{` and `}/`. To initialize your variable with other objects create a method that returns this object by using the desired input initialization objects to use.

- Each function specified within this tag, will be generated to accept this object as a mutable parameter within templates as well as your application's local scope. Local function generated :
 `	func (object DemoGos) Hackfmt(save string) `
 You can access this function via templates by invoking these calls within any template in this application : `{{$object | Hackfmt "data"}}` or `{{$error := $object | Hackfmt "data" }}`. 

*If an Object and a template share a struct you can initialize the template and compile it to html with this call `{{b<template name> $object}}`


## Methods
Sorry for the confusion, Methods translate into usual go functions (`func`). 
This section covers how to create functions for your applications. These functions, known as Methods within GoS are linked for use with your templates and objects.

### Attributes

	name - Specifies the name of the function. Please keep in mind that usage of this function outside of templates requires the `net_` added to name because GoS appends that prefix to avoid any method redeclaration. If you desire to write methods for strict usage outside of template files we recommend writing a normal Go package and importing it with the `<import/>` tag or creating another Go file within your project directory.
	
	return - The return type of the function. Ie: string,bool or a custom struct `DemoGos` 
	var - This is a comma delimited string of the variables you wish this function to have. Say we need a function that has two parameters `param1 string, param2 string` it will be declared `param1,param2`. Before using the variable make sure its type is defined within the method. For example to log `param1` the call would be `fmt.Println(param1.(string))`
	
	autoface - GoS has the capability of taking methods declared within objects and look for the corresponding method name, and create a Go function to mutate the corresponding object with the matching method. This feature is enabled by default to disable it for a method and have it not converted as a method to mutate an object set the attribute to false.
	limit - This is a comma delimited string to specify the object types this function will work with, if linked. For example to limit a function to DemoGos and myDemoObject this attribute will be set to `DemoGos,myDemoObject` 
	object - If this method is linked to an object this specifies the local name of the object within the function. By default it is `object`
	**InnerXml - This contains your method declarations. GoS will wrap up the inner xml data with your method attributes to create a Go func

In the example below, one method will be created, the corresponding method will then be added as an object method as well.  Since input variables are declared within the object, we do not need to add the `var` attribute to our method declaration. 

		<gos>
			...
			<header>
			<object struct="DemoGos" name="myDemoObject">
				Hackfmt(save string)
			</object>
			</header>
			...
			<methods>
				<method name="Hackfmt">
				fmt.Println(save + " -> " + object.SomeAttr) 
				</method>
			</methods>
			...
		</gos>
		... Output by GoS :
		//Generated GoLang function
		func (object DemoGos) Hackfmt(save string)  
		//Generated template method for object
		func  net_Hackfmt(save string,object DemoGos) string 

Once a method is used within an interface it will not be generated again and can only be invoked with the linked object type.  The snipped below will use declared function `Hackfmt` within a template. The `net_` prefix is not needed within templates.
	
	{{$object := myDemoObject}}
	{{$object | Hackfmt "saveString" }}
	<!-- Another way to call it -->
	{{Hackfmt "saveString" $object }}

The method can also be used outside of templates with the snipped below :
	
	object := DemoGos{}
	object.Hackfmt("saveString")	

Another test case is declaring a method that is not used with any objects and is still accessible within templates and function calls outside of it as well. The variables set in the var tag need their type declared during use. The example below we will declare a function that sends emails and returns a `bool`.		

		<gos>
			...
				<methods>
					<method name="sendEmail" var="to,from" return="bool">
					    go fmt.Println("Send Email -> " + to.(string) + " ->" + from.(string))
						return true
				</method>
				...
			</methods>
			...
		</gos>
		... Output by GoS :  
		//Generated template method
		func net_sendEmail(args ...interface{}) bool

Now we will create a template class that will output a Bootstrap alert if an email is sent and an error if not. 
Note the usage of the Pipe call although "from" is not an object and send email is not an object method.

	{{ if "from" | sendEmail "to" }}
			    {{Bootstrap_alert /{`Strong`:`Success`,`Type`:`success`, `Text` : `Email Sent`}/ }}
	{{else}}
		       {{Bootstrap_alert /{`Strong`:`Error`,`Type`:`danger`, `Text` : `Please Login`}/ }}
	{{end}}
	
Do not let the `|` scare you (known as pipe),  in our case the function parameter `"from"` becomes the last parameter of the function call and ones following the method name the first parameters, ordered in the way they are inputted. hence : `LastParam | functionName param1 param2... `.
Another way to invoke your function is  :
	
		{{if sendEmail "to" "from" }}
			  {{Bootstrap_alert /{`Strong`:`Success`,`Type`:`success`, `Text` : `Email Sent`}/ }}
		{{end}}


That Easy!!!!!!

## Timers
This section covers how to create methods that are called after every certain unit of time intervals. GoS uses the `<timer/>` tag to generate timer execution block with the target method specified. Please keep in mind that timers do not work within GoS mobile exports.


### Attributes
	
	name - The name of the timer. Variable only accessible within `main()` function call
	InnerXML - Go lang statements ran after each interval.  
	interval - The number multiplied by the Go lang `time` units to determine the intervals of execution
	unit - This is the Go lang time unit constant used to determine how often your timer will execute


	<gos>
		...
		<timers>
		<timer interval="60" unit="Second" name="PublicName">
			code := Go
		</timer>
	</timers>
		...
	</gos>
	Generated output :
	...
	main(){
	...
	PublicName := time.NewTicker(time.Second *  60)
					    go func() {
					        for _ = range PublicName.C {
					          code := Go
					        }
					    }()
	...
	}

## Templates
This section covers how to declare templates outside of your web root. This allows you to create template files that are not served within your server. This allows for the creation of template classes, that for example send emails and returns a success alert as feedback in the form of HTML. 
This allows for easy html template view generation, and binary compilation of file to ensure security of code and file  invisibility. 

### Attributes
	
	name - This is the name of the template within your application. You can load a template by simply calling `{{<template name>}}`
	
	tmpl - This specifies the path to the template file with the declared template root in mind. For example if our file was in `$GOPATH/PACKAGENAME/tmpl/file.tmpl` the tmpl attribute will be `file` because GoS will append the needed suffix to find and compile the template file. 
	
	struct - This specifies a declared `struct` to be used as the template's parameter map. 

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
		{{ $struct | dbOperation "queryvalue"  }}
		{{bBootstrap_alert $struct}}
		

## API Generation
This section covers how to create http request hooks within your GoS application. If a request's method and path match a declared endpoint, the declared Go lang statements will be ran.

### Attributes

	path - the path to the api hook within your server
	InnerXML - Go lang statements ran on endpoint execution
	type - This specifies the request method ie: POST,GET,PUT,DELETE, star (to create a new http.handler)

The example below will declare a method and api end point within the GoS configuration called login. The tag defined will create a rest call : `POST /index/api`

	<gos>
		...
			<methods>	
			...
		</methods>
		...
		<endpoints>
			   <end path="/index/api" type="POST" >
			   		//login function
					response = mResponse(Button{Color:"#fff"})
					fmt.Println("Login!! -> " + session.Values["username"].(string))
			   </end>
		</endpoints>
		...
	</gos>
	This condition will be added as a check prior to the server attempting to find a file matching the request path within the web root : 
	
	if  r.URL.Path == "/index/api" && r.Method == strings.ToUpper("POST") {
		response = mResponse(Button{Color:"#fff"})
		fmt.Println("Login!! -> " + session.Values["username"].(string))
	}
	

Here are the variables that are available to your api Go code block :

	response - String response of api.
	session - Current Gorilla session of the request (if applicable). Use the session.Values dictionary to access and save data.
	Handy functions :
	mResponse - will convert any Go lang interface into a JSON string for output. The example below converts Button into a JSON string for output.
	r - http.Request
	w - http.ResponseWriter
	
	

	
## Imports
Imports allow you to import other Go lang packages for use within your GoS XML template. It also allows you to import other GoS xml tags by specifying an XML file relative to `$GOPATH/src`. This will include :  
- structs
- objects 
- methods
- timers
- templates
- api endpoints. 
- web resources

This tag belongs only in the root of the `<gos/>` tag
Example import :
		
		<import src="mongo.gxml"/>
		<!-- Importing Golang Packages -->
		<import src= "gopkg.in/mgo.v2"/>
		<import src="gopkg.in/mgo.v2/bson"/>


The example below will download the package using the `go get` command during the generation of your application if the package is missing.

	<import src= "gopkg.in/mgo.v2" />


### XML Schema

		<xs:schema attributeFormDefault="unqualified" elementFormDefault="qualified" xmlns:xs="http://www.w3.org/2001/XMLSchema">
	  <xs:element name="gos">
	    <xs:complexType>
	      <xs:sequence>
	        <xs:element type="xs:string" name="deploy">
	          <xs:annotation>
	            <xs:documentation>Stating the deployment type GoS should compile  Curent valid types are webapp,package and bind</xs:documentation>
	          </xs:annotation>
	        </xs:element>
	        <xs:element type="xs:short" name="port"/>
	        <xs:element type="xs:string" name="package"/>
	        <xs:element type="xs:string" name="not_found"/>
	        <xs:element type="xs:string" name="error"/>
	        <xs:element name="import">
	          <xs:annotation>
	            <xs:documentation>Using &lt;import/> within the &lt;go/> tag is similar to using the import call within a .go file  To be less dramatic, GoS will skip packages that it has already imported</xs:documentation>
	          </xs:annotation>
	          <xs:complexType>
	            <xs:simpleContent>
	              <xs:extension base="xs:string">
	                <xs:attribute type="xs:string" name="src"/>
	              </xs:extension>
	            </xs:simpleContent>
	          </xs:complexType>
	        </xs:element>
	        <xs:element type="xs:string" name="output">
	          <xs:annotation>
	            <xs:documentation>Go File output name</xs:documentation>
	          </xs:annotation>
	        </xs:element>
	        <xs:element type="xs:string" name="web">
	          <xs:annotation>
	            <xs:documentation>exported session fields available to Session</xs:documentation>
	          </xs:annotation>
	        </xs:element>
	        <xs:element type="xs:string" name="tmpl"/>
	        <xs:element type="xs:string" name="key"/>
	        <xs:element name="header">
	          <xs:annotation>
	            <xs:documentation>Declare global variables  Contains interfaces and structs
		 that will be used by the GoS application</xs:documentation>
	          </xs:annotation>
	          <xs:complexType>
	            <xs:sequence>
	              <xs:element name="struct">
	                <xs:annotation>
	                  <xs:documentation>remember to Jumpline when stating methods or different struct attributes, it is vital for our parser \n trick</xs:documentation>
	                </xs:annotation>
	                <xs:complexType>
	                  <xs:simpleContent>
	                    <xs:extension base="xs:string">
	                      <xs:attribute type="xs:string" name="name"/>
	                    </xs:extension>
	                  </xs:simpleContent>
	                </xs:complexType>
	              </xs:element>
	              <xs:element name="object">
	                <xs:complexType>
	                  <xs:simpleContent>
	                    <xs:extension base="xs:string">
	                      <xs:attribute type="xs:string" name="name"/>
	                      <xs:attribute type="xs:string" name="struct"/>
	                    </xs:extension>
	                  </xs:simpleContent>
	                </xs:complexType>
	              </xs:element>
	            </xs:sequence>
	          </xs:complexType>
	        </xs:element>
	        <xs:element name="methods">
	          <xs:complexType>
	            <xs:sequence>
	              <xs:element name="method">
	                <xs:annotation>
	                  <xs:documentation>Vars are defined as usual except within the var attribute for example :   If there is a basic go function : func hackfmt(data string, data2 string)  the attribute names would be called as such var="data string,data2 string"  Similar to a go function decleration  if a method matches the criteria for an  interface it will be used as an interface method  To prevent that use the autoface attribute and set it to "false" By default it is true  Use the keep-local="true" attribute to limit a method within a Go file  Sometimes your method will return data   And to do so we will need to add a return var list by using the return attribute   Sometimes the autointerface will reuse the wrong the function, or your interface methods need a bit more distinction  Vis a  vis which object types are used in generating these mutating methods Use the limit attribute to narrow down the applicable structs for this method  Use the object attribute to determine the name of the local variable name to be mutated within the function. By default GoS will assume object is the variable name</xs:documentation>
	                </xs:annotation>
	                <xs:complexType>
	                  <xs:simpleContent>
	                    <xs:extension base="xs:string">
	                      <xs:attribute type="xs:string" name="name"/>
	                      <xs:attribute type="xs:string" name="var"/>
	                      <xs:attribute type="xs:string" name="return"/>
	                    </xs:extension>
	                  </xs:simpleContent>
	                </xs:complexType>
	              </xs:element>
	            </xs:sequence>
	          </xs:complexType>
	        </xs:element>
	        <xs:element name="templates">
	          <xs:complexType>
	            <xs:sequence>
	              <xs:element name="template">
	                <xs:annotation>
	                  <xs:documentation>Template libraries are useful for expediting page creation and reuse common website elements within this GoS application  Templates are nested and customized with the template function instead of using the normal {{template "Name"}} call you can now use {{Button /{"Color":"#fff"}/ }}
	 		{{Modal &amp;amp;{Color:"#fff"}&amp;amp; }}   *Notice that special braces are used to initialize the parameters of the struct '&amp;amp;{' and '}&amp;amp;'  &lt;template name="Bootstrap_alert" tmpl="bootstrap/alert" struct="Bootstrap_alert" /></xs:documentation>
	                </xs:annotation>
	                <xs:complexType>
	                  <xs:simpleContent>
	                    <xs:extension base="xs:string">
	                      <xs:attribute type="xs:string" name="name"/>
	                      <xs:attribute type="xs:string" name="tmpl"/>
	                      <xs:attribute type="xs:string" name="struct"/>
	                    </xs:extension>
	                  </xs:simpleContent>
	                </xs:complexType>
	              </xs:element>
	            </xs:sequence>
	          </xs:complexType>
	        </xs:element>
	        <xs:element name="endpoints">
	          <xs:annotation>
	            <xs:documentation>Depending on your build type the usage of this tag will vary.  For WebServers it will override any request for a given path and run the specified method. No vars or return types are needed for   methods linked to an API call, please keep in mind that you may use w for http.ResponseWriter and r for http.Request . Additional available function variables is params and session. If a function is api listed it will not be used anywhere else. &lt;end /> is the endpoint tag and has the variables path,method,  Happy trails!!!  &lt;end path="/index/api"  type="POST" >
	      	varr := "data"
	      	fmt.Println(varr)
	      	//response is the string variable sent -> mResponse()
	      	response = varr
	      &lt;/end></xs:documentation>
	          </xs:annotation>
	          <xs:complexType>
	            <xs:sequence>
	              <xs:element name="end">
	                <xs:complexType>
	                  <xs:simpleContent>
	                    <xs:extension base="xs:string">
	                      <xs:attribute type="xs:string" name="path"/>
	                      <xs:attribute type="xs:string" name="type"/>
	                    </xs:extension>
	                  </xs:simpleContent>
	                </xs:complexType>
	              </xs:element>
	            </xs:sequence>
	          </xs:complexType>
	        </xs:element>
	        <xs:element name="timers">
	          <xs:complexType>
	            <xs:sequence>
	              <xs:element name="timer">
	                <xs:complexType>
	                  <xs:simpleContent>
	                    <xs:extension base="xs:string">
	                      <xs:attribute type="xs:string" name="interval"/>
	                      <xs:attribute type="xs:string" name="unit"/>
	                      <xs:attribute type="xs:string" name="name"/>
	                    </xs:extension>
	                  </xs:simpleContent>
	                </xs:complexType>
	              </xs:element>
	            </xs:sequence>
	          </xs:complexType>
	        </xs:element>
	      </xs:sequence>
	    </xs:complexType>
	  </xs:element>
	</xs:schema>