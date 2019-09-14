Welcome to the org.hl7.fhir.core wiki!

# Setting up an Eclipse Build Environment

Prerequisite:

* Have this project checked out on your workstation via git: git@github.com:hapifhir/org.hl7.fhir.core.git
   * It is highly recommended to check out using git, as opposed to downloading the sources as a zip file. This project changes quickly and frequently, and it is a painful exercize trying to use the zip file.

Steps:

* Download an Eclipse installer from https://www.eclipse.org/downloads/
* Install **Eclipse IDE for Java Developers**
* Launch Eclipse
* When the welcome screen opens, select **Import Existing Projects**. 
   * If you don't get a welcome screen when you launch eclipse, you can also do the following:
      * File -> Import...
      * General -> Existing Projects into Workspace 
* Select the following options:
   * Under **Select Root Directory**, pick the `org.hl7.fhir.core` directory (the root of the project)
   * Check off "Search for nested projects"
   * Do not check off "Copy projects into workspace"
* Click finish


