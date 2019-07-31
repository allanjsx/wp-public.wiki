````
{
    "defaultProductIdMatchBoost": number | required, value 0 - 100 | default weight boost when product id matched.
    "defaultProductWeight": number | required, value 0 - 100 | default weight for each product
    "defaultKeywordWeight": number | required, value 0 - 100 | default weight for matched keyword
    "maxNumberOfProductsToShow": number | required, value can be 1 - 3
    "showPrice": bool | optional
    "products": [
        {
            "productImage": string | required | url
            "productLink": string | required | url
            "productName": string | requred | product display name
            "productPrice": string | requred | product price
            "productId": string | required | product unique id for strict matching
            "weight": number | optional, value can be 0 - 100 | override default product weight. Specify if need to boost this specific product.
            "matchAnyKeyword": [
                {
                    keyword: string | required | keyword to match in caption or category if specified
                    matchType: string | optional, value can be "category" | if not specified, match caption only. 
                    weight: number | optional, value can be 0 - 100 | override keyword default weight
                }
            ]
        }
    ]
}
````