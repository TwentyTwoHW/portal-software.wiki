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

### `getStatus()`

This method will read and return the status of the device. The returned `CardStatus` struct is defined as:

```rust
pub struct CardStatus {
    pub initialized: bool,
    pub unverified: Option<bool>,
    pub unlocked: bool,
    pub network: Option<model::bitcoin::Network>,
}
```

Most fields are self-explanatory, but to clarify them:

- **initialized** is set when the device has a private key inside.
- **unverified** is set when the device is being initialized, but the user hasn't completed the mnemonic verification yet. If it's `Some(true)` it means there's also a *pair code* being set, if it's `Some(false)` there isn't.
- **unlocked** is set to `false` if the device is protected with a *pair code*, which needs to be sent with `unlock(pairCode)`.
- **network** then network is only available after the device is initialized

This call can be performed at any time, whether the device is initialized, locked, or ready.

### `unlock(pairCode)`

This call unlocks a locked device by providing the pair code.

### `generateMnemonic(words, network, pairCode)`

This call will tell an uninitialized device to generate a new mnemonic and display it to the user for confirmation.

The device currently supports 12 or 24 words mnemonic.

The *pair code*, if set, will lock the device such that it will have to be unlocked every time by calling `unlock(pairCode)` whenever the device is rebooted. This acts effectively as a PIN, but it's provided by the app instead of being typed on the device.

#### Recommendations

For safety reasons it's recommended to **always use a pair code**. The *pair code* should be a randomly generated string of at least 12 characters in length. If you want to let the user disable the *pair code* entirely, or provide a custom code you should be very clear about the security trade-offs: using a very easy to guess code will make the device more susceptible to physical attacks. With no code anybody who has physical access to the device can spend its funds.

While you could prompt the user to input their *pair code* in the app every time they want to use the device, it's recommended to store this code in your local encrypted storage (locked with a pin or biometric feature of the user). By doing so you will be able to unlock the device automatically once it's detected.

You should also instruct your users to backup the *pair code* together with their mnemonic: while it isn't part of the seed (and thus the funds would be recoverable just with the mnemonic), if the user were to lose or switch to a new phone they would have to re-pair with the portal by entering this code. If your app has some form of encrypted backup it might be wise to also store the *pair code* there, so that the user restoring your backup wouldn't have to type the code manually.

### `restoreMnemonic(mnemonic, network, pairCode)`

Similar to `generateMnemonic`, but instead of generating a new key it will import an existing mnemonic.

There are obvious security tradeoffs here, since the mnemonic will, even if for a short amount of time, be readable by the app.

#### Recommendations

It's recommended to use this call to "move" an existing hot wallet into a Portal: you could offer this option to your users so that they don't have to move their funds to a new key. This is naturally less safe than generating a new key, but it would still be a huge improvement over simply keeping the key hot in your app.

The same recommendations over the *pair code* under the `generateMnenonic` session apply here too. 

### `resume()`

This call resumes a suspended initialization sequence. This could happen if the device accidentally powers off while the user is confirming the mnemonic.

If the user brings back the device to their phone it will only show a "LOADING" screen, until this call is performed in the app.

By reading the status (see `getStatus()`) you can figure out whether you need to perform this call. See the description of the `unverified` field to learn more.

### `publicDescriptor()`

This call will request the device for its descriptor, only containing public keys naturally.

The user will have to confirm this action by pressing the button for a few seconds.

### `signPsbt(psbt)`

This call will request the device to sign a PSBT.

The PSBT should have all the metadata (BIP32 derivations) required for the Portal to understand how to derive its keys. It should also contain the `non_witness_utxo` field for every non-Taproot input, and the `witness_utxo` one for Taproot inputs.

### `updateFirmware(binary)`

This call will perform a firmware update of the device. The binary should be a signed firmware blob, as available on GitHub.

In the future a dedicated endpoint on our website will be provided so that the latest release can be queried and downloaded.

The update can only be performed on an initialized and unlocked device, unless you have a very old development device with a very old firmware (see more details about the existing device below).

The firmware update will take a few minutes to complete: if the device were to reset during the process you should simply call `updateFirmware` once again and it will resume from the last checkpoint saved.

If you are having troubles with failed updates you could try removing your phone's case to make sure Portal is as close as possible to the NFC coil of the smartphone.

## Existing Devices

There are three revisions of development devices out in the wild: revisions 2A, 2B and 2C.

### Rev. 2A

These devices can be recognized by their smaller size and the fact that they have visible ICs on the front side.

![rev-2a](https://github.com/TwentyTwoHW/portal-software/assets/3058409/41521df8-c1d6-49dd-aa76-422705d6442a)

These devices are known for being slightly unreliable with software updates. This has been improved in the next revisions.

### Rev. 2B

These devices have protected ICs on the back side, plus a larger user button. They can be recognized by their shiny black look and the round button graphic on the right side.

![rev-2b](https://github.com/TwentyTwoHW/portal-software/assets/3058409/56c82854-9ae7-4a7c-8cde-e73124dfd942)

### Rev. 2C

This device is the latest revision which includes mounts for the front display cover and an updated button look. They can also be recognized by their matte black design, gold TwentyTwo logo, and as mentioned the updated button graphic.

![rev-2c](https://github.com/TwentyTwoHW/portal-software/assets/3058409/3e1335c5-d1ca-4aa2-9ca6-80b79c5b80a1)

