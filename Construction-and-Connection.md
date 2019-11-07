# First of all
You need to construct an instance of `Payment` class:
```kotlin
val payment = Payment(context)
```
And after that, you need to connect to the in-app billing service via `connect` function in `Payment` class:
```kotlin
payment.connect {
    connectionSucceed {
        ...
    }
    connectionFailed { throwable ->
        ...
    }
    disconnected {
        ...
    }
}
```
As you can see, There are three callbacks available for you to get notified whenever the connection state changes.

[Next Page]()