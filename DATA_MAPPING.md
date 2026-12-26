# Tugbell Data Mapping

Every kind of data the app uses, where it is stored and whether it leaves the device. This file matches the App Store privacy answers, which declare **Health** and **Device ID**, both linked to you and used only to make the app work. They cover the times and state of an episode and the notification address, which the server can read. Everything else that leaves the device is encrypted so that the developer can't read it, which Apple doesn't count as collected. None of it is used for tracking.

| Data | Purpose | Stored | Leaves the device | Who can read it |
| --- | --- | --- | --- | --- |
| Heart rate, ECGs and heart notifications | Your diary and report | On your iPhone | Only in a report you share | You |
| Conditions, medicines, allergies, family history, year of birth | Emergency screen and report | On your iPhone and Apple Watch | Only in a report you share | You |
| Symptoms and notes | Your diary | On your devices | Encrypted, if added during an episode | You and the people you paired with |
| Location during an episode | Showing a caregiver where you are | On your devices, and encrypted on the server for up to 30 days | Encrypted | You and the people you paired with |
| Name, phone number, home address | Showing a caregiver who and where you are | On your devices, and encrypted on the server | Encrypted | You and the people you paired with |
| A caregiver's name and phone number | Letting you call them | On both phones, and encrypted on the server | Encrypted | Both of you |
| Times and state of an episode | Sending and repeating alerts | On your devices, and on the server for up to 30 days | Yes | You, the people you paired with and the server |
| Notification address | Delivering an alert | On the server until you leave | Yes | The server and Apple |
| Random numbers and public keys | Knowing which device is asking | On your devices and the server | Yes | The server and the people you paired with |

## Services and frameworks

- **Cloudflare Workers** runs the server, and **Apple Push Notification service** delivers alerts.
- **HealthKit** reads health data on the iPhone. Tugbell never writes to it.
- **CryptoKit** makes the keys and encrypts what is shared.
- **Core Location**, **VisionKit** and **WatchConnectivity** find the location, scan the pairing code and link the iPhone with its watch.

The apps contain no third-party code.
