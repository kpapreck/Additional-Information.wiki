## This is an unofficial guide to assist with the setup of Postman to run API calls against a NetApp SolidFire or NetApp HCI Cluster

### 1. Download Postman and install: https://www.getpostman.com/
### 2. Go to the NetApp SolidFire Github site to get the latest SolidFire Postman Collection: https://github.com/solidfire/postman

![x](https://github.com/kpapreck/Additional-Information/blob/master/additional1.png)

Click on the latest collection (SolidFire-Element10.0-X)

![b](https://github.com/kpapreck/Additional-Information/blob/master/additional2.png)

Click Raw button to see the raw text:

![c](https://github.com/kpapreck/Additional-Information/blob/master/additional3.png)

Copy all text - CTRL + a to Select All, CTRL + c to copy

### 3.	Import Module in Postman

Open Postman

Click Import on the upper left:

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional4.png)

Click Paste Raw Text, and paste the raw text from before: CTRL+v 

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional5.png)

Press Import

At this point, you will see that it has imported:

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional6.png)
 
### 4. Configure SolidFire Element 10.0 – Neon Collection Authorizations

If you are using this collection for a single SolidFire Cluster or multiple that have the same credentials, you can set a master authorization. Highlight over the SolidFire collection, and click on the … shown below on the bottom right, and click Edit:  

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional7.png)

From the EDIT COLLECTION page, click Authorization. Change the type to Basic Auth, and enter the Username and Password to connect to your SolidFire cluster:

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional8.png)

Press Update when done

### 5. Edit Postman Preferences

Go to Postman -> Preferences 

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional9.png)

Within SETTINGS, under General, turn OFF SSL certificate verification

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional10.png)

### 6. Setup Cluster Environment Variables

On the top right of Postman, click on the gear box, and click Manage Environments

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional11.png)
 
On the bottom right, click Add
![d](https://github.com/kpapreck/Additional-Information/blob/master/additional12.png)

Enter a name for the SolidFire cluster
Under Key, type MVIP, and for the Value, put in the MVIP IP for your SolidFire Cluster

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional13.png)
 
### 7. Select Environment to run API commands against:

Select the SolidFire environment that you added. In this example, I picked demo1:

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional14.png)

### 8. Run API Calls Against SolidFire

#### Report on Cluster Capacity

Reporting -> Get Cluster Capacity

If you set up Postman using Authorization on the parent level, leave authentication at Inherit Auth from parent, otherwise change to Basic Auth and enter the authentication for your cluster (you will need to go through this step for every command)

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional15.png)
 
Click Body to verify there are no required inputs, and press send to run the command:

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional16.png)
 
#### How can I create a QoS Policy? Volumes -> Create QoS Policy
By default you will see the following:

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional22.png)
 
Edit the fields, for example, running this with 1000,20000,30000, and a name API-Policy1, I received back QoS Policy ID 8:

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional23.png)
 
#### How to create a new volume with the QoS Policy created above? Volumes -> Create Volume

Edit the existing text, removing the qos section, and entering in the qosPolicyID of 8. You also need to enter the Volume Name, accountID (you can get account ids under Accounts -> GetAccountByID), size, and if you want to enable 512e:
 
![d](https://github.com/kpapreck/Additional-Information/blob/master/additional24.png)

Example run to create a new volume

![d](https://github.com/kpapreck/Additional-Information/blob/master/additional25.png)

### 12. For more information on how to run the different API calls, you can view the latest SolidFire documentation at: https://mysupport.netapp.com/documentation/productlibrary/index.html?productID=62480 and download the API Reference Guide