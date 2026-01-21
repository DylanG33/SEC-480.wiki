
# Milestone 1 - Bare Metal ESXI Setup
## USB
1. Download RUFUS on your computer and format the disk to default using it (create a bootable ESXI USB)
2. Plugged my ESXI USB into my micro sever which is super4 for me 
3. Accessed my server via the IPMI IP Address and logged in with my credentials that I found in my email 
4. I spammed f11 like my life depended on it and selected the USB to boot from 
<img width="423" height="217" alt="image" src="https://github.com/user-attachments/assets/11be1675-650c-40bf-b666-a2843c653409" />

## Data stores 
* I had two drives so if you had one this is not the guide or notes that you should follow

**Pretty simple steps:**
1. Renamed the data store to datastore1-super27
2. Created another datastore called datastore2-super27
2. Create an ISO folder 
3. From there cyber share folder upload copies of Ubuntu and Pfsense 
*should look like this:
<img width="1008" height="471" alt="image" src="https://github.com/user-attachments/assets/4e3d4ffd-7eef-455b-be6b-7410f305ca46" />

## Creating 480-WAN Switch
* In the ESXi dashboard add a virtual switch called 480-WAN with MTU set as 1500 like this:
> <img width="1355" height="660" alt="image" src="https://github.com/user-attachments/assets/2fa2942c-fe9b-45cd-bdc7-3ed7076082a7" />

Also create a port group name 480-WAN and under virtual switch add the new one you just created. In the end it should look similar to this:
<img width="1392" height="635" alt="image" src="https://github.com/user-attachments/assets/8a0884e8-7846-4b15-8c4f-479ba040fbbf" />

## Creating VM
*Through the ESXI dashboard create the VM and use all the speciifcation in the video, at tthe end it should look like this:
<img width="1384" height="695" alt="image" src="https://github.com/user-attachments/assets/a14643c3-b491-49e3-9992-4834f24311a5" />






