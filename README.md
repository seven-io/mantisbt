<p align="center">
  <img src="https://www.seven.io/wp-content/uploads/Logo.svg" width="250" alt="seven logo" />
</p>

<h1 align="center">seven SMS for Mantis Bug Tracker</h1>

<p align="center">
  Send SMS notifications from within issues in <a href="https://www.mantisbt.org/">Mantis Bug Tracker</a> via the seven gateway.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-teal.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/MantisBT-plugin-orange" alt="MantisBT plugin" />
  <img src="https://img.shields.io/badge/PHP-7.4%2B-purple" alt="PHP 7.4+" />
</p>

---

## Features

- **SMS from Issue View** - Send an SMS straight from any Mantis issue
- **Custom-Field-Driven** - Pull recipient phone numbers from a configurable Mantis custom field
- **Project-Level Override** - If the project description is a phone number it can take precedence over the per-user custom field

## Prerequisites

- [Mantis Bug Tracker](https://www.mantisbt.org/) installation
- A [custom field](https://support.mantishub.com/hc/en-us/articles/204274065-Adding-custom-fields) holding the recipient's mobile phone number
- A [seven account](https://www.seven.io/) with API key ([How to get your API key](https://help.seven.io/en/developer/where-do-i-find-my-api-key))

## Installation

1. Download the [latest release](https://github.com/seven-io/mantisbt/releases/latest/download/seven-mantisbt-latest.zip).
2. Extract it into `/path/to/mantisbt/plugins/`.
3. In the Mantis admin go to **Manage > Manage Plugins**.
4. Find **Seven** in the *Available Plugins* list and click **Install**.
5. Click **Seven** in the *Installed Plugins* list, paste your seven API key and configure the recipient field.

## Configuration

| Setting | Description |
|---------|-------------|
| API key | Your seven API key |
| Custom Field with Phone Number | The Mantis custom field that holds the recipient's mobile number |
| Project Phone Number Priority | If checked and the project description is numeric, that number wins over the custom field |
| Sender ID | Default sender. Up to 11 alphanumeric or 16 numeric characters |

## Usage

Open any Mantis issue and click **Send SMS**. The recipient is resolved as follows:

1. If *Project Phone Number Priority* is on **and** the project description is a numeric value - that number is used.
2. Otherwise the configured *Custom Field with Phone Number* is used.
3. You can always override the recipients manually in the SMS form.

## Support

Need help? Feel free to [contact us](https://www.seven.io/en/company/contact/) or [open an issue](https://github.com/seven-io/mantisbt/issues).

## License

[MIT](LICENSE)
