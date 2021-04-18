# Docker usage

To properly set up Docker container you should modify some files to adequate it to your needs. 
Read [Post Installation Guide](https://github.com/six2dez/reconftw/wiki#post-installation-guide) to know kind of information should be placed in each file.

** **Also it's available in [DockerHub](https://hub.docker.com/r/six2dez/reconftw)** **

Inside ''Docker'' folder there are five files and each corresponds to some kind of customizable setting as explained below:
| File | Instructions |
| ---------------- | ---- |
| Dockerfile | Edit the beginning lines [COLLAB_SERVER](https://github.com/six2dez/reconftw/wiki#ssrf-server), [XSS_SERVER](https://github.com/six2dez/reconftw/wiki#blind-xss-server) and SHODAN_API_KEY |
| github_tokens.txt | Take a look [here](https://github.com/six2dez/reconftw/wiki#github-tokens) |
| notify.conf | Add your webhooks in this file as default Notify (or just copy the one you use here) |
| subfinder_config.yaml | Add your API keys in this file as default Subfinder (or just copy the one you use here) |

After you have set up the files you can build the image.

## Build image

```
▶ cd Docker && docker build -t reconftw .
```
## Run container

```
▶ docker run -it reconftw /bin/bash
```
After that you should have a prompt inside reconftw folder and the usage at this point is the same as always

![Docker](https://github.com/six2dez/reconftw/blob/main/images/docker.png)
