* **Why?
Why do you want to compile? Why?!
There's no need to such drastic measures.
Just run it. All required libraries are inside the package.**

* Compile from source
    - [Requirements](#requirements)
* Summary
    - [For the impatient](#for-the-impatient)
    - [To Run on Ubuntu 12 (compilation required. run before previous commands)](#to-run-on-ubuntu-12-compilation-required-run-before-previous-commands)
    - [To recompile on Ubuntu 14 (if you feel adventurous)](#to-recompile-on-ubuntu-14-if-you-feel-adventurous)
* For the patient
    - Before running
        - [Install system requirements (compulsory: requires root access)](#install-system-requirements-compulsory-requires-root-access)
        - Install python requirements in one of two modes
            - [Globally (Preferable method. requires root access)](#globally-preferable-method-requires-root-access)
            - [Locally (Alternative method. requires root access)](#locally-alternative-method-requires-root-access)
    - Compiling Cnidaria from source (only if necessary. requires root access)
        - Before compiling
            - [Ubuntu 14+](#ubuntu-14)
            - [Ubuntu 12](#ubuntu-12)
    - [Compiling](#compiling)



# Compile from source
## Requirements
libboost >= 1.50

gcc >= 4.8

#Summary
##For the impatient
```bash
bash INSTALL.1.python_system_requirements
bash INSTALL.2.python_requirements_globally
echo "export PATH=$PWD/scripts:$PATH" >> $HOME/.bashrc
export PATH=$PWD/scripts:$PATH
cnidaria.py -h
```

##To Run on Ubuntu 12 (compilation required. run before previous commands)
```bash
bash INSTALL.3.system_compile_requirements_ubuntu_12.04
bash INSTALL.4.compile
```

##To recompile on Ubuntu 14 (if you feel adventurous)
```bash
bash INSTALL.3.system_compile_requirements
bash INSTALL.4.compile
```


#For the patient
##Before compiling
###Install system requirements (compulsory: requires root access)
```bash
bash INSTALL.1.python_system_requirements
```

###Install python requirements in one of two modes
####Globally (Preferable method. requires root access)
```bash
bash      INSTALL.2.python_requirements_globally
```
####Locally (Alternative method. requires root access)
```bash
bash      INSTALL.2.python_requirements_locally
```

##Compiling Cnidaria from source (only if necessary. requires root access)
###Before compiling
#### Ubuntu 14+
```bash
bash INSTALL.3.system_compile_requirements
```

#### Ubuntu 12
```bash
bash INSTALL.3.system_compile_requirements_ubuntu_12.04
```

###Compiling
```bash
bash INSTALL.4.compile
```