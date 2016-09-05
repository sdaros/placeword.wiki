# Model 

We use the following model to guide our design process:

 ![Design Rationale](https://upload.wikimedia.org/wikipedia/commons/7/70/Decision_Based_Design_Structure.jpg)

# Design Rationale

## Assumptions

1. Other levels of precision are not considered. One word, which could represent a latitude degree by a longitude degree (example: 61°x7°), could theoretically give ~111km of precision. However, providing this precision seems pointless since it would be just as easy to verbally say 61x7.

## Requirements

1. Maximum Precision to 1852x1852 meter grid with **two** words.
1. Maximum Precision to 3x3 meter grid with **four** words.

# Ideas

- wordlist could be sorted alphabetically and lat. x long. table stores the indices.