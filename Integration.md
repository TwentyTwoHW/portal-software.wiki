# Integrating Portal

This page describes the steps to integrate Portal in a Bitcoin-enabled mobile app.

The device works by exchanging encrypted messages via NFC with a smartphone: due to some technicalities, messages are also fragmented and read/written in 64 byte chunks. To simplify the integration we decided to develop our own SDK in async Rust (which is available at [`/sdk`](https://github.com/TwentyTwoHW/portal-software/tree/master/sdk)), so that you, as a developer integrating Portal could just focus on building the best UI/UX possible.

We also currently support Kotlin, Swift and React Native bindings, on top of the native Rust interface. Flutter bindings are being worked on and will be added soon.

## Principles of Operation

You can use the SDK as a black box: you don't need to parse or understand the messages exchanged with Portal, because it will all be handled by the library itself. The SDK will give you binary blobs to send to the device, and you should then give the library the response you got from Portal.

This generally doesn't take more than a few lines of code, for example in Kotlin:

```kotlin
launch(Dispatchers.IO) {
    sdk.newTag()

    while (true) {
        val msg = sdk.poll()
        try {
            val resp = transceive(tag, msg.data)
            sdk.incomingData(msg.msgIndex, resp!!)
        } catch (e: Exception) {
            break
        }
    }
}
```

Calling `poll()` will return a new message to write to the device, along with a message index which is used to then communicate the response back to the library.

From a different task you can make actual calls to the device by using the provided methods like `getStatus()`, `publicDescriptors()`, etc. 

## PortalSdk

The SDK is built around a struct called `PortalSdk`, which is the main entrypoint of the library. A `PortalSdk` instance can be created by providing a boolean value to its constructor, which will determine whether the library will use the "fast" messages or not. It's generally recommended to use the fast commands, as in our testing they've been working reliably on all the smartphones we tested. If you were to have instability issues you could try switching to the normal commands by initializing the library with `PortalSdk(false)`.

The `PortalSdk` instance can, and should be, reused. Once a new device is detected you must call the `newTag()` method to let the library know the previous device isn't available anymore. This will trigger a new cryptographic handshake to re-establish the secure channel with Portal.

Calling `poll()` will return an instance of `NfcOut`, which contains the binary data you should send to the device, and the message index which will be used when giving the response back to the library with `incomingData(msgIndex, response)`.

The structure is thread-safe and can be safely called simultaneously from multiple threads/tasks. The most important detail to keep in mind is that you should always drive the polling loop forward, otherwise everything will hang: when a call like `getStatus()` is made, the library internally constructs the message and starts queueing the fragments so that the next `poll()` call can pick them up and send them to the device. If you forget to call `poll()` the fragments will just queue up and nothing will happen.

