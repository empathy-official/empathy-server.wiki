# About Filter API 

## Total API

- GET 
    - /filter

## Filter

### Basic Form
```java
[ 
    // Single Outer Form
    {
        type : "human" ,
        
        [
            // Single Inner Form
            {
                name : "name" ,
                standard : "one" , 
                imageURL : "aws_s3_image.png" , 
                align-left : 1 (boolean) ,
                gravity : "bottom-center"
            } , 
            // Single Inner Form End
            { ... } , 
            { ... }     
        ]
        
    } , 
    // Single Outer Form End
    {
        type : "background" ,
        [ {} , {} , ...] 
    } ,
    { ... } , 
    { ... }     

]
```
### API 

- GET
    - /filter
        - 리스트 형식의 필터 데이터


