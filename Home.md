# **How write my own plugin for AVA**


### Introduction

Welcome to the guidelines to create your own plugins for AVA! 

As you should know, our Artificial Vocal Assistant is based on a plugin system allowing you to customize your way of using AVA.
Our solution is able to deal with plugins written in `C++`, `Goland` and of course in `Python`.

In order to handle your plugins in a generic way, we need you to follow some rules when you'll write your own plugin.

First, a plugin is composed of, at least, two files: the configuration file named `manifest.json` which contains the details of the plugin and a file with the code to execute when the according command is caught.


* #### Configuration file

[how write the `manifest.json`](https://github.com/ava-project/ava-plugins-guidelines/wiki/Plugin-configuration-file-description-(JSON))




* #### How write a plugin in `Python`

[Python guidelines](https://github.com/ava-project/ava-plugins-guidelines/wiki/Python-guidelines)