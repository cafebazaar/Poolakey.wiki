You can query user's subscribed products by using `getSubscribedProducts` function in `Payment` class:
```kotlin
payment.getSubscribedProducts {
    querySucceed { subscribedProducts ->
        ...
    }
    queryFailed { throwable ->
        ...
    }
}
```
### Note that
`getSubscribedProducts` runs on a background thread and notifies you about the query result in the main thread, this means that you don't have to handle threading by your self.
### Reactive way of this
```kotlin
payment.getSubscribedProducts()
    .subscribe({ subscribedProducts ->
        ...
    }, { throwable ->
        ...
    })
```

[<- Previous Page](https://github.com/PHELAT/Poolakey/wiki/Query-User's-Purchased-Products)