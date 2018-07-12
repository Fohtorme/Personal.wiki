## Programming language personality oriented
### How it works?
There is two kinds of "classes", the **personality** and the **object**. In the **personality** you can determinate all the **traits** about that **personality**, for exemple, a maintenance should check if the data is correct and manipulate the data. In **objects** you can specify the **personality** and **traits** that this object should follow.

> // Maintenance personality  
> personality Maintenance {  
> manipulateData(){}  
> validadeData(){}  
> }
>
> // Dark Theme personality  
> personality DarkTheme {  
> backgroundColor(black);  
> textColor(white);  
> }
>
> // Product maintenance object traits  
> // Obs: If you don't want some trait, you should specify, something like that  
> import Maintenance.manipulateData();       
> import DarkTheme*;  
> public object Product {  
> // I don't know yet how the object should works   
> }    

  