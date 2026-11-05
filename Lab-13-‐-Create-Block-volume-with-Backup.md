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











