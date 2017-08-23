# Active pages
This page covers the creation of dynamic web pages.

## Create a page

To add a new page, create a new `page_name.tmpl` file within your GoS project web root. If you used make, your web root folder would be `web`.  To access your page visit `hostname/page_name`.

Here is a tutorial on sending emails with active pages [Link](https://github.com/cheikhshift/gopher-sauce-methods).

## Template interface

# Gos page
This section covers the variables accessible to a template page in your GoS project's web root.

More information on [sessions.Session](http://www.gorillatoolkit.org/pkg/sessions)

The Go lang interface for a page in your web root : 

		 type Page struct {
					    R *http.Request
					    Session *sessions.Session // aka map[string]interface{}
			}

These variables are accessible to template web pages within your project's web root. For templates in your template class folder, GoS will use the explicitly defined (`<struct>`)interface for that template. If no interface is set, `NoStruct{}` will be used.

### More information
Here is more information about Go lang's template engine [Link](https://golang.org/pkg/text/template/#hdr-Actions).

Here is a guide to managing data with templates [Link](https://github.com/cheikhshift/gopher-sauce-database). 

### GoS exclusive template methods

