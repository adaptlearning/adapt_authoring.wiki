## Exporting Course Source Code
You can export the source code for any course you have developed in the [authoring tool](https://github.com/adaptlearning/adapt_authoring/wiki) for standalone development using the [Adapt framework's build tools](https://github.com/adaptlearning/adapt_framework/wiki/Compiling%2C-testing-and-deploying-your-Adapt-course). This is ideal if you want to test out plug-ins that aren't yet available for the authoring tool, or if you're developing your own plug-ins and want a more streamlined build process.

### Prerequisites
Ensure that you have all the necessary [prerequisites for the framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#1-install-prerequisites) installed.

### Export the Course Source Code
In the authoring tool, open the course you wish to export by double-clicking it in the Dashboard.  Then click the "Export source code" option in the menu bar. The exported course source code will download to your computer as a ZIP file.

### Unzip the Course
Use the program of your choice to extract the files into a folder for the course.

### Install Dependencies
Open a [command-line interface](https://github.com/adaptlearning/adapt_authoring/wiki/Just-Enough-Command-Line-for-Installing), navigate to the folder you extracted the course files into and run: 
```
npm install
```
This will install the required node modules for use by the framework's build tools.

### Build and run the course

The final step is to build your standalone course, and run a local web server for viewing it. To do this, run the following commands:
```
grunt build
grunt server
```
This should open a new web page automatically. If not, point your browser to: [http://localhost:9001/](http://localhost:9001/).

*See [Compiling, testing and deploying your Adapt course](https://github.com/adaptlearning/adapt_framework/wiki/Compiling,-testing-and-deploying-your-Adapt-course) for more details on using Adapt's build tools.*  
