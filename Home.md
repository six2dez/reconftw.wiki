# ReconFTW 

## Table of Contents
* [Installation Guide](#Installation-Guide)
* [Post Installation Guide](#Post-Installation-Guide)
  * [Amass Config](#Amass-Config)
  * [Subfinder Config](#Subfinder-Config)
  * [Github tokens](#Github-tokens)
  * [Favup Config](#Favup-Config)
  * [Blind XSS Server](#Blind-XSS-Server)
  * [SSRF Server](#SSRF-Server)  
  * [AWS configure](#Configure-AWS-CLI)
* [Docker usage](#Docker-usage)

 

# Installation Guide 

## Configuring Go-lang
- ReconFTW requires **go1.14+** to install successfully.  
*If not installed follow the steps below.*  
### From Binary
```bash
wget https://golang.org/dl/go1.15.7.linux-amd64.tar.gz
tar -C /usr/local -xzf go1.15.7.linux-amd64.tar.gz
```
### Configuring ```$PATH ```
Add the following lines in your ```.bashrc``` , ```.zshrc```
```bash
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
```

 ### Clone reconFTW repository
```bash
git clone https://github.com/six2dez/reconftw.git
cd reconftw
chmod +x *.sh
./install.sh
```

***

# Post Installation Guide
  
### Amass Config
You will need a config file to use your API keys with Amass.  
See the [Example Configuration File](https://github.com/OWASP/Amass/blob/master/examples/config.ini) for more details.
| Operating System | Path |
| ---------------- | ---- |
| Linux / Unix |  `$HOME/.config/amass/config.ini` |

### Subfinder Config
Subfinder to work with certain services, you will need to have setup API keys
| Operating System | Path |
| ---------------- | ---- |
| Linux / Unix |  `$HOME/.config/subfinder/config.yaml` |

### Github tokens
Create a `~/Tools/.github_tokens` file with your tokens, 1 per line. Recommended > 5, see how to create [here](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token).

### Favup Config
Run the following command  
`shodan init [Your-API-Key]`

### Blind XSS Server
Script includes a tool called [XSStrike](https://github.com/s0md3v/XSStrike) which can use a server for detection (optional).  
Creating an account on [XSS Hunter](https://xsshunter.com/app), will provide you with your own  personalized server.
Store your personal server into an environment variable in your terminal's configuration file(.bashrc/.zshrc/../../../)  
Eg: ```XSS_SERVER=<username>.xss.ht```

### SSRF Server  
To get inbound requests for finding potential SSRF its necessary to setup your own ```COLLAB_SERVER```  
- Services for setting up SSRF Server:  
1. [Webhook](https://webhook.site/)  
2. [RequestCatcher](https://requestcatcher.com/)  
3. [Canarytokens](https://canarytokens.org/)  
4. [Burp](https://portswigger.net/burp/pro) Collaborator server

Eg:```COLLAB_SERVER=XXXXXXXXXX```  

# Docker

## Build image

Use the following command to build the image:

```
docker build -t reconftw/reconftw .
```

## Docker usage

More info and examples are available in the inline help:

```
docker run --rm reconftw/reconftw -h
```

Full scan:

```
docker run --rm reconftw/reconftw -d target.tld -a
```

When using a list of targets, load it into the container using volumes. For example:

```
docker run -it --rm -v $PWD/targets.txt:/app/targets.txt reconftw/reconftw -l /app/targets.txt -a
```




