# Why JarBox
The main purpose that aimed this project is to support 
- portable data
...

# How JarBox works
JarBox is an "enhanced jar" that extract itself into user temporary folder and then execute a job (if it is installed). After job terminates its work JarBox builds a new jar with the updated content and finally launches Charun, the native tool that substitutes the old jar with new one.
So for each execution the original jar can be updated with data produced by job.

# Components

## Objects
### JarBox
### Identity
### Params
### Context
### Content

# JarBox file system
## Job
A job is a executable jar "installed" into JarBox.

### A sample job: More italians!
### Workspace
## Context
## Charun
## Other...
META-INF and claudiosoft folders includes Maven metadata and bytecode.


## Class diagram
![uml](https://raw.githubusercontent.com/claudio-tortorelli/JarBox/main/JarBox/uml/uml.png)

# Execution flow
1. Start JarBox 
2. Setup
- Test if another instance of the same JarBox was started before
- Parse command line parameters
- Setup the logger
3. Extract the jar content to temporary folder 
4. Apply the parsed command line parameters or commands
5. Start the installed job (if present)
- Job can read, generate or update data into workspace
6. Wait for job end 
7. Build the new jar with updated content
8. Invoke Charun to substitute old jar with new
9. Close and remove all temporary resources 

# Unit test 
## Blackbox
## Performances
