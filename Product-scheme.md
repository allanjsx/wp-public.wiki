***Products payload scheme***
````
{
    "defaultProductIdMatchBoost": number | required, value 0 - 100 | default weight boost when product id matched.
    "defaultProductWeight": number | required, value 0 - 100 | default weight for each product
    "defaultKeywordWeight": number | required, value 0 - 100 | default weight for matched keyword
    "maxNumberOfProductsToShow": number | required, value can be 1 - 3
    "products": [
        {
            "productImage": string | required | url
            "productLink": string | required | url
            "productName": string | requred | product display name
            "productPrice": string | requred | product price
            "productId": string | required | product unique id for strict matching
            "weight": number | optional, make sure it falls in to 3 levels. low(default)=0, medium= 5, high=10 | override default product weight. Specify if need to boost this specific product.
            "matchAnyKeyword": [
                {
                    keyword: string | required | keyword to match in caption or category if specified 
                    weight: number | optional, make sure it falls in to 3 levels. low(default)=0, medium= 5, high=10 | override keyword default weight
                }
            ]
        }
    ]
}
````
-----------
***Wallpaper item optional fields***
```
productIds: array of strings | optional | array of product ids that the wallpaper want to exact match. Once matched, the score of the matched items will be boosted very high.
onlyMatchProductId: boolean | optional | if true, will only match explicit product ids. Will skip matching by keywords.
```