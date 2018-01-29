## Prepare your system
Please, **bring your own laptop** 💻 and install the **Virtual Machine** we prepared for the course to let you get involved in the _hands-on_ sessions.

### Download our Virtual Machine
We have made available a **Ubuntu VM** 📀

- Download and install _either one_ of the following two virtualization software:
  - [**VirtualBox**](https://www.virtualbox.org/wiki/Downloads) (free)
    - We recommend to always install the latest version of VirtualBox.
      - For Linux OSs, please use the official Oracle packages and repositories detailed [here](https://www.virtualbox.org/wiki/Linux_Downloads).
        - For Debian/Ubuntu distributions, here are the commands to install the latest versions of VirtualBox using the official repositories:
        ```sh
        $ sudo add-apt-repository "deb https://download.virtualbox.org/virtualbox/debian `lsb_release -cs` contrib"
        $ wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
        $ wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
        $ sudo apt-get update
        $ sudo apt-get install virtualbox-5.2
        # If the installation doesn't install / update kernel modules with dkms, execute:
        $ sudo vboxconfig
        ```
  - [**VMWare Player**](http://www.vmware.com/products/player/playerpro-evaluation.html) (available with educational discount)
- Download our **VM** from [**Figshare**](). :x: FIXME
  - The VM is archived within **multiple ZIP files**. Use your preferred tool to unpack the VM like, e.g., [_7zip_](http://www.7-zip.org/download.html).
- Import the VM with either:
  - **VirtualBox** with the "File --> Import Appliance" menu option, and during the import process:
    - install the [_Oracle VM VirtualBox Extension Pack_](https://www.virtualbox.org/wiki/Downloads) to have additional hardware support on the VM;
    - installation of _VirtualBox Guest Additions_ is **not** mandatory: it improves VM usability with the host OS but, may break some 3D graphic applications. We suggest not to install it unless strictly necessary, please use the one provided within the VM and placed in `~/icub/Desktop`.
  - **VMWare Player**, during import process:
    - you may be asked to _relax_ some constraints on the _OVA/OVF_ format, click **retry**;
    - you may be asked to install _VMWare Tools_, click **yes**;
    - once installed, you may need to adjust the VM screen resolution;
  - [**Parallels on OSX**](https://www.parallels.com/it/products/desktop), if you truly madly and deeply need to use the VM on OSX you will need to do a few things. Currently, conversion directly from _OVA/OVF_ is not supported by Parallels Desktop, one needs then to:
  Download the [**ovftool**](https://code.vmware.com/tool/ovf/4.1.0) from `VMWare` official site and install it on your mac. Once you have it installed, run the following command on the **Terminal**:
    ```
    /Applications/VMware\ OVF\ Tool/ovftool --lax VM_NAME.ova VM_EPR.vmx
    ```
    **NOTE** You need to specify the exact path to `.ova file` instead of `VM_NAME.ova`. The best way is to simply     Drag'n'Drop the _OVA_ file in the Terminal window after --lax (leaving a space between --lax /path).

    Open **Parallels Desktop** (in the Applications folder) and choose **File** > **Open**.
    Select the `.vmx` file you want to `import`, then click **Open**.

- Reserve at least **4096 MB** of memory for the VM (required mainly for running Gazebo/RViz).
- We also suggest you reserve some Video RAM to smooth out your UX with GUIs. This depends on your system availability, hence there is no recommended size for it.

- VM's **credentials** are:

   | login | password |
   | :---: | :---: |
   | **icub** | **icub** |

- Let's configure [**git**](https://git-scm.com) on your machine. If you have already performed the following steps, you can jump over:
```sh
$ git config --global user.name "firstname lastname"
$ git config --global user.email "valid email"
$ git config --global color.pager true
$ git config --global color.ui auto
$ git config --global push.default upstream
```
- Activate the MATLAB installation.
You have to create a Mathwork account and require a trial license of Matlab/Simulink (visit this [**link**](https://it.mathworks.com/programs/trials/trial_request.html?prodcode=SL)).

Once you obtained your trial license, you can launch the installer already downloaded in the VM:
```sh
$ sudo ~/Downloads/matlab_R2017b_glnxa64/install
```
and follow the instructions. More details can be found in our [**quick guide**](How-to-prepare-your-system#matlabsimulink).
Open Matlab to check that the license has been correctly activated.

⚠️ Because of the need to activate Matlab on a person-basis, you have to finalize the installation of `codyco-superbuild` now. To do so, open the terminal, move to the `codyco-superbuild` build directory:
```sh
$ cd $ROBOT_CODE/codyco-superbuild/build
```
update the CMake configuration:
```sh
$ cmake . -DCODYCO_USES_MATLAB:BOOL=ON
```
and finally, compile the code:
```sh
$ make
```

## Test your installation
Set your namespace to prevent a clash with other students when connected to the same network:
```sh
$ yarp namespace /<your-github-username>
```
Launch the yarp name server for the first time
```sh
$ yarpserver --write
```
Open up a new console and run the first check:
```sh
$ yarp check
```
expecting as the final result the string: "***YARP seems okay!***".

Proceed with a more complete demo:
```sh
$ git clone https://github.com/vvv-school/tutorial_cartesian-interface.git
$ cd tutorial_cartesian-interface/smoke-test
$ ./test.sh
```
getting the outcome below :tada:

![animation](https://github.com/vvv-school/tutorial_cartesian-interface/blob/master/misc/output.gif)

## Problems?
🤔 Should you experience any problem, don't hesitate to contact us by posting to our 👋 [**Q&A** system](https://github.com/vvv-school/vvv18/issues/1).

## Gear up
In view of attending the school, there might be still some time you want to exploit to gear up, especially if you feel you can improve your pace at the school by taking some refresher training. Don't worry though, we're going to cover most of the following points together (some are considered prerequisites, e.g. Linux, C++):

- [Ubuntu: A beginner's Guide](http://www.makeuseof.com/tag/ubuntu-an-absolute-beginners-guide).
- [Ubuntu: Master the command line](http://ryanstutorials.net/linuxtutorial/commandline.php).
- [Tutorial on C++](http://www.cplusplus.com/doc/tutorial).
- [Guidelines to maintain better code](https://bettercodehub.com).
- [Learning Git](http://learngitbranching.js.org).
- [Try Git](https://try.github.io/levels/1/challenges/1).
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf).
- [Interactive Git Cheat Sheet](http://ndpsoftware.com/git-cheatsheet.html).
- [The complete guide to Git](https://git-scm.com/doc).
- [Hello World in GitHub](https://guides.github.com/activities/hello-world).
- [Git and GitHub learning resources](https://help.github.com/articles/git-and-github-learning-resources).
- [CMake](https://cgold.readthedocs.io/en/latest/overview.html).
- [Yarp](http://www.yarp.it/tutorials.html).
- [iCub](http://wiki.icub.org/iCub/main/dox/html/icub_tutorials.html).

#### A.O.B.
- How to trim (survive) [GitHub notifications](https://help.github.com/articles/managing-notifications) 🔔. Disabling them all is not an option 😏. In short, you can subscribe/unsubscribe to conversations in multiple ways, the most relevant being [per **repository**](https://help.github.com/articles/unwatching-repositories) or [per **issue**](https://help.github.com/articles/unsubscribing-from-conversations).
- We have also an active community on [![iCub Research](http://ssl.gstatic.com/images/icons/gplus-32.png)](https://plus.google.com/u/0/communities/116897884020660435466?prsrc=3) you might want to subscribe to 😛.
