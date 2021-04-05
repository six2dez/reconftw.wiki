# Output files and its description
* ReconFTW generates a lot of output. 
* One should have a thorough understanding of all the output files/folders of reconFTW.
* Below tables represents what each of the file contains and the tools used for that purpose.
 
## OSINT 📁
 
 
 
| Filename   (*.txt)  |  Description                      | Tool used|
|---------------------|-----------------------------------|---------|
| dorks               | Results from Google dorking | [degoogle_hunter](https://github.com/six2dez/degoogle_hunter) |
| gitdorks            | Results from GitHub dorking | [GitDorker](https://github.com/obheda12/GitDorker) |
| software            | Potential list of software used by the target  | [metafinder](https://pypi.org/project/metafinder)  |
| authors             | List of persons who might work for the org  | [metafinder](https://pypi.org/project/metafinder)  |
| metadata_results    | All the info obtained from metadata | [metafinder](https://pypi.org/project/metafinder)  |
| emails              | Emails of people working for the target  | [theHarvester](https://github.com/laramies/theHarvester) |
| users               | Users associated with the target  | [theHarvester](https://github.com/laramies/theHarvester) |
| h8mail              | Emails and passwords from target domain | [h8mail](https://github.com/khast3x/h8mail) |
| passwords           | Passwords from data breaches | [theHarvester](https://github.com/laramies/theHarvester), [pwndb](https://github.com/davidtavarez/pwndb) |
| domain_info_general | General data about domain and it's registrant  | [domainbigdata.com](https://domainbigdata.com) |
| domain_info_name    | Domains owned by the same name as the target  | [domainbigdata.com](https://domainbigdata.com) |
| domain_info_email   | Domains owned by the same email as the target| [domainbigdata.com](https://domainbigdata.com) |
| domain_info_ip      | Domains under the same IP as the target | [domainbigdata.com](https://domainbigdata.com) |  
 
 
***
 
 
## Subdomains 📁
 
 
| Filename   (*.txt)  |  Description                      | Tool used|
|---------------------|-----------------------------------|---------|
| subdomains          | List of DNS probed subdomains | cant fit here :stuck_out_tongue_winking_eye: |
| subdomains_cname    | CNAME associated with each subdomain | [dnsx](https://github.com/projectdiscovery/dnsx) |
| zonetransfer        | Zone Transfer attempt results | [dnsrecon](https://github.com/darkoperator/dnsrecon) |
| s3buckets           | Found S3 buckets | [S3Scanner](https://github.com/sa7mon/S3Scanner) |   
 
 
***
 
## Hosts 📁 
 
 
| Filename   (*.txt)  |  Description                      | Tool used|
|---------------------|-----------------------------------|---------|
| ips                 | IP's associated to the subdomains | [dig](https://man.cx/dig(1)) |
| subs_ips_vhosts     | List of subdomains belonging to the same IP (Vhosts) | [dig](https://man.cx/dig(1)) |
| portscan_passive    | Passive Port Scan through shodan| [shodan-cli](https://cli.shodan.io/) |
| portscan_active     | Active Port Scan (top-1000 ports) | [nmap](https://github.com/nmap/nmap) |   
| favicontest         | IP addresses having the same favicon | [favUp.py](https://github.com/pielco11/fav-up) |   
| testssl             | TLS/SSL vulnerabilities | [testssl](https://github.com/drwetter/testssl.sh) |    
 
 
*** 
 
## Webs 📁
 
| Filename   (*.txt)  |  Description                      | Tool used|
|---------------------|-----------------------------------|---------|
| webs                | HTTP/HTTPS probed subdomains | [httpx](https://github.com/projectdiscovery/httpx) |
| takeover            | Potential subdomain-takeovers (67 fingerprints) | [nuclei-templates/takeover](https://github.com/projectdiscovery/nuclei-templates/tree/master/takeovers) |
| webs_uncommon_ports | Web probed on 88 uncommon ports | [httpx](https://github.com/projectdiscovery/httpx) |
| webs_wafs           | Identified web firewalls on the target | [wafw00f](https://github.com/EnableSecurity/wafw00f) |
| param               | Discovered URLs with parameters | [ParamSpider](https://github.com/devanshbatham/ParamSpider), [Arjun](https://github.com/s0md3v/Arjun) |
| url_extract         | Endpoints gathered through various sources| [gospider](https://github.com/jaeles-project/gospider), [waybackurls](https://github.com/tomnomnom/waybackurls), [gau](https://github.com/lc/gau) |
| dict_words          | Word dictionary generated from target | [getjswords.py](https://github.com/m4ll0k/Bug-Bounty-Toolz/blob/master/getjswords.py) |
| dict_paths          | Paths dictionary generated from target | [unfurl](https://github.com/tomnomnom/unfurl) |
| brokenLinks         | Crawled broken links (BLH) | [gospider](https://github.com/jaeles-project/gospider) |
| cors                | subdomains having CORS Misconfigurations| [Corsy](https://github.com/s0md3v/Corsy) |
 
 
***

## Vulns 📁  
| Filename   (*.txt)  |  Description                      | Tool used|
|---------------------|-----------------------------------|---------|
| xss                 | Potential XSS's found | [XSStrike](https://github.com/s0md3v/XSStrike) |
| openredirect        | OpenRedirect issues | [OpenRedireX](https://github.com/devanshbatham/OpenRedireX) |
| ssrf                | Server-side request forgery (SSRF) requests, manual callback check required | [ssrf_async.py](https://gist.githubusercontent.com/h4ms1k/adcc340495d418fcd72ec727a116fea2/raw/ea0774de5e27f9bc855207b175249edae2e9ccef/asyncio_ssrf.py) |
| crlf                | Found CRLF Injections | [crlfuzz](https://github.com/dwisiswant0/crlfuzz) |   
| lfi                 | LFI vulns found | [ffuf](https://github.com/ffuf/ffuf) |
| ssti                | SSTI vulns found | [ffuf](https://github.com/ffuf/ffuf) |
| 4xxbypass           | 403 bypassed directories | [DirDar](https://github.com/M4DM0e/DirDar) |   
 
 
***
 
 
