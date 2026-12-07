# Nunc Quantum

If you pay for several AI services, checking how much you have used means opening a different console for each one. Nunc Quantum puts the number you care about in your Mac's menu bar, for example `Grok 12%` or `$3.40`, and lists every source in its menu with today, this week, and the reset time.

![The menu, one row per source](docs/screenshots/nuncquantum_menu.jpg)

![The menu with every source listed](docs/screenshots/nuncquantum_menu_all_sources.jpg)

![Sources in Settings](docs/screenshots/nuncquantum_settings.jpg)

Download the latest version from [Releases](https://github.com/diligiteiust/NuncQuantum-App/releases/latest) or from [diligiteiustitiam.world/nuncquantum](https://diligiteiustitiam.world/nuncquantum/). It needs macOS 14 or later.

This public repository is for [issues](https://github.com/diligiteiust/NuncQuantum-App/issues), documentation, and the agent skill. The app source is private.

## Sources

Agents report their own usage. Each one writes a JSON file to `~/NuncQuantum/usage/` (the folder can be changed in Settings). The contract is [skills/nunc-quantum/references/FORMAT.md](skills/nunc-quantum/references/FORMAT.md).

Nunc Quantum can also read some services directly with an API key: xAI (management key and team ID), OpenAI (admin key), Anthropic (Admin API key), OpenRouter, and DeepSeek. Keys are stored in the macOS Keychain. They are never written to the folder, logged, or shown in the menu.

## Install the skill

On first launch the app offers to install the skill for the agents it finds on your Mac, copy it, or save it to a folder. From a terminal:

```sh
npx skills add diligiteiust/NuncQuantum-App -g
```

Or copy `skills/nunc-quantum` into your agent's skills folder.

## Premium

Every download starts with a 7-day free trial. After that, Premium is $4.99 a year or $14.99 once. Buy it at [diligiteiustitiam.world/nuncquantum/premium](https://diligiteiustitiam.world/nuncquantum/premium/), then paste the license key from the email in Settings, under Premium. Lost your key? See [Retrieve your license](https://diligiteiustitiam.world/license/).

## Support

Please [open an issue](https://github.com/diligiteiust/NuncQuantum-App/issues) for bugs, questions, and feature requests.
