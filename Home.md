Steps for initial installation
------------------------------
--> Open GitHub and create a new repository and complete documentation work in the wiki of the repository

  ![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/d3b92899-c5c2-4151-b38e-5015a02426a2)

--> Install VS Code (IDE)
   -- Install an extension named Go 

  ![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/6bfb74ac-247e-481c-ae3a-87b44e069d49) 

--> Install GoLang (Runtime extension) from the url: https://go.dev/dl/

--> Install Postman application (to test the rest API) from the url: 
  https://www.postman.com/downloads/
 -- Sign in with the personal account 

 
![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/2daa2920-865d-4d52-9164-6c786e956098)

--> Install Docker for desktop from the url: https://www.docker.com/products/docker-desktop/
   -- Sign in with Docker using the personal account (in docker hub)


Hello world program in Go
-------------------------
--> Refer https://go.dev/doc/tutorial/ & https://gobyexample.com/ for new learnings

--> In VS code create a new folder and a file name with an extension .go (here hello.go)



     ``package main

      import "fmt"

      func main() {

      fmt.Println("Hello, World!")

      }``

--> Run the above program using the following command -- go run hello.go (file name) in the terminal
  
![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/bd6794d9-5bba-4e2c-b91f-1e8fde21d18e)

--> Build the code using the following command  //where a file is created with .exe extension

   -- go build hello.go 

   -- .\hello.exe    // if there is a change in the program we have to rebuild the code again

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/6b64256f-b312-4bd3-ab7a-6aabc8761d75)


 

--> hello.go can be pushed into github instead of .exe because if we need to do some changes then it can be done 

-- .gitignore can be used to stop .exe (or any not required) files to get pushed into the GitHub

--> **External package import commands**
 
    ` package main

     import "fmt"
      
     import "rsc.io/quote"
   
     func main() {

     fmt.Println(quote.Go())
 
     }`
   

-- Error in the terminal : **"could not import rsc.io/quote (cannot find package)"**


-- Commands to rectify the error

    ``go mod init hello

      go mod tidy

      go run hello.go``
         
-->

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/6d2c9e3d-4814-48af-9f50-78f142df5248)

-->

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/0a43f230-5cea-4378-b07a-f75120e2e196)
 
-->

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/2a8e8855-9d53-432f-96fd-5056f9e57761)

-->

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/342acdba-f112-4bb5-905f-4ed9d01af8e4)


**Creating a New module in Go**
---------------------------

--> Create a new package or new module using mkdir command (here greetings) and redirect the directory using cd command

--> Create a new file named as greetings.go


    `` package greetings

      import "fmt"

      // Hello returns a greeting for the named person.

      func Hello(name string) string { //return type is string

      // Return a greeting that embeds the name in a message.

      message := fmt.Sprintf("Hi, %v. Welcome!", name)  
   
      // := is used to assign values of any data type

      return message //message is variable name and is in local scope 

      }
   

**Commands:**

     `` `go mod init example.com/greetings```



--> func main is not there so this code wouldn't run // in go Lang it is needed


--> To resolve this we have to call the code from another module

   
**To call code from another module**   
 
                           
-->  Go lang has Slices data structures // in python like list

        
--> Create a new folder (here hello) -- a new directory


--> **In hello.go**


 `` ``package main``

     import (

     "fmt"

     "example.com/greetings"

      )

      func main() {

      // Get a greeting message and print it.
 
      message := greetings.Hello("Gladys")
 
      fmt.Println(message)

      }
`


--> ** Reflection of code in go.mod inside hello folder**


    ``module example.com/hello

      go 1.22.1
 
      replace example.com/greetings => ../greetings

      require example.com/greetings v0.0.0-00010101000000-000000000000``



--> **Commands used:**

     ``cd hello

      go mod init example.com/

      go mod edit -replace example.com/greetings=../greetings

      go mod tidy

      go run hello.go 



-->

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/765c860b-de68-4390-a822-a4945f4f8779)

-->

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/9d2f8502-17b9-4104-88a0-7d947e7da15f)


-->

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/d3f59f73-7943-4bb1-9a4f-967f4248af63)


API end points and HTTP server
-----------------------------------
--> Create a folder (here http-server)

**Commands:**

       ``cd http-server
       go mod init hellogohttp/m/v2``


**main.go -- > under http-server folder)**

       package main

       import (

       "fmt"

       "log"

       "net/http")

       func main() {

       http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) { 
        
       // w - response writer 
        
       // r - response request
       
       fmt.Fprintf(w, "Hello, World!") 
       
       // w -- write as helloworld (hello is written as helloworld)

       })

       fmt.Printf("Server running (port=8080), 

       route:http://localhost:8080/helloworld\n")
  
       if err := http.ListenAndServe(":8080", nil); err != nil { 
 
       //listenandserve is to tell to start with 
        
       //  this port number
		
       log.Fatal(err)  // fatal is a kind of error

	 }

        }
   


![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/6b6d0e08-69c3-4c5f-ae89-ed39478fd08b)      

-->  
     ````go run .\main.go``

       Server running (port=8080), route: http://localhost:8080/helloworld``

  
-- When we use http://localhost:8080/helloworld the **o/p** is 404 page not found error  
     
![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/bfcb996a-bb58-4345-81f8-7ffa42acb7eb)
 
-- When we use http://localhost:8080/hello the **o/p** is displayed

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/d4e2b2bb-1720-4515-90b3-366c639ce4cd)

--> Launching the localhost port in the postman in get method
 
![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/11688147-1ea7-4e57-8a20-0c0f6ac80565)


![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/e766fadb-2735-47ee-b975-dbd161aa5a49)

--> A function is used to try it in different ways and launching the same both on Localhost as well as on postman:

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/873650f7-9c6c-4c92-abc0-a2457bd5d28d)



![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/27763b23-5765-4f64-81ef-e92782f22b74)



![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/424149ef-1e90-4584-b342-dfd71997ba1c)



![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/ab05cac0-75e2-46e4-b58c-5bd43bf0a252)



![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/181ea9b3-891d-4206-8318-eb28b45298d0)



![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/c24d7955-63ec-422d-881e-d3b8ab28cf52)




![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/838ae201-6812-44fa-98cc-e3a4baae4481)



![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/388984cf-0e16-4b2f-98b0-99e0c6fc9757)

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/6a1ac9c7-7250-4b07-b7df-aea25ecf9b82)

--> Docker Desktop which was installed earlier is used now to push the images and containerize the same.
--> This is useaully done by creating two new files - Docker (here Docker and Docker-old.
-->** Commands **
    `docker login
    
     docker tag 7376212it150-multistage student/7376212it150 //here the number must be in small letters and this is the folder name while writing it here need not required to change the folder name itself, simply changing here is enough.

     docker push student/7376212it150

`

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/33c854a3-3236-4877-b41d-4cbdc4a04b3f)





![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/a9b5ea76-0971-40d1-9c81-1faf9aee9abd)
![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/db827827-4c72-4120-ab65-a7f4c74cd357)


![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/ca294a58-5096-4aa9-9100-e7ec1ad77b4d)


![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/65657aa4-541f-4e1e-8295-97018e589b26)


![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/54da1810-53ab-44eb-a707-36341378d50a)

--> Reflection in the DockerHub where we can see the repository being pushed inside:

![image](https://github.com/Harshinis4041/7376212IT150/assets/158650670/ed47b851-1a64-4ac0-9a72-bd82db6d3a00)



