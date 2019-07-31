# Where does this come from? (WARNING: A lot of text)
I am actually using [Putty](https://www.putty.org/) a lot to setup and manage servers over SSH (Somehow I never really liked using GUI for server management). Since I am using different linux distributions and setting up a lot of different technologies I have to remember a lot of commands only specific to a special setup or a specific distribution. Additionally of course log in user names, passwords, and and and. Now at some point you need a setup again that you did before and try to remember and loose a lot of time there. One would mention here that this is what a personal wiki is for and he would be right. I am using personal wikis a lot and they sure make it more easy since working installation instructions I can trust are collected there and they do save a lot of time. Additionally there are password managers, bash scripts and a lot more that make the server administration way more comfortable. But even though setting up specific technologies the first time or creating bash scripts and personal wikis to save time on the second cycle feels only like a workaround in a time where everyone is trying to connect and help other people as much as possible in technical matters. Additionally all those scripts only work when executed on the host which sometimes can be a little bit more work.
A lot of posts and tutorials exist that try to help other people with technological issues and steps or give tips how to make a technology more secure.
What if it would be possible to create a shell that would understand 'normal' language and that is intelligent enpugh to help me with most of the known issues in the internet. Setting up stuff is a very gould example

# First steps
A lot of different subjects need to be addressed to get a first version running.
As a first step a simple windows console with a working SSH connection will do.

## The shell/bash/console (What is the right term by the way?)
### Basing on PuTTY?
I first thought it would be a good idea to base on the PuTTY project since it contains all features that are relevant in the first place and the license would fit to the project...
After downloading the project and compiling the project (which works fine with Visual Studio 2019 (the VS2012 folder)) I realized that it would be much more complicated to transform the C code from PuTTY into something useable than simply rewriting the small pack of functions I need on my own in C#. Therefore I removed the Putty project again from the repository.
### Using Shell as control in Windows GUI?
To be able to create a slightly more complex user interface I wanted to use a control that emulates a shell. This way I could simply create more than one shell in a single GUI Window. But checking on different projects I could not find anything that would fit to C#, VisualStudio and License conditions. I still like the idea but I don't want to loose to much time there. So for now I will try a different approach and run every shell in a separate process. I will try to control the window instead and create kind of a multiwindow single instance feeling. Lets see how good this works...

### Working on a simple shell
After thinking about some options I decided to give it a try to create an ssh shell console in C# myself. How hard could this get?