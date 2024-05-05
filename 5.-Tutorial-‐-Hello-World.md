In this small introduction we will learn how to use the software to create a hello world application.

## Step - 1 | Launch

* Launch Custom Tkinter Builder.

_Insert image of the startup screen_

## Step - 2 | Create a new project

Everything you do in Custom Tkinter Builder, you do within the context of a project. The project is a folder with a json file (which contains all the information of your project and the UI) and an assets folder (Contains all the images and icons you have used in your app).

First and foremost
* Click on `New Project`
* Type `HelloWorld` as the name
* Choose the folder destination
* Choose the default theme as blue
* Then double click on the project from the given list

This should open up the editor window.

## Step - 3 | Creating Hello World UI

Currently Custom Tkinter Builder only supports `pack`. But `pack` is quite powerful. It allows you to apps which works with any kind of screen resolution.

Fun fact: Most part of Custom Tkinter Builder uses `pack` manager and the welcome window is designed using Custom Tkinter Builder 😄 

This is just a small example.

* Click the button `Frame` in [Widget Pane](https://github.com/rigvedmaanas/CustomTkinterBuilder/wiki/Workspace) and drag it to the viewport
* Click on the newly added `frame` in the viewport.
* Change the option `expand` to `True` in the `Layout` Menu from the [Properties Panel](https://github.com/rigvedmaanas/CustomTkinterBuilder/wiki/Workspace)

You should get something like this

![Step1-Tutorial](https://github.com/rigvedmaanas/CustomTkinterBuilder/assets/77579661/4004ee34-6d00-4d4a-af67-4dcc36f77d9e)

* Click the button `Label` in [Widget Pane](https://github.com/rigvedmaanas/CustomTkinterBuilder/wiki/Workspace) and drag it inside the newly added frame in the viewport
* Click on the newly added `Label` in the viewport.
* Change the option `text` to `Hello World` in the `Geometry & Content` Menu from the [Properties Panel](https://github.com/rigvedmaanas/CustomTkinterBuilder/wiki/Workspace)
* Change the option `Font Size` to `30` in the `Styles` Menu from the [Properties Panel](https://github.com/rigvedmaanas/CustomTkinterBuilder/wiki/Workspace)

* Click the button `Button` in [Widget Pane](https://github.com/rigvedmaanas/CustomTkinterBuilder/wiki/Workspace) and drag it inside the frame in the viewport
* Click on the newly added `Button` in the viewport.
* Change the option `text` to `Click Me` in the `Geometry & Content` Menu from the [Properties Panel](https://github.com/rigvedmaanas/CustomTkinterBuilder/wiki/Workspace)


 



