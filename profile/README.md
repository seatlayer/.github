<p>
<a href="https://seatlayer.io/">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/hero-phone.webp">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.webp">
    <img src="./assets/hero-light.webp" alt="SeatLayer: 3D seating charts and reserved-seat ticketing. One chart: the seat map, the 3D venue and the view from each seat." width="100%">
  </picture>
</a>
</p>

<p align="center">
  <a href="https://seatlayer.io/"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://docs.seatlayer.io/"><b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://seatlayer.io/developers/"><b>Developers</b></a> &nbsp;·&nbsp;
  <a href="https://seatlayer.io/demo/"><b>Live&nbsp;demos</b></a> &nbsp;·&nbsp;
  <a href="https://seatlayer.io/pricing/"><b>Pricing</b></a>
</p>

**SeatLayer is reserved-seat ticketing and seating software.** Organizers sell with hosted checkout,
a box office, door check-in and season tickets. Platforms add the same seat maps, with 3D seat views,
through the SeatLayer SDK and API.

<p>
<a href="https://app.seatlayer.io/demo/play/opera-house">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/three-views-phone.webp">
    <img src="./assets/three-views.webp" alt="One opera house chart shown three ways: the seat map, the venue in 3D and the view from a seat" width="100%">
  </picture>
</a>
</p>

<p align="center">
  Open one live:
  <a href="https://app.seatlayer.io/demo/play/opera-house">opera house</a> ·
  <a href="https://app.seatlayer.io/demo/play/football-stadium">football stadium</a> ·
  <a href="https://app.seatlayer.io/demo/play/arena-end-stage">concert arena</a> ·
  <a href="https://app.seatlayer.io/demo/play/century-stadium-200k">200,000-seat stadium</a>
</p>

## Build with it, or sell with it

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>In your own product</h3>
      <p>The seat map, the 3D view and seat holds inside your app, with your own checkout. SDKs for web, iOS, Android, Flutter, React Native and your server.</p>
      <p><b>100 sold seats free every month</b>, then 10¢ down to 5¢ a seat. No subscription, and credits never expire.</p>
      <p><a href="https://docs.seatlayer.io/start/quickstart/"><b>SDK quickstart</b></a> · <a href="https://seatlayer.io/developers/">For developers</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>On your own ticket site</h3>
      <p>We run the checkout, on your domain or inside your website. Buyers pay into your own account through one of 14 payment gateways. Box office and door check-in are included.</p>
      <p><b>$0.50 a ticket, your first 25 free.</b> No subscription and no code.</p>
      <p><a href="https://seatlayer.io/sell-tickets-on-your-website/"><b>Sell on your website</b></a> · <a href="https://seatlayer.io/box-office/">Box office</a> · <a href="https://seatlayer.io/season-tickets/">Season tickets</a></p>
    </td>
  </tr>
</table>

## A seat picker in a few lines

```js
// npm install @seatlayer/js
import { SeatPicker } from "@seatlayer/js";

const picker = new SeatPicker({
  container: "#picker",
  event: "<YOUR_EVENT_KEY>",
  publicKey: "<YOUR_PUBLIC_KEY>",
  // The seats are held. Send the hold to your server, which takes the payment and books them.
  onCheckout: (_hold, _seats, handoff) => startCheckout(handoff.holdId),
});

await picker.render();
```

## SDKs

| Platform | Package | Guide |
| :-- | :-- | :-- |
| **JavaScript, TypeScript** | [`@seatlayer/js`](https://www.npmjs.com/package/@seatlayer/js) | [JavaScript seat map SDK](https://docs.seatlayer.io/buyer-sdk/install/) |
| **React, Vue, Angular** | [`seatlayer-sdk`](https://github.com/seatlayer/seatlayer-sdk) | [React](https://docs.seatlayer.io/buyer-sdk/react/) · [Vue](https://docs.seatlayer.io/buyer-sdk/vue/) · [Angular](https://docs.seatlayer.io/buyer-sdk/angular/) |
| **iOS**: Swift, SwiftUI | [`seatlayer-ios`](https://github.com/seatlayer/seatlayer-ios) | [iOS seat map SDK](https://docs.seatlayer.io/buyer-sdk/ios/) |
| **Android**: Kotlin, Compose | [`seatlayer-android`](https://github.com/seatlayer/seatlayer-android) | [Android seat map SDK](https://docs.seatlayer.io/buyer-sdk/android/) |
| **Flutter** | [`seatlayer-flutter`](https://github.com/seatlayer/seatlayer-flutter) | [Flutter seat picker](https://docs.seatlayer.io/buyer-sdk/flutter/) |
| **React Native**, Expo | [`seatlayer-react-native`](https://github.com/seatlayer/seatlayer-react-native) | [React Native seat map](https://docs.seatlayer.io/buyer-sdk/react-native/) |
| **WordPress** | [`seatlayer-wordpress`](https://github.com/seatlayer/seatlayer-wordpress) | [WordPress seating chart plugin](https://docs.seatlayer.io/integrations/wordpress/) |
| **Your server** | [Node.js](https://github.com/seatlayer/seatlayer-node) · [Python](https://github.com/seatlayer/seatlayer-python) · [PHP](https://github.com/seatlayer/seatlayer-php) · [Java](https://github.com/seatlayer/seatlayer-java) · [Go](https://github.com/seatlayer/seatlayer-go) · [Ruby](https://github.com/seatlayer/seatlayer-ruby) · [.NET](https://github.com/seatlayer/seatlayer-dotnet) | [Server SDKs](https://docs.seatlayer.io/server-sdk/) |

Start from an example: [React](https://github.com/seatlayer/seatlayer-react-example) ·
[Next.js](https://github.com/seatlayer/seatlayer-nextjs-example) ·
[AI toolkit for coding agents](https://github.com/seatlayer/seatlayer-ai-toolkit) ·
[moving from seats.io](https://docs.seatlayer.io/integrations/migrate-from-seatsio/)

## Tested at stadium scale

<table>
  <tr>
    <td width="25%" align="center" valign="top"><h3>200,000</h3>seats on one chart</td>
    <td width="25%" align="center" valign="top"><h3>1.95 s</h3>until that chart is ready, on desktop</td>
    <td width="25%" align="center" valign="top"><h3>100,000</h3>buyers for one event, within 11 minutes</td>
    <td width="25%" align="center" valign="top"><h3>0</h3>server errors in that benchmark</td>
  </tr>
</table>

Charts measured on 15 September 2026. The buyers arrived for one 36,000-seat event in a full-scale benchmark
of the SeatLayer Enterprise waiting room on 15 December 2026.
[Method and run files](https://github.com/seatlayer/seatlayer-performance)

## Questions

<details>
<summary><b>Is 3D extra?</b></summary>
<br>

No. Your chart comes in 3D, with the view from each seat, on every plan and with no modelling step.
[3D seat map](https://seatlayer.io/3d-seat-map/)
</details>

<details>
<summary><b>How do I draw my venue?</b></summary>
<br>

Draw it in the Designer, start from one of 64 templates, or describe it to an AI agent through SeatLayer MCP
and publish it yourself. [Venue Designer](https://seatlayer.io/venue-designer/)
</details>

<details>
<summary><b>How do tickets get checked at the door?</b></summary>
<br>

With the SeatLayer app for [iPhone](https://apps.apple.com/us/app/seatlayer/id6816299225) and
[Android](https://play.google.com/store/apps/details?id=io.seatlayer.organizer), or in any phone browser.
</details>

<details>
<summary><b>Can I move from seats.io?</b></summary>
<br>

Yes. Rebuild each chart in the Designer from your floor plan, a template or a file. The
[migration guide](https://docs.seatlayer.io/integrations/migrate-from-seatsio/) maps seats.io events,
categories, holds, channels, seasons and webhooks to SeatLayer.
</details>

<br>

<p align="center">
  Something else? <a href="mailto:hello@seatlayer.io">hello@seatlayer.io</a>
</p>
