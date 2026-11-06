# Create Block volume with Backup

1. In the navigation menu click on the storage option and in that click on block storage.

<img width="1254" height="509" alt="image" src="https://github.com/user-attachments/assets/0e139f89-852e-4bf5-8939-fcc09c8e04db" />


2. while creating the block volumes always choose the compute and storage compartment and click on create block volume option.

<img width="1279" height="478" alt="image" src="https://github.com/user-attachments/assets/2701d1bf-ef9a-407f-9f65-3610df8c2b5a" />


3. In the the create block volume option fill out the name and select compute and storage compartment and choose the volume size as per your need.

<img width="894" height="377" alt="image" src="https://github.com/user-attachments/assets/f6cfbb08-5b78-41f5-9c20-e25dcf6cc017" />
<img width="897" height="285" alt="image" src="https://github.com/user-attachments/assets/72215f63-34f6-49e2-97e4-5c26d6690eec" />


4. scroll down to backup policies select the backup policy compartment and there is 3 options to choose in the backup policy section they are gold,silver,bronze Bronze- data backup of data once in a month , silver- backup of data weekly and mopnthly basis Gold- backup of data monthly,weekly and daily basis. if you choose the gold option you can never loose your data and selection of policy is based on which type of data you have.

<img width="1278" height="399" alt="image" src="https://github.com/user-attachments/assets/22975371-5151-41c7-b1e6-fdc4b377aa2c" />

5. In Volume encryption there are two options first one is oracle managed keys and second one is customer managed keys so currently we have to choose oracle managed keys and then click on create block volume option.

<img width="1279" height="457" alt="image" src="https://github.com/user-attachments/assets/a2225663-fa42-4692-b8a4-ce1e7a9eefa7" />


6. Verify details you have selected for block volume such as AD, Compartment, OCID, size etc.

<img width="1262" height="525" alt="image" src="https://github.com/user-attachments/assets/00f7da5e-74c9-40a2-a202-7e5621c8e6ca" />


7. Click on attached instance and you will see there no instance attached and then we have to attach instances.

<img width="1143" height="456" alt="image" src="https://github.com/user-attachments/assets/0699ef7f-65fb-42bf-ac1e-ad236d3fc2fd" />


8. In the attached instance page you have to choose attachment type so we are going to choose iSCSI because it is a universal protocol and also we have to choose access type as default read/write and in instance option choose the select instance and below that choose the comaprtment and also choose the server and at last click on attach server.

<img width="1025" height="255" alt="image" src="https://github.com/user-attachments/assets/3de815d4-a7cc-427d-9547-50fbb81ad410" />
<img width="1021" height="263" alt="image" src="https://github.com/user-attachments/assets/a12eecd9-d714-4063-b136-a5a437300f83" />
<img width="1022" height="367" alt="image" src="https://github.com/user-attachments/assets/01945548-55d7-420f-a619-8d4ae83eb352" />


9. On the next page you can see attached instance.

<img width="1266" height="432" alt="image" src="https://github.com/user-attachments/assets/1383d899-9cbe-4c81-a467-2efecc5788a8" />


10. Click on the three last dots in the attached instance line and select iSCSI commands and information option.

<img width="1201" height="333" alt="image" src="https://github.com/user-attachments/assets/85dfb081-e293-48e7-a246-374af5071611" />


11. In next page you get command for connecting and disconnecting block volumes.

<img width="997" height="437" alt="image" src="https://github.com/user-attachments/assets/0c6bfc2b-441e-464c-ba1f-a0b0c5bf5954" />


12. Attach block volume to an instance via putty by opening putty and giving command lsblk to see the list of current block volume in your instance.

<img width="571" height="236" alt="image" src="https://github.com/user-attachments/assets/53dbd8af-aca3-4ab0-94de-8689ef0aaee4" />


13. Now to oci page again and copy connect command in the iscsi information and paste into putty to see the sucessfull attachment of the block volume.

<img width="1015" height="431" alt="image" src="https://github.com/user-attachments/assets/d978d585-2c30-4a0c-9db8-2d05a1a8ed6b" />

<img width="1210" height="290" alt="image" src="https://github.com/user-attachments/assets/9f06afb2-a0d3-4b79-b535-2a327c88afbc" />


14. Then again run command lsblk to check wheather the block volume is attached to the instance or not.

<img width="482" height="138" alt="image" src="https://github.com/user-attachments/assets/61b3c1cb-e348-40f8-a66c-278794d18b57" />


15. Check block volume is mounted or not so run df -h command to see you can see not mounted yet.

<img width="605" height="196" alt="image" src="https://github.com/user-attachments/assets/59a05781-8bcc-4eab-a138-5ec17fcb3694" />


16. Switch to root user by using command sudo su - root and format the disk with fdisk /dev/sdb command, and type m for help.

<img width="637" height="157" alt="image" src="https://github.com/user-attachments/assets/84210b78-9785-4965-9936-6faecb502e6a" />
<img width="589" height="560" alt="image" src="https://github.com/user-attachments/assets/7b3fe483-5e9e-432b-83c5-45296612bf99" />


17. Select n option for create partition.

<img width="569" height="488" alt="image" src="https://github.com/user-attachments/assets/4857a64b-eced-4e2d-b47d-597428f12009" />


18. Select partition type 1. Primary 2. Extended

<img width="472" height="110" alt="image" src="https://github.com/user-attachments/assets/ce06855a-4ada-4d2e-bd5c-c96c5eb188f3" />


19. Hit Enter to choose default option and you will see created partition

<img width="782" height="139" alt="image" src="https://github.com/user-attachments/assets/767b8a68-6a0c-4a71-81e4-1500bc0ab5ea" />


20. Hit w and enter to save the changes you did to create partition

<img width="362" height="80" alt="image" src="https://github.com/user-attachments/assets/418e124b-6f82-4258-9019-14ad255ea6d6" />


21. Now create physical volume- Run command pvcreate /dev/sdb1 to create physical volume

<img width="437" height="46" alt="image" src="https://github.com/user-attachments/assets/9346c6a6-ebce-4eea-ba71-13cbda612da5" />


22. To check created physical volume run command pvdisplay /dev/sdb1

<img width="553" height="187" alt="image" src="https://github.com/user-attachments/assets/e079f60c-469e-4726-8cdc-0e43146168a5" />


23. Create a Volume Group (VG) to create Volume group run command vgcreate vg_u01 /dev/sdb1.

<img width="479" height="48" alt="image" src="https://github.com/user-attachments/assets/113599c5-1fe9-462b-971c-c84282f9bf07" />


24. To check created Volume group run command vgdisplay vg_u01

<img width="523" height="313" alt="image" src="https://github.com/user-attachments/assets/0c5c5ce6-a808-433b-90cc-c91cc45a236b" />


25. Create a Logical Volume (LV) To create LV and map it to our Volume Group (VG) using lvcreate -l 12799 -n lv_u01 vg_u01.

<img width="490" height="51" alt="image" src="https://github.com/user-attachments/assets/8081282e-bd8c-430b-89f5-cd30a201fbc1" />


26. To check all the process that we did to mount block volume run command lsblk again

<img width="476" height="164" alt="image" src="https://github.com/user-attachments/assets/845fddca-153e-43ca-8d2c-9aca17b39f80" />


27. Mapping LV and VG to create Logical volume inside the volume group run command ls -l /dev/mapper/vg_u01-lv_u01

<img width="634" height="47" alt="image" src="https://github.com/user-attachments/assets/a2d9b6ca-92a7-47c4-ac9a-e6e68478f346" />


28. Formatting and mounting LV in file system in ext4 format

To Use command - mkfs.ext4 /dev/mapper/vg_u01-lv_u01

<img width="645" height="207" alt="image" src="https://github.com/user-attachments/assets/0da743ce-bb22-40fe-9573-199c649f5477" />


29. Mounting folder so will use this folder to save server data

To use command - mkdir /u01

<img width="392" height="150" alt="image" src="https://github.com/user-attachments/assets/c3822b16-2d8a-4e7c-b6b4-d70451d80ba1" />


30. Mounting Logical volume - vg_u01-lv_u01 to folder u01 and to check lsblk

To use command - mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01

<img width="554" height="227" alt="image" src="https://github.com/user-attachments/assets/d2acb9dc-455c-4bab-9532-588d99d386de" />


31. Mounting Block Volumes Permanently to permenantly save it we have to add lines (/dev/mapper/ug_u01-lv_u01 /u01 ext4 defaults,_netdev,nofail 0 2) in fstab file in etc folder.

To use Command - vi /etc/fstab

<img width="898" height="647" alt="image" src="https://github.com/user-attachments/assets/14e8ba73-47e5-4edb-9f0a-7b4a9fbeb834" />


32. To mount permanently use mount -a command to mount all

<img width="635" height="256" alt="image" src="https://github.com/user-attachments/assets/65f732a2-d816-4b03-8f69-288091359a0d" />


33. To check mounted or not run lsblk and df -h

<img width="697" height="381" alt="image" src="https://github.com/user-attachments/assets/9a09674e-1ce6-47d6-b71a-15349121538d" />


34. Lastly reboot server to save all the changes and check again its mounted or not

<img width="1017" height="451" alt="image" src="https://github.com/user-attachments/assets/50be1e97-7f7f-4e9d-a748-7a936621ec27" />



























