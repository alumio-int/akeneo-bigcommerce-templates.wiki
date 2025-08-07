# Description 

The task that was created through Incoming "Akeneo - Fetch - Categories" will then processed further by the Route "Synchronize Categories - From Akeneo into BigCommerce" and will be send using this Outgoing.

This Outgoing will transform the Alumio Base Categories into BigCommerce one and check to create or to update category with the data from this outgoing previous iteration.

The sending in the Outgoing will be processed by the transformer:
1. BigCommerce - Prepare convert - Category - Parent id from Alumio Base Category.
2. BigCommerce - Convert - Category - from Alumio Base Category.
3. BigCommerce - Check and send - Category.

### BigCommerce - Prepare convert - Category - Parent id from Alumio Base Category.
  * This transformer will check the parent and map it into BigCommerce id.

### BigCommerce - Convert - Category - from Alumio Base Category.
  * This transformer will finally convert Category from Alumio Base into BigCommerce.

### BigCommerce - Check and send - Category.
  * This transformer will check current BigCommerce id from previous iteration of this transformer to determine either we need to create or update the category in the BigCommerce System.
  * Example of creation payload will look like this

<img width="361" alt="image" src="https://github.com/user-attachments/assets/83b9a2d0-5efe-4dcb-8243-5847ef8c7bbd" />
