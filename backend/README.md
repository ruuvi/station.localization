# Ruuvi Cloud strings

Texts that Ruuvi Cloud sends to users, such as emails. App strings are in
[`station.localization.json`](../station.localization.json).

Each message has its own file, for example `email/account_delete.json`. Every key maps to the text in each language:

```json
{
  "title": {
    "en": "Delete your account?",
    "fi": "Poistetaanko tilisi?"
  }
}
```

## Translating

* Languages: `en`, `fi`, `sv`, `de`, `fr`, `pl`. English is required and is used when a translation is missing.
* Keep placeholders such as `{{minutes}}` exactly as they are. You can move them within the sentence.
* In French, write `\u00a0` (a non-breaking space) instead of the space before `?`, `!`, `:` and `;`, so the punctuation
  never wraps onto a line of its own.
* Use plain text only, and the same terms as the Ruuvi Station app.
* Keep texts about as short as the English. Buttons and titles have little space on phones.
* Don't rename or remove keys. New keys are added by the Ruuvi team together with the code that uses them.

## Checks

Every push and pull request runs a check that fails on missing English, unknown language codes or broken placeholders,
and warns about missing translations. Run it locally from the repository root:

```
python3 .github/scripts/check_backend_strings.py
```

## Versioned alert notifications

The new `localizedAlertNotifications` flag in Ruuvi Cloud selects the v1 catalogs:

* `push/alert_v1.json`: the mobile push notification texts. This is a copy of the
  `messageTemplates` in [`message.localization.json`](../message.localization.json)
  with the same wording; only the key names differ (`alert_temperature_over` is
  `alertTemperatureOver`), Polish is added, which the original does not have,
  and the movement text has no counter line, because that number is never
  shown. Each text has up to three parts separated by a blank line:
  sensor name, the sentence, and the reading.
  `{{#if alertData}}…{{else}}…{{/if}}` shows the user's own note instead of the
  sentence when they have set one; keep it and the placeholders as they are.
* `email/alert_triggered_v1.json`: triggered email copy.
* `email/alert_resolved_v1.json`: resolved email copy.
* `alerts/v1.json`: measurement names and display units for email, and short
  push sentences that are used only where `push/alert_v1.json` has no text
  (alert types newer than that file).

The measurement names in `alerts/v1.json` are copies of the app's own strings
in [`station.localization.json`](../station.localization.json), so an alert uses
the same words as the app. When the app's name for a measurement changes, change
it here too. The app identifiers are `temperature`, `air_pressure`,
`relative_humidity`, `absolute_humidity`, `dewpoint`, `signal_strength`,
`battery_voltage`, `luminosity`, `voc_index`, `nox_index`, `carbon_dioxide`,
`sound`, `sound_instant`, `sound_avg`, `sound_peak`, `pm10`, `pm25`, `pm40`,
`pm100` and `aqi`.

Every text here belongs to a case the cloud really notifies. There is none for
a reading the sensor did not report or for a cleared movement alert, because
neither sends a notification.

`message.localization.json` is not replaced; existing producers keep using it
while the flag is off, so a change to push wording must be made in both files
until then. English is the fallback per key. Preserve
placeholders; translators may change placeholder order. Use complete sentences
in the email files. Push texts stay short: a phone shows the sentence on a
single line and cuts the rest. HTML layout and numeric emphasis belong to
`ruuvi-network-templates`, not these files. The email translations,
`alerts/v1.json` and the Polish push texts are implementation drafts pending
native-speaker review.
