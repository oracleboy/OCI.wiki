## Resizing Block Volumes

1. Go to the storage in block volume window check the size of it and click on edit.

<img width="1263" height="347" alt="image" src="https://github.com/user-attachments/assets/df6475dc-1791-4e62-b0c0-44abd4e28e75" />
<img width="1278" height="110" alt="image" src="https://github.com/user-attachments/assets/8a0250da-ba1e-45a4-b2d9-cbe4846a97b5" />


2. Fill the size and click on Update

<img width="1019" height="449" alt="image" src="https://github.com/user-attachments/assets/0967ddc9-858a-47bf-9dd7-74b8437a5f43" />


3. Copy the resize block volume command in the pytty and run it

<img width="902" height="395" alt="image" src="https://github.com/user-attachments/assets/3e1e4611-99b1-4cff-a4b0-3ac65d3e073e" />


4. login to putty and run lsblk and df -h command and you will see new updated size.

<img width="770" height="289" alt="image" src="https://github.com/user-attachments/assets/205072f3-a0e1-476c-a4be-ad3ad6985c3a" />


5. So in the next step we have to run two command with some modifications and rescan it and run it one by one, so we have to create partions with use of the commands mention below
 
1st command - sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
2nd command - echo "1" | sudo tee /sys/class/block/sdb/device/rescan

<img width="667" height="116" alt="image" src="https://github.com/user-attachments/assets/e3e5852c-32bb-4005-ace4-25154e096ffd" />


6. To check the block volume size changes by using lsblk

<img width="488" height="195" alt="image" src="https://github.com/user-attachments/assets/690dc588-9f24-4be1-9da6-5674d910eb22" />


7. For checking the existing partition size we have to run command mention below and it will show there no increase in the partition size.

To Use Command - sudo parted /dev/sdb print

<img width="496" height="171" alt="image" src="https://github.com/user-attachments/assets/ed9f9948-ee0d-4f31-a701-6339c7275c81" />


8. Increase partition size run command - sudo growpart /dev/sdb 1 it will shows old and new size both.

<img width="845" height="86" alt="image" src="https://github.com/user-attachments/assets/7f074e76-cd94-4fc7-9d6c-7ddb0fb9a5c1" />


9. To check the size of partition Run command - sudo parted /dev/sdb print

<img width="531" height="146" alt="image" src="https://github.com/user-attachments/assets/4bc76fdf-0375-42ef-b5fa-866b39a1c3c5" />


10. To check the size run command lsblk.

<img width="480" height="178" alt="image" src="https://github.com/user-attachments/assets/7d0e067c-6c91-4f8e-a79f-4da31d056ec5" />


11. To check logical volume information run command - lvdisplay -am /dev/mapper/vg_u01-lv_u01

<img width="572" height="350" alt="image" src="https://github.com/user-attachments/assets/5b265df0-c620-4728-9432-d9b83c412bf8" />

Logical Volume size still showing 50 gb.


12.  Resize the Physical Volume Run command - pvresize /dev/sdb1

<img width="657" height="64" alt="image" src="https://github.com/user-attachments/assets/ed590d99-a382-42e8-b724-af1fd37d26ae" />


13. To check Physical Volume Information Command - pvdisplay /dev/sdb1

<img width="537" height="199" alt="image" src="https://github.com/user-attachments/assets/31163298-97a2-4f71-89d0-31c00dd20a7d" />


14. To check Volume Group Information Run command - vgdisplay vg_u01

<img width="637" height="320" alt="image" src="https://github.com/user-attachments/assets/6e95ed57-59e3-4c80-aebe-f4a8bc6f6b79" />


15.  Extend the Logical Volume size Run Command - lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01

<img width="1237" height="147" alt="image" src="https://github.com/user-attachments/assets/4fccce71-5d76-4e2d-a86a-bf16d9c0ab56" />


16. To Cheak file system run command df -h

<img width="626" height="191" alt="image" src="https://github.com/user-attachments/assets/48210e5a-34e0-4a3b-bffc-81e43659c658" />


17. Resize the Filesystem

Run command - resize2fs /dev/mapper/vg_u01-lv_u01

<img width="646" height="72" alt="image" src="https://github.com/user-attachments/assets/5328839c-0a28-4215-8921-d0e012cd1ff9" />


18. To check final size of the block volume by using lsblk

<img width="536" height="178" alt="image" src="https://github.com/user-attachments/assets/6e319241-7b94-499d-abad-63c8f794230a" />













 








