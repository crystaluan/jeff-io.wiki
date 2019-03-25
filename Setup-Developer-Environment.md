# Setting up Visual Studio Code

> Tutorial created by Chris Ikongo

## Download and Install Visual Studio Code

Download the latest version of Visual Studio [here](https://code.visualstudio.com/download) for your respective operating system. 

## Add Extensions

When Visual Studio Code launches, you will see all of the options on the side of the screen. This button is known as the extension button where you can find plugins that work with Visual Studio Code.

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/setup1.png)

The main extension we will be using is known as the "Arduino" extension. Searching "Arduino" you will find the following result:

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/setup2.png)

Click the **install** button, then the **reload** button when it's finished.

## Clone the Repository

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/setup3.png)

1. Click the gear icon at the bottom left of the screen.
2. In the context menu, select "Command Pallete".
3. At the top of your screen type: "Clone", you should see "Git: Clone" appear.
4. When asked for the URL, enter: https://gitlab.com/6bits/wro-robot.git

> If you do not see this option, make sure you have Git for Windows installed. Go [here](https://git-scm.com/download/win) to download and install git for windows. Mac/Linux already has git installed by default. 

5. It will then ask where you would like place the clone repo. Select anywhere on your computer.
6. It will then ask for your username. Example, my GitLab username is: brandonandre. (I'm not sure if you can enter an email)
7. It will then ask for a password. Example, my GitLab password is ... hold on I probably should not give this out.

> HTTP Basic: Access denied and fatal Authentication issue? Go to Windows Credential Manager (press Windows Key and type 'credential') to edit the git entry under Windows Credentials. Replace old password with the new one. Go to step 1.

8. Visual Studio will ask if you would like to open up the repo you just cloned. Select Yes.

## How do I reopen the Repository?

Since you have cloned it to a location on your computer, you can just go to File > Open Folder and select the folder that you cloned.