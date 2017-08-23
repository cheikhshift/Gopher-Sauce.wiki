## Build REST API endpoints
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

Here is a tutorial on building web pages with End points [Link](https://github.com/cheikhshift/gopher-sauce-mvc)