# DialUp

Listen for Android internet connectivity changes with RxJava

[![Build](https://github.com/Commit451/DialUp/actions/workflows/ci.yml/badge.svg)](https://github.com/Commit451/DialUp/actions/workflows/ci.yml)
[![Maven Central](https://img.shields.io/maven-central/v/com.commit451/dialup.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/com.commit451/dialup)

## Dependency

Add `mavenCentral()` to your dependency repositories, then use the latest published version:

```kotlin
dependencies {
    implementation("com.commit451:dialup:3.0.1")
}
```

## Usage
To start listening for connectivity change events:
```kotlin
val textView = findViewById<TextView>(R.id.status)
DialUp.observable(this)
        .subscribe { connected ->
            Snackbar.make(root, "Connectivity changed to: $connected", Snackbar.LENGTH_LONG)
                    .show()
            textView.text = "Connected: $connected"
        }
```

It is recommended that you use some method to cancel the subscription when the activity or fragment is destroyed so that the `BroadcastReceiver` gets unregistered. [RxLifecycle](https://github.com/trello/RxLifecycle) is a great tool for this.

To simply check connectivity:
```kotlin
val connected = DialUp.isConnected(context)
```

## Notes
- Connectivity is reported by the device and does not always reflect the ability to reach a server. For example, a user could have Wifi enabled and connected, but not be provisioned correctly on the network and DialUp does not know about this.
- When you first subscribe, you will get an immediate status of the network.

## Acknowledgements
DialUp uses [BroadcastReceiverObservable](https://github.com/Commit451/BroadcastReceiverObservable) as its base. See that project if you want to create other RxJava observables from Android Broadcasts

License
--------

    Copyright 2021 Commit 451

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
