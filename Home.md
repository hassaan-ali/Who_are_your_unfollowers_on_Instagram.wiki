# **Welcome to the Who_are_your_unfollowers_on_Instagram wiki!**

# Project Description:
This code prints a list of people whom you follow but they don't follow you back on Instagram. The code is highly reusable to connect with your Instagram account and do a bunch of interesting stuff. I have tested the code on CentOS7 using Python3

# Dependencies:
You need following packages to be installed on your Linux System before executing the code:
1. Install pip:

`sudo yum install epel-release`

`sudo yum install python-pip`

2. Install
[Python3](https://www.rosehosting.com/blog/how-to-install-python-3-6-4-on-centos-7/)

3.Install Selenium using pip, which is used for browser automation:

`pip3 install selenium`

4.Install Google Chrome, if not already installed:

`wget https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm`

`sudo yum install ./google-chrome-stable_current_*.rpm`

Run chrome as non-root user. 

# How to use:

*   Clone the software to your environment

* Edit the credentials.json file with your own Instagram credentials:

`sudo vi credentials.json`

* Execute main.py file using command:

`python3 main.py`

Wait for some time while the code processes the information and displays it on the CLI. 
