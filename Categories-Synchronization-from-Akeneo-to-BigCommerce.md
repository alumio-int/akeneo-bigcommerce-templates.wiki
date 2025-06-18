# Description

This section will explain how to properly sync all categories from Akeneo into BigCommerce System.
The step to do this is by:
1. [Fetching categories from Akeneo](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Fetching-categories-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Categories"**.
2. [Sending category into BigCommerce](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Sending-categories-to-BigCommerce) by running the Route **"Synchronize Categories - From Akeneo into BigCommerce"** and the Outgoing **"BigCommerce - Send - Category"**.

You can make this automatically using scheduler in [Automatic categories synchronization setup
](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Automatic-categories-synchronization-setup).

The data flow between systems is as follows:
* A category created or updated inside the  Akeneo system. (Settings -> Categories)
* Alumio catches the change from the Incoming **"Akeneo - Fetch - Categories"** and creates a task.
* Alumio processed the task data to be suited to BigCommerce using the Outgoing **"BigCommerce - Send - Category"**.
* The data is further sent into BigCommerce as category. (Products -> Categories)

An example about the payload to BigCommerce looks like this
![image](https://github.com/user-attachments/assets/b2f9ce77-aee6-4c61-a613-1f460e7f72d6)

