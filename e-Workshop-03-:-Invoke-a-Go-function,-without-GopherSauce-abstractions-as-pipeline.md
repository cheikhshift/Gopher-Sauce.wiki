## e-Workshop 03 : Invoke a Go function, without GopherSauce abstractions as pipeline

### Overview
In this workshop you will learn how to write a function, without a Gopher Sauce abstraction and use it as a template pipeline.

### Checklist
+ Go +v1.7 with `$GOPATH` set.
+ GopherSauce ( to manage module). [Learn here](http://gophersauce.com/docs).
+ ~ 15 minutes time.

### Setup
1. To get started, open your terminal of choice, then run the following command (this is to go to the root of your $GOPATH):

		cd $GOPATH/src/
  
2. Run the next command to make two new directories, one will be used as a package, and the other, as a web server.

		mkdir gospkg && mkdir gostest

3.  Change the working directory to `gospkg` to begin developing the module.

### Start the project
1. Run the following command to setup a new project within the working directory :

		gos --make
2. Open the file `gos.gxml`, within your project's directory.


3.  Update the tag deploy from `<deploy>webapp</deploy>` to `<deploy>package</deploy>`.


4.   Update the tag package from `<package>if-package-is-library</package>` to `<package>gospkg</package>`, the new value set will be the name of the template pipeline used to load module.

### Create a module function
(With your `gospkg` directory as the working directory.)


1.  Within your working directory, add a new file named `gos.go`. 


2.  Add the following code to file `gos.go`. This will declare a struct method for generated type `PKG`. Type `PKG` will be used to export your function to your templates as a pipeline :

			package gospkg
	
			import "fmt"
			
			func (pkg PKG) Greet(name string) string {
				return fmt.Sprintf("Hi, %s", name)
			}

	1. Let's make sure to write a unit test for this function. Add a new file named `gos_test.go` to your project with the following content :

			package gospkg
	
			import "testing"
			import "fmt"
			
			func TestFetch(t *testing.T) {
			
				// name of test case
				name := "test"
			
				// Desired greeting
				greeting := fmt.Sprintf("Hi, %s", name)
			
				// load package to test function with
				pkg := PKG{}
			
				// invoke function as struct method,
				// pass expected parameter as separate
				// string
				result := pkg.Greet("test")
			
				if result != greeting {
					t.Errorf("Greeting was incorrect, got: %s, want: %s.", result, greeting)
				}
			}



### Export package
1. Run the following command to export your package. This will enable use of modules with other projects.

		gos --export

### Switch to web server.
1. Run the following command to switch to the web server project. We will use the module we just created with an active web page.

		cd ../gostest 

2. Create a new Gopher Sauce project with the following command :

		gos --make

### Import module to project.

1. Open the file `gos.gxml` within your project's directory, with your favorite code editor.
2. Import the module we just created with the following import tag, add it after your existing `</error>` tag. The path is relative to your `$GOPATH`

		<import src="gospkg/gos.gxml"/>


### Use function within module

1. Create a new file within your project's `web` directory. This file will be named `index.tmpl`.
2. Open file `web/index.tmpl` with your favorite text editor, and add the following line to import this new module.

		{{ $pkg := gospkg }}

3. Add the following line to `web/index.tmpl` to invoke the module function, and greet the user :

		{{ $pkg.Greet "Go User"}}



### Run and test
1. Run the following command to launch the server :
		
		gos --run

2. Open your favorite browser to [localhost:8080](http://localhost:8080) to view the result.

	 

	
