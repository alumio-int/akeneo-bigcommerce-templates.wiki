# Description
This guide provides step-by-step instructions on exporting the Akeneo-BigCommerce Template in Alumio.

# Guide

* Log in to your Alumio dashboard.

* Navigate to **Integrations > Schedulers**.

![image](https://github.com/user-attachments/assets/4c5ad4a7-3650-4f71-8450-1d7deaab39df)

* Pick up Scheduler for export. Currently, 6 Schedulers can be exported, as displayed below.

![image](https://github.com/user-attachments/assets/2613b21b-36f9-4e0d-b3cf-5807923ff186)


* You can export single or multiple Scheduler. 

1. For a single Scheduler, navigate to one of the configurations in **Scheduler > … (Three dots on the top right) > Export.**

![image](https://github.com/user-attachments/assets/182f5f7b-c828-4e20-aaf3-732d3553c6b2)

2. To export multiple Schedulers,  mark checkbox **Scheduler > Export (top right).**

![image](https://github.com/user-attachments/assets/52721139-386e-47f7-9955-fec1f47c5892)

* A .ndjson file will be downloaded.

![image](https://github.com/user-attachments/assets/9f0e9275-ccf1-4f82-918f-ca5dab783262)

**Note: The values under "System > Environment Variable" are not included when exporting and must be entered manually. These variables are required because they are used in the HTTP (API) Client.**

* You can find the Environment Variable used in **Connections > HTTP (API) Client.**
* Here is the list of HTTP (API) Clients used.

![image](https://github.com/user-attachments/assets/33bcfb83-b82a-49c6-b672-70ed694f23ad)

* Here is the list of Environment Variables used,  you can create it on **System > Environment Variables.**

![image](https://github.com/user-attachments/assets/d2f5bada-662a-4be2-b2aa-b40e9a73c59b)
