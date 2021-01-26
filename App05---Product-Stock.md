# App05: Product Stock Application (with console based UI)


## Description
This application is made to simulate an application used for stock control. Products can be added, removed, renamed, viewed and their quantities increased and decreased.
    

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://cdn.discordapp.com/attachments/315113461581479946/803476320603602964/unknown.png)

### UML: Class Diagram

![UML: Class Diagram](https://cdn.discordapp.com/attachments/315113461581479946/803472788698038292/unknown.png)   
## Testing

### Black Box Testing

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 100,<br/> Name = "Apples" | Product added | Product Added | |
| 02 | Add Product | id = 101,<br/> Name = "Bananas" | Product added | Product Added | |
| 03 | Add Product | id = 102,<br/> Name = "Oranges" | Product added | Product Added | |
| 04 | Add Product | id = 103,<br/> Name = "Kiwis" | Product added | Product Added | |
| 05 | Add Product | id = 104,<br/> Name = "Grapes" | Product added | Product Added | |
| 06 | Add Product<br/>(duplicate ID) | id = 100,<br/> name = "Product" | Error Message | Error Message |  |
| 07 | Add Product<br/>(blank name) | id = 105,<br/> name = "" | Error Message | Error Message | |
| 08 | Remove Product | id = 104| Product removed | Product Removed | |
| 09 | Remove Product<br/>(invalid ID) | id = 105| Error Message | Error Message | |
| 10 | Print All Products | Print Chosen | 4 products listed | 4 product listed | |
| 11 | Deliver Product | id = 100,<br/> amount = 8 | quantity = 8 | quantity = 8 | |
| 12 | Deliver Product<br/>(-ve amount) | id = 100,<br/>amount = -4 | Error Message | Error Message | |
| 13 | Sell Product | id = 100,<br/> amount = 2 | quantity = 6 | quantity = 6 | |   
| 14 | Sell Product<br/>(> stock) | id = 100,<br/> amount = 10 | Error Message | Error Message | |   
| 15 | Sell Product<br/>(-ve quantity) | id = 100,<br/> quantity = -2 | Error Message | Error Message | |   
| 16 | Search Product | name = "App" | 1 Product Listed | 1 Product Listed | |
| 17 | Low Stock | amount = 2 | 3 Products Listed | 3 Product listed | |

Links to testing

[Tests 1 to 7.txt](https://cdn.discordapp.com/attachments/315113461581479946/803462118162563082/Tests_1_to_7.txt)   
[Tests 8 to 17.txt](https://cdn.discordapp.com/attachments/315113461581479946/803462121202515988/Tests_8_to_17.txt)   

## Evaluation 
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
* UI to be added
* Products stored in a database
* Stock list to be accessed from anywhere
* Users to be added
* Products to be categorised








