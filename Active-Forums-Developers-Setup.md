The purpose of this document is to guide a developer on how to configure, build and test the Active Forums project.  It makes the assumption that you have a version of Visual Studio 2012 and a basic knowledge of how to program in C#/ASP.NET.

##Setting Up Your Development Environment##

###Step 1: Install DotNetNuke 7.x###

If you don't already have a development instance of DotNetNuke 7.x installed on your system.  Active Forums is currently compiled against the [DNN v7.0.0](https://dotnetnuke.codeplex.com/releases/view/97017) binaries.  If you have a later version of DNN installed, that will work as well, but you will need a copy of the 7.0.0 binaries (dll's) for use as references.  This will be covered more in step 6.

###Step 2: Install the Latest Active Forum Package###

Download the latest Active Forums install package from the [releases page](https://github.com/jbrunken/ActiveForums/releases) and install it into your development instance.   The purpose of this step is simply to install the Active Forums objects into your DNN database.   After you've completed the install, go ahead and delete the "ActiveForums" directory from [DNN Root]/DesktopModules/.  We'll recreate this directory in step 5. 

###Step 3: Install Git###

Next, make sure you have Git installed on your development machine. Git for windows is all that is really required, but other files linked below can be helpful too.

* [Git for Windows (Command line tools)](http://msysgit.github.io/)
* [GitHub for Windows (GUI)](http://windows.github.com/)
* [Visual Studio Tools for Git (VS Plugin)](http://visualstudiogallery.msdn.microsoft.com/abafc7d6-dcaa-40f4-8a5e-d6724bdb980c)

###Step 4: Create Your Own Fork of the Active Forums Repository###

If you haven't already done so, create an account on GitHub and get your security keys established.  The GitHub for Windows tool linked above provides a very easy way to do this if you're new to Git.  It will automatically generate your security key and associated it with your account.  You can also use it to configure your Git preferneces.

Once you're logged into GitHub, visit the [Active Forums Repository](https://github.com/jbrunken/ActiveForums) and click on the "Fork" button and follow the steps to create your own fork of the project.

Once you've created your fork, make note of the clone url displayed in the right hand column on GitHub.  You'll need this in the next step.

###Step 5: Clone Your Fork to Your Local Repository.###

Using Git Bash (or any other command window that supports git), change to your [DNN Root]/DesktopModules/.  

_Note: If you didn't delete the ActiveForums directory in step 2, do so now_. 

Clone your fork using the following command:  git clone [YOUR CLONE URL] ActiveForums

At this point, you should have a new ActiveForum directory that contains all of the source files including the Visual Studio project and solution files.

###Step 6: Configure Your Visual Studio Project###

Open the Active Forums Solution file.  There are 2 things you will need to configure before you can build the project:

Setup your project references - If you are using a version of DNN later than version 7.0.0, you will need to get a copy of the 7.0.0 dll files for use as references.   It's helpful to put all of these files into a directory called ActiveForumReferences.  This way you can upgrade your DNN instance without changing your references.   Here is the list of references you will need to add:

* ref
* ref
* ref

Setup your build target -

###Step 7: Build Active Forums###

At this point, you should be able to successfully build the Active Forums project and use it within your DNN development instance.

##Building and Debugging##
