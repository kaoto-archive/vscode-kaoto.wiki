You can watch this [video](https://www.youtube.com/watch?v=fWovZfyN54k&list=PLU-T8l-XOWOPjrXPojx2WDSegigcNzKs4&index=1&t=1s&pp=gAQBiAQB) for a general getting started experience with Camel or read this wiki.

# Camel route design

## From 0.11

* Create a file named demo.camel.yaml
* Open the file
* Click on `New`
* Select a node to change properties of the components
* Click on the 3 dots button below steps to Add/Replace/Remove nodes
* Save

## Up to 0.10

* Create a file named demo.camel.yaml
* Open the file
* Click on Add a step, for instance pick Timer
* Select the step and provide a `Timer name` in Config panel
* Click on the + button to add another step, for instance a `log`. You can pick the EIP or the Camel component.
* Select the log step to configure the `Message` in the Config panel
* Save

# Run

The run is delegated to other extensions so that it can be adapted to your specific use case (Camel JBang, Maven, Camel K). To get started with simple routes, they can be launched with Camel Jbang:

* Install VS Code Debug Adapter for Camel
* Open the file with Kaoto editor
* Click on `Start` button in editor quick action menu at the top right of the editor or from command palette `Ctrl+Shift+P`, call `Start Camel application with JBang and Debug`
* The terminal will open with the running Camel route. It can take several seconds the first time as Camel JBang will initialize.

# Going further

It is recommended to install the [VS Code Extension pack for Camel](https://marketplace.visualstudio.com/items?itemName=redhat.apache-camel-extension-pack). It will provide a set of tools to manage, edit, run, debug and deploy in various contexts.