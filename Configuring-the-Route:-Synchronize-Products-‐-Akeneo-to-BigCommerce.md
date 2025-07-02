# Description

In the Route "Synchronize Products - Akeneo to BigCommerce", There is nothing to setup for Route. Everything will be automatically converted from Alumio Base Product schema to BigCommerce Product schema.

## List of Transformers

There're quite a list of transformers that used for the Incoming and Outgoing part. You can check table below to see the descriptions and the purpose of the transformers.

### Transformers in the Incoming 

| Name | Description |
| ------------- | ------------- |
| Transformer: Akeneo to BigCommerce - Products - Filter By Previous storage entities | Transformer to filter the previous stored entities Akeneo Products. |

### Transformers in the Outgoing 

| Name | Description |
| ------------- | ------------- |
| Transformers: Akeneo to Bigcommerce Products - Build variants for Alumio Base Simple Product  | Transformer to build variants for simple products |
| Transformers: Bigcommerce - Product - Convert from Alumio Base Product - Conditional  | This Transformer Checks Whether the product retrieved has children or not before mapping. |
| BigCommerce - Send - Poducts (Wrapper)  | Send the Products into BigCommerce (Wrapper) when there're childrens in Akeneo product |
