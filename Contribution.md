If you want to contribute in this project, you will need to understand its components, and how it works

## Directory Structure

### Root
Contains starting program, configuration files and basic project documentation
#### Configuration Files
The following configuration files are located at the root directory:
* .bettercodehub.yml
* .gitignore
* .gitlab-ci.yml
* .travis.yml
* _config.yml
* requirements.txt

#### Documentation
Basic documentation required by github 
* CODE_OF_CONDUCT.md
* CONTRIBUTING.md
* LICNESE
* README.md
#### Entry File
The entry to this program is done through the file `py_proj_man.py`

### docs
Contains more in depth documentation as a form of markdown files

### PyProjManCore
Contains internal classes used to control a project
#### task.py
#### proj_man.py
#### helpers.py
#### time_element.py
### PyProjManUI
Contains user interface related files
#### parser.py
#### ui_helper.py
### UnitTesting
Contains unit tests for different components of the system 
## Components