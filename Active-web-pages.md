# Active pages
This page covers the creation of dynamic web pages.

## Create a page

To add a new page, create a new `page_name.tmpl` file within your GoS project web root. If you used the CLI argument `--make`, your web root folder would be `web`.  To access your page visit `hostname/page_name`.

Here is a tutorial on sending emails with active pages [Link](https://github.com/cheikhshift/gopher-sauce-methods).

## Template interface

This section covers the variables accessible to a template page in your GoS project's web root.

More information on [sessions.Session](http://www.gorillatoolkit.org/pkg/sessions)

The Go lang interface for a page in your web root : 

		 type Page struct {
					    R *http.Request
					    Session *sessions.Session // aka map[string]interface{}
			}

These variables are accessible to template web pages within your project's web root. Field `R` would be accessed with syntax `{{ .R }}`. For templates in your template (`tmpl`) folder, GoS will use the explicitly defined (`<struct>`)interface for that template. If no interface is set, `NoStruct{}` will be used, hence no fields available.

### More information

Here is more information about Go lang's template engine [Link](https://golang.org/pkg/text/template/#hdr-Actions).

Here is a guide to managing data with templates and updating interface fields [Link](https://github.com/cheikhshift/gopher-sauce-database). 

### GoS exclusive template methods

This section covers the list of functions available within all your templates compiled using GoS.
Please keep in mind that the .Session and .R variable are only available to template files within your server web root ( default is `web`).

 - js - will take its only input and add it as the src attribute of the html `<script/>` tag `<script src="var"></script>`
	 - Usage : `{{js  "dist/js/bootstrap.js"}}`
 - css - Will take its only input and add it as the href attribute of the html  `<link/>` tag.
	 - Usage : `{{css "dist/css/bootstrap.css" }} `
 - sd - Will delete the current page session
	 - Usage : `{{.Session | sd }}` 
 - sr - Will remove a specified session key
	 - Usage : `{{.Session | sr "KeyName" }}` 
 - sc - Will check to see if a session key exists
	 - Usage : `{{.Session | sc "KeyName" }}`
 - ss - Will set a string value as a session variable.
	 - Usage : `{{.Session | ss "KeyName" "Variable" }}` 
 - sso - Will set a struct as a session variable. 
	 - Usage : This requires three steps to work.
		 -   Import `encoding/gob` with the import tag. Do not set the fetch attribute.
		 - Register the struct types within your `<init/>` tag of your GoS project root. 
					 
					 init(){ 
					 ...
					 gob.Register(&Object{})
					 
		
		- Once the steps above are completed you can now set the linked object as session variables : `{{.Session | sso "KeyName" $object_with_Object_struct }}`
 - sgo - Will retrieve a a session stored object
	 - Usage : `{{$desiredObject =  .Session | sgo "keyName" }}` 
 - sg - Will retrieve a string stored as a session variable.
	 - Usage : `{{$string := .Session | sg "KeyName" }}` 
 - form - Will retrieve a request variable no matter how it is submitted.
	- Usage : `{{ $input = .R | form "Key" }}` .  `.R` is a page variable with type `http.Request` from the Go lang package `net/http`
 - eq - Will compare two variables and return a `bool` of value true if they are equal
	 - Usage : `{{if eq "Obj1" "Obj1" }} {{end}}` 
 - neq - Will compare two variables and return a `bool` of value true if they are not equal.
	 - Usage :  `{{if neq "Obj1" "Obj2" }} {{end}}` 
 - lte - Will see if the first number declared is less than or equal to than the second number declared, if this statement proves to be true it will return a `bool` with the value true.
	 - Usage : `{{if lte 5 10 }} {{end}}` 
 - lt - Will see if the first number declared is less than the second number declared, if this statement proves to be true it wil return a `bool` with value true.
	 - Usage  : `{{if lt 5  7 }} {{end}}`
 - gte - Will see if the first number declared is greater than or equal to the second number declared, if this statement proves to be true it will return a `bool` with value true
	 - Usage : `{{if gte 5 2}} {{end}}` 
 - gt -  Will see if the first number declared is greater than or equal to the second number declared, if this statement proves to be true it will return a `bool` with value true
	 - Usage : `{{if gt 5 2}} {{end}}` 