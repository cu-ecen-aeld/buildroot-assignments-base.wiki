# Basic guide to create a Azure Blob storage account and push a sample file using Rest Interface.

As more and more businesses rely on cloud computing to store and manage their data, Microsoft Azure has become a popular choice for its reliable and secure cloud services. One of the key offerings of Azure is its Blob Storage, which allows users to store and access large amounts of unstructured data, such as images, videos, and documents, from anywhere in the world. However, for those working with a 32-bit ARM controller, the popular data transfer tool, AzCopy, is not supported as it is only compatible with ARM 64-bit. In this article, an alternative ways will be discussed to synchronize data with Azure Blob Storage using REST API and local scripting. By following the steps outlined below, one can start storing and managing your data with ease, even without the use of AzCopy.

Below are the steps one can follow to create Azure Blob stroage and start storing data using REST API.
## Step1:
Create an azure account and please choose Pay As You Go service. A credit card is needed at this step.

## Step 2: 
After step 1, one can see the following screen. 
 
![image](https://user-images.githubusercontent.com/111943882/235399194-d762ab1f-7451-4d86-b56b-4803ae6e734d.png)

## Step 3:  
Click on resource icon. This will take to the next screen, where storage service will be searched.

 
![image](https://user-images.githubusercontent.com/111943882/235399411-b8f9fca3-2456-4de7-aa29-5afdd49101a8.png)

##Step 4:  
Search for a storage account and once it appears on the screen, click on the green icon named as “Storage Account”
 
![image](https://user-images.githubusercontent.com/111943882/235399793-658ab502-ca02-4411-ac30-934217614499.png)

## Step 5: 
After clicking on the account, below screen will appear and one has to click on the “create” button.
 
![image](https://user-images.githubusercontent.com/111943882/235400108-8d6accad-6d82-4835-b269-a21bcffdf98b.png)

## Step 6: 
After Step 5, next page will appear. Where one has to create a “Resource Group”. Next one has to provide storage account name as shown below.
 
![image](https://user-images.githubusercontent.com/111943882/235400600-838ab483-46ba-4953-9c89-c45e31011843.png)

![image](https://user-images.githubusercontent.com/111943882/235400820-a0361150-585b-4fd5-a012-ed89dc1856ee.png)

## Step 7: 
Under advanced tab, select REST API, storage account key access. Also, enable Blob storage, select region as shown below.
 
![image](https://user-images.githubusercontent.com/111943882/235400896-f2aa2884-34dd-48da-9e31-cfcd0a7d4c1d.png)

![image](https://user-images.githubusercontent.com/111943882/235401047-af0b8ed3-2c32-4648-9951-bb4d66440064.png)

![image](https://user-images.githubusercontent.com/111943882/235401127-7446679f-d390-4058-8ba0-93e202aa258e.png)

## Step 8: 
In the review tab, ensure all desired settings are present. Once satisfied, hit create,

![image](https://user-images.githubusercontent.com/111943882/235401193-372cc4c9-806b-46a7-ba7f-9d8a8d18d69b.png)
 
## Step 9:  
Once create button is pressed, deployment screen will start and eventually it will finish as shown below. Click on “Go to resource”

![image](https://user-images.githubusercontent.com/111943882/235401356-e851f79b-e5a8-42cf-9f30-9e85ec827928.png)

![image](https://user-images.githubusercontent.com/111943882/235401531-b62f1990-2611-4978-a55a-06b304f89119.png)

## Step 10:  
After Step 9, following screen will appear. Click on the **Blob Service**.

![image](https://user-images.githubusercontent.com/111943882/235401603-4e57f8d0-7556-4f94-8a6c-cf68cab37abe.png)
 

## Step 11:  
In this step storage container will be created. Click on the **+Container** which will bring-up New Container page, provide the name and hit **create button**.

![image](https://user-images.githubusercontent.com/111943882/235401904-c972992d-6f4e-4ca7-90fc-aa4419674ee4.png)

## Step 12:  
Screen below shows the new container called **mylinuxhdd**

![image](https://user-images.githubusercontent.com/111943882/235402027-4e843801-e2e4-4bd6-b246-07621ed45bdd.png)

## Step 13: 
In order to access the container using REST API, SAS token is created by hitting the **“…”** beside the name of storage container name.
 
![image](https://user-images.githubusercontent.com/111943882/235402268-5508af56-5ca9-4416-8a3d-922c66e6f47a.png)

## Step 14:  
Set access rights as shown below

![image](https://user-images.githubusercontent.com/111943882/235402419-4c5ee1da-09ef-4200-a848-2cde95128f86.png)
 

## Step 15: 
Using curl, push a file to cloud

![image](https://user-images.githubusercontent.com/111943882/235402578-c6d0c2d1-1e27-4309-8d05-9c621ebbe4c5.png)
 

## Step 16: 
Verify data by right clicking on file1.txt, view/edit option.
 
![image](https://user-images.githubusercontent.com/111943882/235402671-0c2b9df2-a6b2-4f2e-b37a-4c621b7370c9.png)

![image](https://user-images.githubusercontent.com/111943882/235402727-4257d718-a1d6-4f32-8d97-b7e09960a408.png)

![image](https://user-images.githubusercontent.com/111943882/235402782-ddaa74db-96a6-4b2b-934c-1aee4a098e8e.png)

In conclusion, creating an Azure Blob Storage account is a straightforward process that can greatly benefit businesses of all sizes. With its scalability, security, and accessibility features, Azure Blob Storage is a reliable solution for storing and managing large amounts of unstructured data. Whether you're a small startup or a large corporation, Azure Blob Storage can help to streamline the data management and improve overall business operations. I hope this guide has been helpful in getting someone started with Azure Blob Storage, and I encourage the reader to explore the many other features that Azure has to offer.


 

 

In conclusion, creating an Azure Blob Storage account is a straightforward process that can greatly benefit businesses of all sizes. With its scalability, security, and accessibility features, Azure Blob Storage is a reliable solution for storing and managing large amounts of unstructured data. Whether you're a small startup or a large corporation, Azure Blob Storage can help to streamline the data management and improve overall business operations. I hope this guide has been helpful in getting someone started with Azure Blob Storage, and I encourage the reader to explore the many other features that Azure has to offer.
