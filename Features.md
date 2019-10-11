## Scan

On the *Scan* tab swipe to initiate a scan for nearby bots. The scan takes a few seconds and lists the bots if any were found. The bots are listed with their default names and Bluetooth MAC addresses. From this list, bots can be added by clicking the add button of the corresponding bot. Refer to the graphic *Scan Results*.

<div align="center">
    <img
        width="35%"
        alt="Scan Results"
        src="https://github.com/iia/blue-switch-bots/blob/master/.github/res/img/scan.png" />
    <p>
        <b>Scan Results.</b>
    </p>
</div>

## Bots

Currently added bots are listed in this tab. The bots are listed with their names and Bluetooth MAC addresses with two buttons to configure and remove the bot. There is a status icon on the left. This icon indicates whether a bot is currently enabled or not. Refer to the graphic *List of Bots*.

:warning: **_NOTE: Initially bots are added disabled._**

<div align="center">
    <img
        width="35%"
        alt="List of Bots"
        src="https://github.com/iia/blue-switch-bots/blob/master/.github/res/img/bots.png" />
    <p>
        <b>List of Bots.</b>
    </p>
</div>

### Bot Settings

A bot can be configured with this dialog which is available by clicking on a bot's settings button. From the settings dialog a bot can be enabled/disabled and bot name/key can be updated. Refer to the graphic *Bot Configuration*.

<div align="center">
    <img
        width="35%"
        alt="Bot Configuration"
        src="https://github.com/iia/blue-switch-bots/blob/master/.github/res/img/settings.png" />
    <p>
        <b>Bot Configuration.</b>
    </p>
</div>

## SMS Format

For a received SMS to be eligible to be checked for a valid key to control a bot the intended key in the SMS body must be prefixed with *bsb::key=*. Otherwise the received SMS will be ignored for a key verification.

So for example, if the configured key of an enabled bot is *foo* then to control the bot the received SMS body must contain *bsb::key=foo*.
