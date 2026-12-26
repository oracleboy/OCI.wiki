## Object storage configuration

Object storage organizes data into objects containing the data, rich metadata, and a unique identifier. This creates a flat namespace (buckets) rather than hierarchical folders. It is designed for unstructured data such as images, logs, backups, videos, sensor data, and analytics datasets.

## Bucket Creation

Step 1. Open Bucket Page

Navigation menu > Storage > Object Storage & Archive Storage > Buckets

<img width="959" height="391" alt="image" src="https://github.com/user-attachments/assets/01294ae2-f5c3-4991-9d18-8c4f9876e3f8" />


Step 2. Create Bucket

<img width="950" height="335" alt="image" src="https://github.com/user-attachments/assets/9089fd5f-ab2f-44c5-8357-d5f01c1bdb7a" />


Step 3. On create bucket page fill the bucket name and choose the bucket scope and also select default storage tier

<img width="746" height="236" alt="image" src="https://github.com/user-attachments/assets/25d82c4a-b5bf-4182-ba51-bcac3a233db7" />


Step 6: Enable the Auto-Tiering and object Versioning and all other set as default at last click on create bucket.

<img width="948" height="339" alt="image" src="https://github.com/user-attachments/assets/66b66578-299a-4063-872b-91e9d3c1b210" />


step 7. Check created bucket

<img width="959" height="334" alt="image" src="https://github.com/user-attachments/assets/2c5d6343-356a-428d-985a-b4afa89f525b" />


Step 8. Open the created bucket and go to object section

<img width="923" height="329" alt="image" src="https://github.com/user-attachments/assets/28e6d0af-6406-4dc7-a1ad-fa96df82d279" />


Step 9. Click Upload objects 

<img width="923" height="329" alt="image" src="https://github.com/user-attachments/assets/6364183a-46f3-455d-8db6-64f22f4815c9" />


Step 10. Provide an Object Name Prefix for more accessibility but this field is optional, but it can help organize uploaded objects by adding a common prefix to their names and also select the storage tier hat should be used for the uploaded objects.

Storage tier options by OCI

1. Standard - Used for more frequently accessed data

2. Infrequent Access -
* Used for occasionally accessed data
* Lower storage price with minimum retrieval fee

3. Archive - Used for rarely accessed data and data that retained for long period.

<img width="935" height="290" alt="image" src="https://github.com/user-attachments/assets/b617f684-5eb9-4c0c-b160-2e4d95297caf" />

Step 10. Select Files from Your Computer and click on next.

<img width="938" height="335" alt="image" src="https://github.com/user-attachments/assets/cdbe91e4-4750-4ca2-adbe-1999a61d6a42" />


Step 11. Review your inputs and click Upload objects.

<img width="944" height="205" alt="image" src="https://github.com/user-attachments/assets/81bc7ea3-5220-43f1-9389-cb9d8f9fcad3" />
<img width="941" height="281" alt="image" src="https://github.com/user-attachments/assets/081002ee-3dcc-4740-a8fc-e1a06f9c0073" />


Step 12. Wait until the selected files have finished uploading. Once the upload process is complete, click Close.

<img width="943" height="332" alt="image" src="https://github.com/user-attachments/assets/552a82e2-4805-468c-9ff0-98273926e514" />


Step 13. Now you will be able to see your uploads inside the bucket also you can notice the prefix is added before the object name

<img width="943" height="340" alt="image" src="https://github.com/user-attachments/assets/b66fd87f-771f-4d50-99e6-0919a8a4e78c" />


## Creating a Pre-Authenticated Request (PAR)


Step 14. Navigate to the bucket details page and select the Management section

<img width="938" height="321" alt="image" src="https://github.com/user-attachments/assets/55be3ea2-248b-4a85-b653-802f89115c5f" />


Step 15. click on Create Pre-Authenticated Request.

<img width="939" height="319" alt="image" src="https://github.com/user-attachments/assets/bae398df-80bf-4af8-84e7-2c7e350c186a" />


Step 16. Give the suitable name to identify created request and choose the Pre-Authenticated Request Target.




