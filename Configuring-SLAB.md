# Configuring SLAB

The configuration `.toml` contains everything that SLAB needs in order to know where to get the tickets from, and where to send the tickets to, as well as what the SLA structure looks like. This allows for complete customization of SLA policies and means that SLAB is flexible enough for use with any Zendesk or Slack instance.


## Example Configuration
Within your configuration file, you should have this structure:

```
UpdateFreq = "10m"
LogLevel = "Debug"
[Zendesk]
    User = "YOUR-ZENDESK-USERNAME"
    APIKey = "YOUR-ZENDESK-API-KEY"
    URL = "URL-TO-YOUR-ZENDESK-INSTANCE"
[Slack]
    APIKey="YOUR-API-KEY"
    ChannelID="TARGET-CHANNEL-ID"
[SLA]
    [SLA.LevelOne]
        Tag = "platinum"
        Low = "8h"
        Normal = "4h"
        High = "1h"
        Urgent = "59m"
        Notify = true
    [SLA.LevelTwo]
        Tag = "gold"
        Low = "8h"
        Normal = "4h"
        High = "1h"
        Urgent = "59m"
        Notify = true
    [SLA.LevelThree]
        Tag = "silver"
        Low = "8h"
        Normal = "4h"
        High = "1h"
        Urgent = "59m"
        Notify = true
    [SLA.LevelFour]
        Tag = "standard"
        Low = "8h"
        Normal = "4h"
        High = "1h"
        Urgent = "59m"
        Notify = false
```

## Configuration Definitions

`UpdateFreq` - in the form of 8h, 9m, 1s, etc. Used to set the update loop. Default should be set to `10m`.

`LogLevel` - sets the log level output level. `debug`, `info` and `notice` are valid options

`Zendesk` - This category contains the configuration options for connecting to a Zendesk instance. 
  - `User` - the user associated with your Zendesk API login. Should end in `+token` (ex. `tyler@test-account.com+token`)
  - `APIKey` - the API key associated with your Zendesk API login. 
  - `URL` - the URL to your Zendesk instance (ex. `https://test.zendesk.com`)

Zendesk user and API key can be found within the Settings of your Zendesk instance. More information can be [found here](https://developer.zendesk.com/rest_api/docs/core/introduction) on generating a Zendesk API key and username.  

`Slack` - This category contains the configuration options for connecting to a Slack instance.
  - `APIKey` - the bot user key associated with your Slack app.  
  - `ChannelID` - the ID of the channel SLAB should post to/monitor. [tylerconlee/slack-channels](https://github.com/TylerConlee/slack-channels) can provide the ID.

The Slack integration is done as part of a [bot user](https://api.slack.com/bot-users) in Slack. Once that has been set up, you're given a token for your bot.

`SLA` - SLA configuration is separated in to 4 tiers of policies. Each tier contains the same configuration options.
  - `SLA.LevelOne` - The configuration options related to the first tier or policy. Because the configuration is identical for other policies, the only change is the name of the tier (ex. `LevelOne`, `LevelTwo`, etc)
    - `Tag` - (string) The Zendesk tag associated with the policy. The policy must be determined by an [organization level field](https://support.zendesk.com/hc/en-us/articles/203662076-Adding-custom-fields-to-organizations) within Zendesk. This is used in the notification sent to Slack to differentiate ticket levels.
    - `Low` - (time) A time limit set for the SLA at the **Low** priority in Zendesk. Values must be in the format of `3h` or `45m`.  
    - `Normal` - (time) A time limit set for the SLA at the **Normal** priority in Zendesk. Values must be in the format of `3h` or `45m`. 
    - `High` - (time) A time limit set for the SLA at the **High** priority in Zendesk. Values must be in the format of `3h` or `45m`. 
    - `Urgent` - (time) A time limit set for the SLA at the **Urgent** priority in Zendesk. Values must be in the format of `3h` or `45m`. 
    - `Notify` - (boolean) If set to `true`, Slack messages sent with under an hour remaining on the policy will contain an `@here` to send a notification to everyone in the channel of an upcoming breach. `false` will send a normal message.

SLA times are in the form of 8h, 9m, 1s, etc. Up to 4 different SLA policies can be active at a given time.