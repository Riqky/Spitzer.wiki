# Adding modules

Spitzer makes use of 'modules' to test systems. Every modules is called reflectively, this makes it very easy to add a module to spitzer..

***

## Creating the module

First you'll need to create the module to run. Create a python-script with and place it in the install directory of spitzer, or place it in the cloned project and run `setup.sh` when your done. The script will need a method called `exploit` and a list of strings called `category`. 

### Category

Thee category property defines the intensity of the modules. Maybe this system will get more categories, but for now there are three categories:
* intrusive
Generates lots of noise and might even be able to damage the server, or get a lock-out because of dos'ing.
* heavy
Just generates a lot of noise.
* safe
can always be ran.