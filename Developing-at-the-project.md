# Developing with docker

Setup the environment

    $ docker-compose -d gocompiler-docker-dns-proxy up
    $ docker exec -it gocompiler bash

Running the application 

    go run src/dns.go

Running unit tests

    $ go test -cover=false ./src/github.com/mageddo/dns-proxy-server/.../

# Developing at Intellij 
* [Install Golang plugin](https://github.com/go-lang-plugin-org)
* Import the project at `File -> New -> Project from existing sources`
* Make solve dependencies 
    * `File -> Settings -> Languages & Frameworks -> Go -> Go Libraries`
    * At Project Libraries section add the project folder
![](http://pix.toile-libre.org/upload/original/1499630100.png)

