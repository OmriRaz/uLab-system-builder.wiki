## **Using the µLab Project Generator**

the µLab Project Generator is an open source software, used to generate project settings and pin assignments for the µLab FPGA Development boards.  
The software is currently not available in a precompiled executable, but it will be available soon.  

For those who are interested in using the Beta Project Generator, all of the project's files which are needed to build the projects are available in the [Github repository](https://github.com/OmriRaz/uLab-system-builder).  
To run the software, download the Visual studio IDE for .NET development and open the `.sln` file. 

after opening the project and starting it, you'll see the main window of the software, which contains 4 sections:
  1. Onboard peripheral view
  2. Project Name input
  3. Onboard peripheral selection
  4. Generate button

* The first section (Onboard peripheral view) shows the selected onboard peripherals (Switches, LEDs, GPIOs, etc...)  
* The second section is the name input for the project. The files will be created according to it. The name can't contain any special characters or numbers in the first character of the name.
* The third section contains the selection checkboxes for the onboard peripherals.
* The fourth section contains the Generate button, which will open the file explorer (allows you to choose the directory of the generated project)


 

