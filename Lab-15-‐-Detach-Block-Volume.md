## Detach Block Volume

1. Check disc and filesystem Information before detaching block volume Command - lsblk

<img width="536" height="178" alt="image" src="https://github.com/user-attachments/assets/08875ad0-1c86-477a-928f-dd8945985447" />


2. Adding test file in u01 folder and mount it to u0 use command - du -sh /u01

<img width="309" height="51" alt="image" src="https://github.com/user-attachments/assets/797323d1-3f71-4429-b04c-df4e59b86e71" />

then use command - df -h

<img width="660" height="217" alt="image" src="https://github.com/user-attachments/assets/a095ca57-157e-4c3e-8db3-57f2bd3c946f" />


3. Unmount logical volume from folder u01 command - umount /u01 To check unmounted or not run command lsbl and df -h

<img width="714" height="378" alt="image" src="https://github.com/user-attachments/assets/76ffb8a5-8d82-4a3f-8a39-4bbe5aeb7a68" />


4. Copy the disconnect command from console and run in putty Pathway - Compute - instances - click on running server - storage - block volume - iSCSI command ^ information - copy disconnect command

<img width="1279" height="414" alt="image" src="https://github.com/user-attachments/assets/5aa03056-5d94-4763-acd4-47fa935f95f0" />

<img width="1007" height="301" alt="image" src="https://github.com/user-attachments/assets/5945848a-559a-4647-842d-f44eb79604ca" />

<img width="1019" height="280" alt="image" src="https://github.com/user-attachments/assets/b0bac57a-4b47-4a5a-8c32-3b0acd0828e5" />

<img width="1150" height="124" alt="image" src="https://github.com/user-attachments/assets/a031b435-8204-4ba3-869c-5539f93d4232" />


5. Again run lsblk command to verify that it is removed from block volume Command - lsblk

<img width="470" height="167" alt="image" src="https://github.com/user-attachments/assets/32a1096b-8ad6-48a6-8a81-7fa0133ecf84" />


6. Remove the associated line with block volume from fstab

Command used - vi /etc/fstab

<img width="885" height="634" alt="image" src="https://github.com/user-attachments/assets/31f16677-1cb9-46ad-b451-7ce0c9e081cc" />


7.  Detach block volume from console pathway - go to attached block volume - click on three dots - click on detach

<img width="1119" height="430" alt="image" src="https://github.com/user-attachments/assets/3d55a31d-8ce1-4565-85a5-e518ce8177ae" />
<img width="628" height="345" alt="image" src="https://github.com/user-attachments/assets/24203a82-6d94-48f7-96df-2249324d0304" />
<img width="999" height="438" alt="image" src="https://github.com/user-attachments/assets/58161e97-4fdc-4faa-a0c7-c0375a427dbf" />


