Welcome to the slab wiki!

SLAB, or SLABot, is a Slack application written in Go that is designed to connect Zendesk to Slack and help tech support teams stay on top of SLAs. 

SLAB has two functions - send notifications to a given Slack channel on upcoming SLA breaches, and keep track of someone designated to triage incoming tickets. 

This app utilizes [version 2](https://developer.zendesk.com/rest_api/docs/core/introduction) of the Zendesk API and a forked version of 0.1.0 of the [nlopes/slack](https://github.com/nlopes/slack) API wrapper. 

Based on a value in the configuration, SLAB will make periodic requests to a Zendesk instance and grab the latest updated/created tickets. The app scans these tickets for SLAs that have not been achieved and compares them to configurable time limits. If the SLA is within 3 hours, the app will send a notification with increasing severity until the ticket has been answered. 

The triage assist feature of the app designates a user from your Slack instance as `Triager`. As of [a7002ee](https://github.com/TylerConlee/slab/commit/a7002eefff232f5052ffdfd6aca529794ace409b), the only features related to the triager are `set` and `whois`. The roadmap for this project includes notifying the designated `Triager` to any new tickets that come in, as well as direct notifications for any upcoming SLA breaches. 