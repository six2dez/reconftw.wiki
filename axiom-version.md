<a href="https://ibb.co/K94bKgb"><img src="https://i.ibb.co/8KcXMn1/Copy-of-Copy-of-Untitled.png" alt="Copy-of-Copy-of-Untitled-3" border="0"></a>

📔 Table of Contents
-----------------
- [What was the need ?](#what-was-the-need--)
- [Installation](#Installation)
  - [Install reconFTW](#step-1--install-reconftw)
  - [Install & Configure Axiom](#step-2--install--configure-axiom)
- [Running](#Running)

# What was the need  ?
**[Axiom](https://github.com/pry0cc/axiom)** is a framework that allows you to easily orchestrate one, or many cloud instances to distribute processing of a task or many tasks. In simple words, you can make/run multiple VPS(Virtual Private Servers) at once and then run a distributed scan. Thus, saving the execution time and chances of IP ban get reduced.

As **reconFTW** is a tool which actively hits the target and contains various modules which are time-consuming, there was a need for a distributed scanning. Axiom does this work of equal distribution of tasks for us. Hence, we made reconFTW compatible with Axiom for all you lovely people.

Axiom already comes with several pre-installed/compatible tools. But to make reconFTW compatible we actively worked with the developers of Axiom and made several PR's to add up all the tools which are used by reconFTW.

Now **reconFTW** runs much faster in terms of execution and returns better quality of results, ever since we made it Axiom compatible.

# Installation

* The installation steps may seem complex, but they aren't.
* **Axiom controller** is where you can instantly spin up/down your instances and run time-consuming scans in screens. 
* It's better to use a VPS as the axiom controller.
* But you can also use your local system as the axiom-controller.


## Step 1:- Install reconFTW
* Before configuring axiom, its necessary to install **reconFTW** on your controller.
* After the installer script ```install.sh``` is run, now we can proceed to the next step of installing/configuring axiom. 
 ```bash
▶ git clone https://github.com/six2dez/reconftw.git  #Clone the repository
▶ cd reconftw/  #Change directory
▶ ./install.sh  #Run the installer script
```
 
## Step 2:- Install & Configure Axiom
> For more  verbose installation steps you can visit the [Axiom Wiki section](https://github.com/pry0cc/axiom/wiki/0-Installation).  
  
* Run this command and follow the steps the interactive installer asks to do.
```bash
▶ bash <(curl -s https://raw.githubusercontent.com/pry0cc/axiom/master/interact/axiom-configure)
```
* Now let's initialize our fleet of instances.
* The below command will initialize 10  
```bash
axiom-fleet testy -i=10  #Initialize a fleet named 'testy', instances will be named, testy01, test02 etc
```

# Running
* To execute using axiom we have made a separate script called [reconftw_axiom.sh](https://github.com/six2dez/reconftw/blob/dev/reconftw_axiom.sh).
* ```reconftw_axiom.sh``` takes care of all the things while running with axiom. The same command and flags can be used with this script.
```bash
▶ ./reconftw_axiom.sh -d target.com -r
```