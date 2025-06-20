## Description

Akeneo has different structure than BigCommerce regarding product data structure. There some relation between product model and products which will be transform into product and product variants in BigCommerce.
We make an Alumio base product model to accommodate this.

Example of this structure is like 

![image](https://github.com/user-attachments/assets/d7bfa468-8033-4a17-9884-cf9c0501c3fe)

Please note that a product model in Alumio base can have children which is another Alumio product model and can also have a variant which is the product of that product model.

This section will explain how to properly fetch all product data from Akeneo. The step to do this is by:
1. [Fetching variants of Product from Akeneo](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Fetching-variants-of-Product-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Products with parent"**.
2. [Fetching parent Product Model from Akeneo](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Fetching-parent-Product-Model-from-Akeneo) by running the Incoming **"Akeneo - Product Models without parent"**.
3. [Fetching children Product Model from Akeneo](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Fetching-children-Product-Model-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Product Models with parent"**.
4. [Fetching Simple Products from Akeneo](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Fetching-Simple-Products-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Simple products or products without parent"**.
5. [Fetching Family Attribute Axes from Akeneo](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Fetching-Family-Attribute-Axes-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Families"**.

You can make this at once using scheduler in [Automatic fetch complex product data and family attribute axes from Akeneo to Alumio](https://github.com/alumio-int/akeneo-bigcommerce-templates/wiki/Automatic-fetching-product-data-and-family-attribute-axes-from-Akeneo-to-Alumio).