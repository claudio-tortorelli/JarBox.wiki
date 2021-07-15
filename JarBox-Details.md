# Why JarBox
I developed JarBox thinking to limits and conflicts imposed by process tools evolving around the data. Imagine a text document which final state cannot be predicted (like a diary): in this scenario the content is more important than means by which it is made, anyways editing the text with different tools over time needs (at least) some format convertions. JarBox takes the data and binds them to the tool that processes it. The bundle become portable and system independant. The content gets priority on the process tool and is possible to plan future output upgrades starting from the same content.

# How JarBox works
JarBox is an "enhanced jar" that extract itself into user temporary folder and then execute a job (if it is installed). After job terminates its work, JarBox builds a new jar with the updated content and finally launches Charun, the native tool that substitutes the old jar with new one.
So for each execution the original jar can be updated with data produced by job.
While JarBox is exploded to temp folder all involved data are locked to avoid accidentally deletion by other processes. The only exception is the "workspace" folder, where job can generate, edit or delete data. 

## Flow
1. Start JarBox (double click or java -jar...)
2. Setup phase
- Test if another instance of the same JarBox was started before
- Parse command line parameters
- Setup the logger
3. Extract the jar content to temporary folder and lock it
4. Apply to context and workspace the parsed command line parameters 
5. Start the installed job (if present)
- Job can read, generate or update data into workspace
6. Wait for job end 
7. Build the new jar with updated content from temporary folder
8. Invoke Charun to substitute old jar with new one
9. Release and remove all temporary resources 

# Components
JarBox is mainly composed by following classes

- <b>JarBox</b>: it is the main object. Includes the entry point and directs all flow steps.
- <b>Identity</b>: static object that supplies all information about JarBox identity itself
- <b>Params</b>: static bean to store and get command line parameters, needed to control and modify JarBox content
- <b>Content</b>: it represents the JarBox content like a list of entries (locked or not). Each content entry is a file or a folder inside the temporary folder
- <b>Context</b>: it is a particular content entry that acts like a wrapper of the context file. 

## Class diagram
![uml](https://raw.githubusercontent.com/claudio-tortorelli/JarBox/main/JarBox/uml/uml.png)

# JarBox internal folders
## Job
The Job folder includes the job jar. A job is a executable jar "installed" into JarBox. It is extracted and executed with parameters every time JarBox is launched. The Job can have its own dependencies but it must refers to the workspace subfolder for any persistent data.

<h4>A sample job: More italians!</h4>
Inside the project you can find a sample job named "More Italians". It geneates a random name and add it to an anagraphic list. It can optionally show the name into a swing message box. You can play installing it into the JarBox.jar

### Workspace
The workspace is the subfolder where job input/output can be placed. 

## Context
The context folder includes data needed by JarBox to mantains its status (for instance execution counter and job installation status). Moreover the context.txt is aimed to store parameters and environments variable to be passed to Job process.

## Charun
Charun is a C native tool invoked by JarBox. It substitutes the original JarBox jar with the new one built after job execution.
Since is C, it can be built against several platforms to support different O.S.

Charun is inspired by etruscan daemon that leaded the souls of the dead to the afterlife 

![Charun](https://raw.githubusercontent.com/claudio-tortorelli/JarBox/main/charun/image/charun.jpg)

> Charun - Tomba François in Vulci

## Other...
META-INF and claudiosoft folders includes manifest, Maven metadata and bytecode.

# Test and trial
## Unit test 
The JarBox project includes some unit tests. They can be used to have a overview of features too.
Tests are done installing MoreItalians job.
- <b>Blackbox</b>: Blackbox test sequence verify all command line parameters.
- <b>Performances</b>: Performance tests check JarBox executions time under different payload size.

## An "Hello World!" step by step
1. clone and build the full project
2. open a terminal and enter inside the main project folder (e.g. c:\github\JarBox)
3. enter `java -jar .\JarBox\target\JarBox-1.0.0-SNAPSHOT.jar [sj]install=.\MoreItalians\target\MoreItalians.zip [sj]main=MoreItalians-1.0.0-SNAPSHOT.jar`
4. now the JarBox inside target folder was loaded with MoreItalians job, it is started and you can see the new italian it produced

![sample](https://raw.githubusercontent.com/claudio-tortorelli/JarBox/main/MoreItalians/image/sample.jpg)

