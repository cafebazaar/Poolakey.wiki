To subscribe a product, you need to construct a `PurchaseRequest` class:
```kotlin
val purchaseRequest = PurchaseRequest(
    productId = "subscriptionProduct",
    requestCode = 1234,
    payload = ""
)
```
`productId` -> This is the product id that you have defined inside of the developers panel.  
`requestCode` -> This is just a random integer but, it's a good practice to make this a constant property.  
`payload` -> This can be an empty string or anything else that you wish, but it's a good practice to actually
pass in some data to help you to verify the purchase.  

Okay, so now that you have constructed a `PurchaseRequest`, you can easily call `subscribeProduct` function in `Payment` class:  
**`subscribeProduct` supports fragments as well.**  
```kotlin
payment.subscribeProduct(activity = this, request = purchaseRequest) {
    purchaseFlowBegan {
        // Bazaar's billing screen has opened successfully
        ...
    }
    failedToBeginFlow { throwable ->
        // Failed to open Bazaar's billing screen
        ...
    }
}
```
As you can see, inside of the `subscribeProduct` function, you have access to two callbacks which you can use to get notified about the purchase flow.  
### Reactive way of this
```kotlin
payment.subscribeProduct(activity = this, request = purchaseRequest)
    .subscribe({
        // Purchase flow began
        ...
    }, { throwable ->
        // Failed to begin flow
        ...
    })
```

[<- Previous Page](https://github.com/PHELAT/Poolakey/wiki/Purchasing-a-Product) | [Next Page ->](https://github.com/PHELAT/Poolakey/wiki/Purchase-Validation)