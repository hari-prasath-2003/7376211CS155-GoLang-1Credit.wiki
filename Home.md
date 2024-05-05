## BUILDING MICROSERVICES USING GO - DevOps Prerequisites

This guide outlines the software installation required for the one-credit course "BUILDING MICROSERVICES USING GO" which focuses on DevOps principles.

**Software Requirements:**

* **Visual Studio Code (VS Code):** A popular and lightweight code editor with excellent Go language support. Download and install the latest stable version from the official VS Code website: [VS Code download](https://code.visualstudio.com/download)
* **Docker Desktop:** Docker provides a platform for developers to create, deploy, and run applications in containers. Download and install Docker Desktop from the official Docker website: [Docker Desktop download](https://www.docker.com/products/docker-desktop/)
* **Postman:** A powerful tool for building, testing, and documenting APIs. Download and install the free version of Postman from their website: [Postman download](https://www.postman.com/downloads/)
* **Go Programming Language:** Go, or Golang, is the primary language used in this course for building microservices. Download and install the appropriate version of Go for your operating system from the official Go website: [Golang download](https://go.dev/doc/install)

**Installation Notes:**

* Each installation process is straightforward and provides clear instructions. 
* Ensure you follow the official documentation for each software to guarantee a successful installation.
*  **Optional:** Consider installing extensions for VS Code to enhance your Go development experience.

**Welcome to the Course!**

By installing the necessary software, you're now prepared to delve into the exciting world of building microservices using Go and explore the concepts of DevOps!

## CREATING A HTTP SERVER , TESTING THE API WITH POSTMAN AND CONTANIRISING THE PROJECT USING DOCKER

before writing any code we need to create a mod file to manage the dependency of our project so we need to run the following commands 

* **`go mod init modulePath`
** This core Go command instructs the `go` tool to create a `go.mod` file in your current directory. The `go.mod` file acts as the foundation for managing dependencies within your Go project.

* **`httpserver/m/v2`:** This argument specifies the module path you're assigning to your project. In this case:
    * `httpserver` defines the logical name for your project's module. 
    * `/m/v2` indicates the version (v2) of your project's module. While uncommon for initial setup, it demonstrates how to version your project's module. You can typically omit the version part initially.

By using `go mod init`, you establish a robust dependency management system for your Go project, ensuring it can access and utilize external libraries and tools effectively.


after creating the mod file we will create a http server using go in built http server module .
 
Create a file named `server.go` and use the code provided bellow 

```go
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World")
	})

	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hari Prasath M")
	})

	http.HandleFunc("/roll", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376211CS155")
	})

	http.HandleFunc("/dept", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "CSE")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}
``` 
![image](https://github.com/hari-prasath-2003/7376211CS155-GoLang-1Credit/assets/111623200/39873e8d-0ea0-4ae9-a89b-272cd4dfa909)

finally its time to start our server and test if our api end point is working run the following command in the terminal `go run server.go`

now the server is started we just need to check that our api is working open the `POSTMAN` and create a get request and use the following url to check if the api works `http://localhost:8080/hello` 

![image](https://github.com/hari-prasath-2003/7376211CS155-GoLang-1Credit/assets/111623200/216392f5-f9f6-4fec-8c8e-47382e2e5da2)

![image](https://github.com/hari-prasath-2003/7376211CS155-GoLang-1Credit/assets/111623200/42109f50-efce-4f47-b560-c98833fc3144)

congrats we have successfully created and tested out server and api endpoint 

after creating our server we need to containerize our server so you need to create a docker file with the following content

```Dockerfile

# Create build stage based on buster image
FROM golang:1.16-buster AS builder

# Create working directory under /app
WORKDIR /app

# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./

# Install any required modules
RUN go mod download
# Copy over Go source code
COPY *.go ./

# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http

# Make sure to expose the port the HTTP server is using
EXPOSE 8080

# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"]

```

now we need to build the image file so use the following command `docker build . -t hariprasath252003/7376211cs155`


![image](https://github.com/hari-prasath-2003/7376211CS155-GoLang-1Credit/assets/111623200/83da35c6-33fa-49bb-b5a2-ca1d4a761639)

now check the images by running the command `docker images` 

![image](https://github.com/hari-prasath-2003/7376211CS155-GoLang-1Credit/assets/111623200/f47073d5-a207-465b-89b0-9e3db018cc8b)


but you might note that the image size is to large so use the new Dockerfile content and build the image using the same process mentioned above



```Dockerfile
# Create build stage based on buster image
FROM golang:1.16-buster AS builder

# Create working directory under /app
WORKDIR /app

# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./

# Install any required modules
RUN go mod download
# Copy over Go source code
COPY *.go ./

# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http

# Make sure to expose the port the HTTP server is using
EXPOSE 8080

# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"]
```




now push the new docker image to your docker hub by loging in to your docker hub from cmd with the following command `docker login`

and run the following command to push the image using the following comnnad `docker push imagename` 

![image](https://github.com/hari-prasath-2003/7376211CS155-GoLang-1Credit/assets/111623200/e5a481e1-8bad-4955-b32d-2b501bc2407f)

you can check the image in docker hub by loging in [docker hub website](https://hub.docker.com/)

![image](https://github.com/hari-prasath-2003/7376211CS155-GoLang-1Credit/assets/111623200/c4126e39-deb5-4169-ad1c-90611bc80bb3)






