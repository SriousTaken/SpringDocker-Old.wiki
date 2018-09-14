To install
* [Docker](https://www.docker.com/get-started)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)
* Optional: [SpringToolSuite](https://spring.io/tools/sts) as IDE

Commands (from the _SpringDocker_ directory)
* To start Minikube run _./start_minikube.sh_. 
* To start and stop all Spring web applications run _./start_all.sh_ or _./clean_all.sh_.
* To start and stop a specific Spring web application use the _start_spring{X}_docker.sh or _clean_spring{X}_docker.sh scripts in the directories named _Docker{X}_. 
* When changing source code of the Spring web applications run ./create_jars.sh before starting them. 
