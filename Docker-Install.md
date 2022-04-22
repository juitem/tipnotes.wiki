```
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

$ sudo add-apt-repository \
	"deb [arch=arm64] https://download.docker.com/linux/ubuntu \
	$(lsb_release -cs) stable"

juitem@DevJuitem:~$ sudo apt-get update
juitem@DevJuitem:~$ sudo apt-get upgrade
```

```
Ubuntu 20.04
juitem@DevJuitem:~$ sudo apt-get install docker-ce docker-ce-cli containerd.io

Ubuntu 18.04
juitem@DevJuitem:~$ sudo apt-get install docker-ce=18.03.1~ce~3-0~ubuntu
```