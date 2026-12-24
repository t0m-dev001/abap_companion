# BAPI, an ABAP companion

A small Windows desktop app that floats above SAP GUI and Eclipse and answers ABAP questions. It replies like a senior on a support forum: code first, exact object names, no preamble.

## What it does

- **ABAP chat** with your own API key, through Anthropic (Claude) or Google (Gemini and Gemma)
- **Reader window** for long answers
- **Workday reminders**, Monday to Friday, with times you choose
- **Desk pet** that shows whether BAPI is ready, thinking or done
- **Five dark SAP themes**, including Evening Horizon, Quartz Dark and Belize Deep
- **Out of the way:** adjustable opacity, a collapsed mode and a tray icon

## Run it

You need Windows and [Node.js](https://nodejs.org).

```
git clone https://github.com/t0m-dev001/abap_companion.git
cd abap_companion
npm install
npm start
```

Or run `setup.bat`, which installs the dependencies and lets you start the app or build it.

`npm run build` writes an installer and a portable `.exe` to `dist`.

On first start, open Settings, choose a provider and paste your API key.

## Your data

- Your API key is encrypted by Windows for your user account. The settings screen never reads it back.
- Your questions go to the provider you choose. Don't paste client code or data unless your client allows it.
- Chat history and settings stay on your computer. They are only lightly obfuscated, so treat them as readable.

## Good to know

Reminder times use the Asia/Jakarta time zone. To change it, edit `TZ` in `scheduler.js`.

## License

MIT, see [LICENSE.txt](LICENSE.txt).
