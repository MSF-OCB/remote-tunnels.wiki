To make your NixOS VM automatic start every time laptop is restarting you will have to follow below simple three steps.

1.	CTRL+R type shell:startup 
2.	In startup folder create new text document and named that to VM_Name.bat
3.	Right click on BAT file and put “C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" startvm bevm018 --type headless    (bevm018 is the name of the VM)
