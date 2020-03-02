# Virtualenv

All projects in this primer should be run in a separate virtual environment.   
Python has a native support for virtual environments (venv): 

Create new folder: _**mkdir pytest_primer**_  
Within this folder: _**cd pytest_primer**_  
Execute following command: _**python –m virtualenv venv**_  

Few notes:
* You may see this command stylized as: _**python –m venv venv**_ . Both versions are fine. 
* First part of command is simply an invocation of python module named virtualenv: 
_**python –m virtualenv**_
* Second part (_**venv**_) is simply a name of virtual environment about to be created. This can be any name, but programmers are not very imaginative beings, so almost every example in every tutorial out there defaults simply to "venv". 
If you wish to be creative, go ahead and name it "gandalf".
* In order to use out newly created venv, we must activate it first:  
Bash console: _**. venv/scripts/activate**_  
Dos console: _**cd venv\Scripts; activate**_ (or _**activate.bat**_)_**; cd ..\..**_  
(I hear you: DOS sucks!)  
Console prompt now changes to include venv name (it's "gandalf" right?) 
* When you are done with venv, just deactivate it to return to default console: _**deactivate**_ 

So,  you have just created your new venv and activated it. Can you start hacking pytest?  
Sadly, pytest is not part of Python's standard library. Let's install it first: _**python -m pip install pytest**_

You can now start writing your first pytest suite.