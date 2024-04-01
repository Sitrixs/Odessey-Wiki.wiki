Okay folks, to get the spawn menu running in game you will need to do a bit of tech wizardry.

To accomplish this you will  required to remove some lines from the **init.c** file located in your mpmissions/myMission folder.

yours might look something like this.

![[Pasted image 20240401212027.png]]
![Pasted image 20240401212027](https://github.com/Sitrixs/Odessy-Wiki/assets/162733237/3ddef93e-98c4-4f6c-a676-ef342d3511ac)

Access your mission folder and find that **Init.c** file and crack it open.
![[Pasted image 20240401212132.png]]
![Pasted image 20240401212132](https://github.com/Sitrixs/Odessy-Wiki/assets/162733237/6bbbbfd5-8f6a-4e80-8dd9-94045bcc7ae3)


In it look at the code from line 55 up to line 98 and remove the command "StartingEquipSetup".
Example
![[Pasted image 20240401212632.png]]
![Pasted image 20240401212632](https://github.com/Sitrixs/Odessy-Wiki/assets/162733237/4ee62e0c-257c-4f31-98a2-e90a31098c5e)

If you won't do this step, the result will be is that you won't see the spawner menu upon respawn of your character.
So if this is the issue you are having on your server, then that is why.
So simply delete this command, saved the file and close it.
You are ready to boot your server.

