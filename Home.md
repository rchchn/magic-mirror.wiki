Welcome to the magic-mirror wiki!

# Setting up the development environment
1. clone the repository: `git clone [https://github.com/rchchn/magic-mirror/](https://github.com/rchchn/magic-mirror/)`
2. (optional) set up the virtual environment: in the base directory type `virtualenv .`
3. (optional) load the virtual env: from the base directory type `source bin/activate`
4. install requirements: type `pip install -r pip_requirements.txt`

Good to go! keep the requirements.txt up to date by using `pip freeze > pip_requirements.txt`

#Using the development environment
This assumes that you've followed the dev environment setup (including optional parts)

1. in the base directory type `source bin/activate`
2. to use Idle IDE, type `python idle.py &`

#Dependendices
Most depnedencies will be given in pip_requirements.txt

Kivy also requires pygame a PIL, which isn't a pip download.  So install those.