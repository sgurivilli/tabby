<p align="center"><img src="screenshots/icon.png" width="96" alt="Tabby app icon"></p>
<h1 align="center">Tabby</h1>
<p align="center"><b>Split group costs fairly and settle up with the fewest payments.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="Tabby screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="Tabby screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="Tabby screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="Tabby screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="Tabby screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="Tabby screen 6"></p>

## About

Tabby takes the awkward math out of shared costs. Create a group for a trip, a house or a night out, add the people, and log expenses as they happen.

Split each expense equally, by exact amounts, by shares, or item by item from a receipt, where tax and tip are shared in proportion to what each person ordered. Balances update instantly, and Settle Up works out the smallest number of payments that squares everyone away. Mark payments as made, undo mistakes, and copy a clean summary to send to the group.

No sign-up and no ads. Your data stays on your device.

## Features

- Multiple groups
- Equal, exact, share and itemized receipt splits
- Tax and tip shared in proportion on receipts
- Live balances per person
- Fewest-payments settle-up plan
- Record and undo payments
- Copy a group summary
- Live 3D coin stack

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/tabby/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/tabby.git
cd tabby
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.tabby` |
| Category keywords | split bills, expenses, IOU, roommates, trip costs, group money |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
