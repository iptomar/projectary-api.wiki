# Virtual Development Environment - Vagrant

> Index
> * [Requirements](#requirements)
> * [Already pre-installed in the Virtual Machine](#already-pre-installed-in-the-virtual-machine)
> * [How to use](#how-to-use)
> * [Present Configuration](#present-configuration)
> * [Running the application server](#running-the-application-server)

## Requirements
> * Virtualbox and the guest additions [here](https://www.virtualbox.org/wiki/Downloads)
> * Cygwin [here](https://cygwin.com/) (com openssh - procurar em net nos plugins)
> * Vagrant (version 1.95 [here](https://www.vagrantup.com/downloads.html))

## Already pre-installed in the Virtual Machine
> * MySql
> * nodejs
> * Project Database (loading the machine for the first time, will download the dump and run it on the MySql server)
> * yarn (to be used as an alternative to npm - same sintax)
> * nginx (Test Team web server)
	
## How to use
> * Create a folder named PSI on your local hard drive (Preferably at the root to avoid any problem caused due to long path names)
> * Clone the Git project folders inside this PSI folder
> * Open windows command line in Administrator mode and go to this folder (ex.: **cd\psi**)
> * Copy from the api project folder the Vagrantfile to PSI (ex. **copy projectary-api\Vagrantfile.***)
> * To mount or create the Vagrant machine, do **-> vagrant up** in the same folder where the Vagrantfile is
> * To eliminate a previous virtual machine, do **-> vagrant destroy**
> * To update the virtual machine to the latest version, do **-> vagrant box update**
> * The folder where the Vagrantfile is, will be shared (common) between host OS and the guest OS, therefore all the project folders which were cloned in here will be accessible to both OS allowing a very easy synchronization 
> * Access the virtual machine (you don't need to execute Virtualbox (since Vagrant will run it for you in background). Do **-> vagrant ssh** `(at this stage you'll need Cygwin to access via ssh)`
> * Inside the virtual machine, the shared folder (and sub folders) are located at **/vagrant**. Do -> **cd /vagrant** to gain access
> * To logout from the virtual machine (Linux shell), do **-> exit**
> * To stop the virtual machine (at the windows command line), do **-> vagrant halt**
> * To remove once and for all the virtual machine file, at the windows command line, do **-> vagrant box remove ubuntu/xenial64**

> **ATTENTION**
> * By doing this command **vagrant destroy**, all data saved on the virtual machine local folders (outside /vagrant), will be destroyed too. This includes the database and any additional files you may have (like configuration files).

## Present Configuration
> * `root` user's password is changed to `123qwe`
> * Allowed hosts with permission to access the MySql server, where changed to all `(%)`
> * `MySql's bind-address changed to 0.0.0.0`. This will allow remote connections to the server and is needed should you want to use Workbench from within Windows
> * redirected ports : **8080 -> 8080** (backend api) 
> * redirected ports : **3306 -> 33060** (mysql)
> * redirected ports : **4200-> 4200 e 4201-> 4201**(frontend)
> * redirected ports : **80 -> 10000** (nginx - testes)
> * `there is a commented line at the Vagrantfile for those of you having problems at the windows command line. `(According to Andre, this happens only if you're not in Administrator command line, so I do recommend using this mode.)`
> * If you need to change Nginx's port 80 to another, the configuration file is located in **/etc/nginx/sites-enabled** and if you're using the default configuration, the file to edit is `default`, at this location. Edit the file and change port **80 inside server{} directive** to the new port. 
> `Don't forget to edit the Vagrantfile so that the port mapping checks to your new Nginx port instead of 80. After you've changed the port mapping, reboot the service in the virtual machine by doing -> **sudo service nginx restart**`

## Running the application server
> * Once you're inside the virtual machine, go to the API project folder -> **cd /vagrant/projectary-api**
> * execute the command -> **yarn run frontend** (or npm, as you prefer)
> * At the host browser, go to the Application address  **http://127.0.0.1:8080**
 