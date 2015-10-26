## Running Karma in Vagrant
For those users who do not want to build Karma from source code, we have vagrant - Running Karma in a virtual box.   
### Prerequisites:
1. Download and Install vagrant - http://www.vagrantup.com/downloads  
   Select the download package according to your Operating System and install vagrant.
2. Download and Install Virtual Box - **vagrant** can work with a variety of virtual machine providers, for example:                Virtual Box. Download and install the Virtual Box version according to your operating system from - https://www.virtualbox.org/wiki/Downloads  

### Running vagrant and karma:
 1. ```git clone https://github.com/usc-isi-i2/Web-Karma.git```
 2. ```git checkout development``` (vagrant currently available in development branch only)
 3. ```cd Web-Karma/vagrant```
 4. ```vagrant up```
 5. Open http://localhost:8080 in a browser

### Stopping vagrant
With Vagrant, you can _suspend_, _halt_, or _destroy_ the guest machine  
1. **Suspending** the virtual machine by calling ```vagrant suspend``` will save the current running state of the machine and stop it. When you're ready to begin working again, just run ```vagrant up``` , and it will be resumed from where you left off. The main benefit of this method is that it is super fast, usually taking only 5 to 10 seconds to stop and start your work. The downside is that the virtual machine still eats up your disk space, and requires even more disk space to store all the state of the virtual machine RAM on disk.  
2. **Halting** the virtual machine by calling ```vagrant halt``` will gracefully shut down the guest operating system and power down the guest machine. You can use ```vagrant up``` when you're ready to boot it again. The benefit of this method is that it will cleanly shut down your machine, preserving the contents of disk, and allowing it to be cleanly started again. The downside is that it'll take some extra time to start from a cold boot, and the guest machine still consumes disk space.  
3. **Destroying** the virtual machine by calling ```vagrant destroy``` will remove all traces of the guest machine from your system. It'll stop the guest machine, power it down, and remove all of the guest hard disks. Again, when you're ready to work again, just issue a vagrant up. The benefit of this is that no cruft is left on your machine. The disk space and RAM consumed by the guest machine is reclaimed and your host machine is left clean. The downside is that ```vagrant up``` to get working again will take some extra time since it has to reimport the machine and re provision it.  

You have to call all the **vagrant** commands from within the **Web-Karma/vagrant** folder

### Karma Home
By default, the **karma** folder in **Web-Karma/vagrant** is set as **KARMA_HOME**. To use a custom karma home, copy your karma folder to **Web-Karma/vagrant**.
> Warning: Karma home cannot be changed from the GUI. 