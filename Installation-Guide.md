# Installation Guide 

## Configuring Golang
- ReconFTW requires **go1.14+** to install successfully.  
*Installer provided should installs Golang in your system.*  

#### From Binary
```bash
▶ wget https://golang.org/dl/go1.15.7.linux-amd64.tar.gz
▶ tar -C /usr/local -xzf go1.15.7.linux-amd64.tar.gz
```
#### Configuring ```$PATH ```
Add the following lines in your ```.bashrc``` , ```.zshrc```
```bash
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
```

 ## Clone reconFTW repository
```bash
▶ git clone https://github.com/six2dez/reconftw.git
▶ cd reconftw
▶ chmod +x *.sh
▶ ./install.sh
```

***