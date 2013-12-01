The purpose of this document is to guide a developer on how to configure, build and test the Active Forums project.  It makes the assumption that you have a version of Visual Studio 2012 and a basic knowledge Git/GitHub.

###Step 1: Install DotNetNuke 7.x###

If you don't already have a development instance of DotNetNuke 7.x installed on your system, you will need to set one up.  Active Forums is currently compiled against the [DNN v7.0.0](https://dotnetnuke.codeplex.com/releases/view/97017) binaries.  If you have a later version of DNN installed, that will work as well, but you will need a copy of the 7.0.0 binaries (dll's) for use as references.  This will be covered more in step 6.

###Step 2: Install the Latest Active Forum Package###

Download the latest Active Forums install package from the [releases page](https://github.com/jbrunken/ActiveForums/releases) and install it into your development instance.   The purpose of this step is simply to install the Active Forums objects into your DNN database.   After you've completed the install, go ahead and delete the "ActiveForums" directory from [DNN Root]/DesktopModules/.  We'll recreate this directory in step 5. 

###Step 3: Install Git###

Next, make sure you have Git installed on your development machine. Git for windows is all that is really required, but other files linked below can be helpful too.

* [Git for Windows (Command line tools)](http://msysgit.github.io/)
* [GitHub for Windows (GUI)](http://windows.github.com/)
* [Visual Studio Tools for Git (VS Plugin)](http://visualstudiogallery.msdn.microsoft.com/abafc7d6-dcaa-40f4-8a5e-d6724bdb980c)

###Step 4: Create Your Own Fork of the Active Forums Repository###

If you haven't already done so, create an account on GitHub and get your security keys established.  The GitHub for Windows tool linked above provides a very easy way to do this if you're new to Git.  It will automatically generate your security key and associated it with your account.  You can also use it to configure your Git preferneces.

Once you're logged into GitHub, visit the [Active Forums Repository](https://github.com/jbrunken/ActiveForums) and click on the "Fork" button and follow the steps to create your own fork of the project. Once you've created your fork, make note of the clone url displayed in the right hand column on GitHub.  You'll need this in the next step.

###Step 5: Clone the Fork to Your Local Repository.###

Using Git Bash (or any other command window that supports git), change to your [DNN Root]/DesktopModules/.  

**Note:** If you didn't delete the ActiveForums directory in step 2, do so now. The clone command will fail if the ActiveForums directory already exists.

Clone your fork using the following command (updated with your own username).

```shell
git clone git@github.com:YourGitUsername/ActiveForums.git
```

At this point, you should have a new ActiveForum directory that contains all of the source files including the Visual Studio project and solution files.

**Note:** For more information on the Active Forums branching strategy, please see the [[Active Forums Contributors Guide|Active-Forums-Contributors-Guide]]

###Step 6: Configure Your Project References ###

Open Visual Studio and load the Active Forums solution contained in the [DNN Root]/DesktopModules/ActiveForums directory. 

One the project has loaded, open the solution explorer window and right click on "References" under the ActiveForums project.  You will need to add a reference to each of the following files. 

* ClientDependency.Core.dll
* DotNetNuke.dll
* DotNetNuke.Web.dll
* DotNetNuke.Web.Client.dll
* DotNetNuke.WebControls.dll
* DotNetNuke.WebUtility.dll
* Microsoft.ApplicationBlocks.Data.dll
* Microsoft.Web.Helpers.dll
* Microsoft.Web.Infrastructure.dll
* Telerik.Web.UI.dll

**Note:** You will find the dll files in [DNN Root]/bin.  If your DNN development instance is later than version 7.0.0, you should download version 7.0.0 install package and extract the DLL files from the bin directory that it contains.

**Tip:**  You may want to copy the all of the files from the bin directory into a separate directory tree used specifically for references.  For example: c:/dotnetnuke/references/7.0.0.   Using this method, you can upgrade your development instance to whatever version of DNN you like, but still have the Active Forums project build against the required 7.0.0 dll files.

###Step 7: Setup Your Build Target###

Now you need to configure the project so that when you build, the Active Forum dll files are placed into the bin directory of your DNN development instance.

In the solution explorer, right click on the "ActiveForums" project and select "Properties".  This should bring up the properties page for the project.   Click on the "build" tab.  Toward the bottom of the build tab you will see a section titled "Output".   Set the Output path to point to your development instances bin directory.  The correct value should be "..\\..\bin\".

###Step 8: Building Active Forums###

At this point, you should be able to successfully build the Active Forums project and use it within your DNN development instance. You will notice that the project has "Debug" and "Release" configurations defined.

If you wish to debug the project, select the "Debug" configuration and then select "Build Solution" from the "Build" menu.   Once the project has build successfully, you must attach the debugger to the IIS worker process.  To do this, click the "Debug" menu and select "Attach to Process". This will bring up the process selection dialog.  Make sure the "Show processes from all users" checked and select the "w3wp.exe" process.  Click the "Attach" button and follow the prompts to complete the attachment process.

Once you have successfully attached to the process, you will be able to debug the code using breakpoints, etc.  Once you are done debugging, click the "Stop Debugging" button.  Rebuilding the code will also stop the debugging process.

In some cases, you may want to build the Active Forums installation package so you can do a test install in another DNN instance.   To do this, select the "Release" configuration then rebuild the solution.   Once the solution has been successfully built, you should find a new installation package in the [DNNRoot]/DesktopModules/ActiveForums/packages directory.   

##Have Questions?##

If you have questions about the setup process, please review the [Active Forums Development Environment Setup Thread](https://github.com/jbrunken/ActiveForums/issues/14).  If your question is not already covered, please add it.

