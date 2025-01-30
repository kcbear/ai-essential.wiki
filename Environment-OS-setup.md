https://blogs.vmware.com/teamfusion/2024/05/fusion-pro-now-available-free-for-personal-use.html

### [VMware Fusion Pro Download](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware+Fusion)

https://partnerweb.vmware.com/GOSIG/home.html

https://ubuntu.com/download/server/arm

- OS username: kcbear

### keyless login

- Going forward using ssh into the VM with NAT configuration

https://www.strongdm.com/blog/ssh-passwordless-login

### GUI X forwarding over ssh

sudo apt install xauth x11-apps
sudo systemctl restart ssh

You’ll need an X11 server running on your macOS host to display the graphical applications. The most popular one is XQuartz.

Install XQuartz on macOS:

Download the latest version of XQuartz from [here](https://www.xquartz.org/).
Install the package and restart your macOS machine if required.
Launch XQuartz:

Open XQuartz from the Applications folder after installation.
It should now be running in the background.



### SETUP PYTHON

sudo apt install python3-pip

sudo apt install python3-venv

python3 -m venv **ml**
```
Activate the virtual environment:

- source **ml**/bin/activate


After activating the environment, your prompt will change to indicate you're working within the virtual environment.

Install the required packages: Now you can install the packages within the virtual environment:

- pip install numpy scipy scikit-learn pandas matplotlib statsmodels

Deactivate the virtual environment when you're done:

- deactivate
```

### ML step by step

https://machinelearningmastery.com/machine-learning-in-python-step-by-step/
