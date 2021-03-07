### reconFTW config file
- Through ```reconftw.config``` file the whole execution of the tool can be controlled.
- Hunters can set various scanning modes, execution preferences, tools config files, APIs/TOKENS, personalized wordlists

<details>
 <br><br>
 <summary>Click here to view default config file</summary>   
 
```yaml
#################################################################
#			reconFTW config file			#
#################################################################

# TERM COLOURS
bred='\033[1;31m'
bblue='\033[1;34m'
bgreen='\033[1;32m'
yellow='\033[0;33m'
red='\033[0;31m'
blue='\033[0;34m'
green='\033[0;32m'
reset='\033[0m'

# General values
tools=~/Tools
NPROC=$(nproc || echo -n 1)
output=${dir}/Recon/${domain}

# Tools config files
#NOTIFY_CONFIG=~/.config/notify/notify.conf # No need to define
#SUBFINDER_CONFIG=~/.config/subfinder/config.yaml # No need to define
AMASS_CONFIG=~/.config/amass/config.ini
GITHUB_TOKENS=${tools}/.github_tokens

# APIs/TOKENS
SHODAN_API_KEY=XXXXXXXXXXXXX
XSS_SERVER=reconftw.xss.ht
COLLAB_SERVER=webhook.site/e3d6156b
findomain_virustotal_token=XXXXXXXXXXXXXXXXX
findomain_spyse_token=XXXXXXXXXXXXXXXXX
findomain_securitytrails_token=XXXXXXXXXXXXXXXXX
findomain_fb_token=XXXXXXXXXXXXXXXXX

# File descriptors
DEBUG_STD="&>/dev/null"
DEBUG_ERROR="2>/dev/null"

# Steps
DORKS=true
SUBCRT=true
SUBBRUTE=true
SUBSCRAPING=true
SUBPERMUTE=true
SUBTAKEOVER=true
WEBPROBEFULL=true
WEBSCREENSHOT=true
PORTSCANNER=true
PORTSCAN_PASSIVE=true
PORTSCAN_ACTIVE=true
NUCLEICHECK=true
URL_GF=true
JSCHECKS=true
PARAMS=true
XSS=true
GITHUB=true
FAVICON=true
FUZZ=true
CMS_SCANNER=true
CORS=true
TEST_SSL=true
OPEN_REDIRECT=true
SSRF_CHECKS=true
CRLF_CHECKS=true
LFI=true
SSTI=true
SQLI=true
BROKENLINKS=true
WORDLIST=true

# Extra features
NOTIFICATION=false
DEEP=false
FULLSCOPE=false
DIFF=false
REMOVETMP=false

## HTTP options
COOKIE=""
HEADER="User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:72.0) Gecko/20100101 Firefox/72.0"

# lists
fuzz_wordlist=${tools}/fuzz_wordlist.txt
lfi_wordlist=${tools}/lfi_wordlist.txt
subs_wordlist=${tools}/subdomains.txt
resolvers=${tools}/resolvers.txt
``` 
</details>
 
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

### theHarvester Config
theHarvester needs some API keys to extract as much info as it can.  
For more info look [here](https://github.com/laramies/theHarvester/wiki/Installation#api-keys)
| Operating System | Path |
| ---------------- | ---- |
| Linux / Unix |  `~/Tools/theHarvester/api-keys.yml` |

### H8mail Config
H8mail needs some API keys to extract as much info as it can.  
For more info look [here](https://github.com/khast3x/h8mail/wiki/Using-APIs)
| Operating System | Path |
| ---------------- | ---- |
| Linux / Unix |  `~/Tools/h8mail_config.ini` |

### Github tokens
* GitDorker & github-ednpoints both require GitHUb Personal Access Tokens.
* Add your GitHub personal tokens in ```~/Tools/.github_tokens``` ,1 per line.  
* Its recommended to add > 5 GitHub Personal Access Tokens,each from 2 different accounts. See [here](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token) how to create them.  
* Use multiple tokens from separate GitHub accounts to provide the best results.
```
d2fec3d6e6712a985259522acec
0e8e24ad765d1550abe13347c48
5da53a644c6aaa5874f669a0218
15977496cc613e33cdb15b83693
46df7cecc76537e229ef069eb63
```

### Favup Config
Run the following command  
```
shodan init [Your-API-Key] 
```

### Blind XSS Server
Script includes a tool called [XSStrike](https://github.com/s0md3v/XSStrike) which can use a server for detection (optional).  
Creating an account on [XSS Hunter](https://xsshunter.com/app), will provide you with your own  personalized server.
Store your personal server into an environment variable in your terminal's configuration file(```.bashrc```/```.zshrc```)  
Eg: ```XSS_SERVER=<username>.xss.ht```

### SSRF Server  
- To get inbound requests for finding potential SSRF its necessary to setup your own ```COLLAB_SERVER```  
- Services for setting up SSRF Server:  
1. [Webhook](https://webhook.site/)  
2. [RequestCatcher](https://requestcatcher.com/)  
3. [Canarytokens](https://canarytokens.org/)  
4. [Burp](https://portswigger.net/burp/pro) Collaborator server

Eg:```COLLAB_SERVER=XXXXXXXXXX```  

### Notify configuration
* **Notify** is used to send reconFTW progress notifications via Slack and Discord.     
* The default config file should be located in `$HOME/.config/notify/notify.conf`  
1. [Creating Discord webhook](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)
2. [Creating Slack webhook](https://slack.com/intl/en-it/help/articles/115005265063-Incoming-webhooks-for-Slack)
3. [Creating Telegram bot](https://core.telegram.org/bots#3-how-do-i-create-a-bot)

***