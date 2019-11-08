To get notified when user purchases a product, you have to use `onActivityResult` function in `Payment` class:
```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    payment.onActivityResult(requestCode, resultCode, data) {
        purchaseSucceed { purchaseEntity ->
            // User purchased the product
            ...
        }
        purchaseCanceled {
            // User canceled the purchase
            ...
        }
        purchaseFailed { throwable ->
            ...
        }
    }
}
```
### Note that
Even if the purchase was successful, **you have to double check the purchase** via [Bazaar's REST API](http://developers.cafebazaar.ir/en/docs/developer-api-v2-introduction/developer-api-v2-getting-started/)
### Reactive way of this
```kotlin
payment.onActivityResult(requestCode, resultCode, data)
    .subscribe({ purchaseEntity ->
        ...
    }, { throwable ->
        ...
    })
```

[<- Previous Page](https://github.com/PHELAT/Poolakey/wiki/Subscribing-a-Product) | [Next Page ->](https://github.com/PHELAT/Poolakey/wiki/Consume-a-Purchased-Product)