![Withings|359x140](upload://mqOCTWujgh6DX6MadVH8Hj8vUqB.png)

**This is the beta for openHAB 5.3.** On openHAB 5.0 - 5.2 use the [stable version](https://community.openhab.org/t/168979) instead.

This binding brings the data from your Withings devices into openHAB: scales, blood pressure monitors, watches, sleep monitors and thermometers. It reads the Withings Cloud API; you authorize it once in the browser, and the tokens are stored and refreshed automatically.

openHAB 5.3 moved to Jetty 12 / Jakarta EE 10, and a binding built for 5.2 does not start there. In this version the authorization page is rebuilt for 5.3. It has the same features as 3.0.1.

> **Beta:** the code passes all its unit tests against openHAB 5.3.0, but it has not yet been confirmed on a running 5.3 system. I would especially like to know whether the page `/withings` opens and the authorization completes. Please tell me here or [on GitHub](https://github.com/Prinsessen/openhab-withings-binding/issues).

## Supported things

| Thing type | Description |
|----|----|
| `account` (Bridge) | The Withings API account |
| `person` (Bridge) | One user: body, cardiovascular, activity and sleep data |
| `device` | One physical device: battery, model and last session |

All channels, parameters and examples are in the [README](https://github.com/Prinsessen/openhab-withings-binding/blob/openhab-5.3/README.md).

## What you need

- A [Withings developer account](https://developer.withings.com/) with a registered application
- A Withings device linked to your Withings account
- A public callback URL for the authorization

## Quick start

```java
Bridge withings:account:home "Withings Account" [
    clientId="YOUR_CLIENT_ID",
    clientSecret="YOUR_CLIENT_SECRET",
    redirectUri="https://your-openhab.example.com/callback"
] {
    Bridge person me "Me" [ userId=12345678 ]
}
```

```java
Number:Mass  Withings_Weight     "Weight [%.1f kg]"    { channel="withings:person:home:me:body#weight" }
Number       Withings_Fat_Ratio  "Fat ratio [%.1f %%]" { channel="withings:person:home:me:body#fatRatio" }
Number       Withings_Sleep      "Sleep score [%.0f]"  { channel="withings:person:home:me:sleep#sleepScore" }
```

1. Add the account bridge.
2. Open `http://your-openhab:8080/withings` in a browser.
3. Click **Authorize with Withings**, log in and grant all permissions.
4. Put the user ID from the success page into the person bridge.
5. Scan from the person bridge to find your devices.

## Coming from 5.2

Remove the old version first; do not have both installed. Things, items and the stored tokens stay as they are.

## Resources

* **Download JAR:** [org.openhab.binding.withings-4.0.0-beta.1.jar](https://github.com/Prinsessen/openhab-withings-binding/releases/download/v4.0.0-beta.1/org.openhab.binding.withings-4.0.0-beta.1.jar)
* **Release notes:** [4.0.0-beta.1](https://github.com/Prinsessen/openhab-withings-binding/releases/tag/v4.0.0-beta.1)
* **Source code:** [github.com/Prinsessen/openhab-withings-binding](https://github.com/Prinsessen/openhab-withings-binding/tree/openhab-5.3)
* **License:** EPL-2.0
