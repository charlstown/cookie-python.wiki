# Table of Contents
1. [Description](#1-description)
2. [Installation](#2-installation)
3. [Usage](#3-usage)
4. [Troubleshooting](#4-troubleshooting)
5. [Disclaimer](#5-disclaimer)
6. [Help wanted](#6-help-wanted)
7. [Other links](#7-other-links)

# 1. Description

A Python archetype to help me and others begin developing a coding project. The archetype follows a customizable project structure using cookiecutter as a template generator.

## 1.1 What is cookiecutter
A command-line utility that creates projects from cookiecutters (project templates), e.g. creating a Python package project from a Python package project template.

Visit these links to learn more about cookiecutter.
Documentation: https://cookiecutter.readthedocs.io/
GitHub: https://github.com/cookiecutter/cookiecutter


# 2. Installation

To install this template you need cookiecutter previously installed. In this section, we explain how to install it.

## 2.1 Cookiecutter installation

### 2.1.1 Cookiecutter installation using apt-get

Installing cookiecutter package on Ubuntu is as easy as running the following command on the terminal:

```
sudo apt-get update
sudo apt-get install cookiecutter
```

### 2.1.2 Cookiecutter installation using PIP

At the command line:

```
python3 -m pip install --user cookiecutter
```

### 2.1.3 Cookiecutter installation using Anaconda
At the Anaconda shell:

```
conda install -c conda-forge cookiecutter
```


## 2.2 PyTemplate installation
To generate a custom project from the template, follow these steps:
- 1. Navigate to the path where you desire to generate the project folder.
- 2. Run the cookiecutter command followed by the repository URL.
  ```
  cookiecutter https://github.com/charlstown/py-template.git
  ```
- 3. Fill out the form in the console and the project will be generated at the end.


## 3. Usage

Explain all the steps to execute your app. Remember if it's for Linux/mac or windows or both, and help yourself with coding snippets to explain the commands.

```
# Example of a code snippet
python code/myapp.py -MyFlags
```


## 4. Troubleshooting

Errors, future updates, or beta configurations. Explain why and how it could break.


## 5. Disclaimer

Explain the dos and don'ts of your app, what you take responsibility for, and where is the limit of its purpose.


## 6. Help Wanted

Some extra help or clarification about the whole process. What you don't provide.


## 7. Other links

References, contact, or related repositories go here.

