You can query user's purchased products by using `getPurchasedProducts` function in `Payment` class:
```kotlin
payment.getPurchasedProducts {
    querySucceed { purchasedProducts ->
        ...
    }
    queryFailed { throwable ->
        ...
    }
}
```
### Note that
`getPurchasedProducts` runs on a background thread and notifies you about the query result in the main thread, this means that you don't have to handle threading by your self.
### Reactive way of this
```kotlin
payment.getPurchasedProducts()
    .subscribe({ purchasedProducts ->
        ...
    }, { throwable ->
        ...
    })
```

[<- Previous Page](https://github.com/PHELAT/Poolakey/wiki/Consume-a-Purchased-Product) | [Next Page ->](https://github.com/PHELAT/Poolakey/wiki/Query-User's-Subscribed-Products)