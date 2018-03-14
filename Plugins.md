This page contains information about the plugins available within Slab and how they can be configured/used.

## Twilio

The first plugin, Twilio, allows Slab to send SMS messages to a given number on upcoming SLA breaches. To start using the Twilio plugin, the following configuration must be added to the `config.toml`:

```
[Plugins]
    [Plugins.Twilio]
        AccountID = "YOUR-ACCOUNT-ID"
        Auth = "YOUR-AUTH-TOKEN"
```

The required fields for Twilio to be activated are the account ID and the auth token. Both of these can be found in the [Twilio console](https://twilio.com/console). 
Once Slab has been started, the `from` and `to` phone numbers will have to be set. Having the configurable phone numbers within Slack allows you to change these numbers at any time to account for different regions and different targets. With those numbers set, when an SLA reminder message is sent to Slack, an SMS will also be sent. 

### Twilio Commands

- **@slab twilio set `phone-number`** - Sets the "to" phone number, where the SMS messages are sent.
- **@slab twilio unset** - Returns the "to" phone number to the original "none" value. 
- **@slab twilio configure `phone-number`** - Sets the "from" phone number, where the SMS messages are sent from.
- **@slab twilio status** - Returns the current state of the Twilio plugin. Includes if the plugin is enabled/disabled, the to phone number and the from phone number.
- **@slab twilio enable** - Enables the Twilio plugin. The Twilio plugin will only send messages if it is enabled.
- **@slab twilio disable** - Disables the Twilio plugin. The Twilio plugin will only send messages if it is enabled.