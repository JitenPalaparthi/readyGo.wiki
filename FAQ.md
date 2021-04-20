## readyGo FAQs
 
### How can I contribute to this project ?
 
- Please follow [contribute](https://github.com/JitenPalaparthi/readyGo/wiki/Contributions) in the wiki.
 
### Are there any release plans ?
 
- As of now , I am only working on this project so I am following the flow. But yes I do have plans to bring proper release engineering practices.
 
###  Will configuration files be changed in the future?
 
- Even though there is apiVersion in the configuration file , so far I am  not maintaining any versions as such to validate against. I would like to come with a proper configuration file versioning once it reaches v0.9.9 that means one version short of v1.0.0. From v1.0.0 onwards there will be a proper version and that would have backward compatibility.
 
### Are there any proper release engineering practices followed?
 
- So far no. But from v1.0.0 yes.
 
### Which all databases readyGo support at this point of time?
 
- As of v0.1.3 , it supports mongodb , postgres , mysql databases for http based and grpc based services. By the time we reach v0.2.0 would like to add cockroach db, sql server, oracle bindings. You may be surprised by three databases but indeed it is soo simple just add a Connection related template for each of the databases.
 
### Which all message brokers are supported at this point of time ?
 
- As of v0.1.3 , it only supports nats. By v0.2.0 it will also support nsq as well. There is a bigger plan for the future releases like kafka , broker less messaging like zeromq.
 
### Which service orchestration does it support ?
 
- As of v0.1.3, Dockerfile and docker-compose files get generated. By v0.2.0 , nomad jobs will also be generated and at some point of time probably by v0.3.0 kubernetes files will be generated.
 
### Is there any specific roadmap ?
 
- So far no. Just following the flow. But once more minds join the project, certainly I(we) would have to.
 
### Is there any UI?
 
- So far no UI, only CLI. By v0.3.0 there will be a basic UI.
 
### What other plugins will be added ?
 
- The plan is to bifurcate the plugins as security, monitoring and orchestration.
 -- security : vault, jwt generator.
 -- monitoring: prometheus
 -- orchestration: docker-compose, nomad and kubernetes.
 
### Any other programming language support ?
 
- Now only Go. Once it reaches v1.0.0 , thinking of Python.
