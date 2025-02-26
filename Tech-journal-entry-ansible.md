What I found difficult:
Having to install an open SSH server on both wks01 and mgmt01. At first, there was an attempt to install them manually  with the installation command Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0. But the output showed an error effectively saying it didn't recognize openssh. I copied and pasted the command into perplexity, and it recommended that I use this command instead: Get-WindowsCapability -Online -Name open* | Add-WindowsCapability -Online. Which downloaded openssh on mgmt01, allowing the command on wks01, and allowing me to progress further in the assignment. 

Another difficult task was Deliverable 13. The first attempt, instead of installing Chocolatey, 7zip, firefox, and Notepadplusplus errored with, “failed to find choco.exe; make sure it is added to the PATH or the env var 'ChocolateyInstall'.” In order to complete the assignment, I followed the instructions found here to install chocolatey: https://docs.chocolatey.org/en-us/choco/setup/, which allowed me to complete the deliverable and download 7zip,firefox, and notepadplusplus. 


What went well:
Doing SSH logins from the controller to the wks01 and mgmt01 and editing the inventory.txt to include them. It was easier to implement than the other instructions in the lab because it was straightforward and easy to understand. Furthermore, there weren't any issues with the commands written on the document, which made it less of a headache than other parts of the lab. I also was able to set up the 3 linux machines pretty easy by now. 

What I found interesting was how Webmin could be used to manage the VMS and look for any discrepancies. It reminds me of Elk Stack because both their interfaces are primarily used to manage systems, but Elk Stack is more geared toward cybersecurity management than Webmin, whose purpose is aligned with computer management and is used to automate certain functions. Ansible with a gui. 

