SLAB works with the concept of a role referred to as a triager. This triager role is a person dedicated to assigning priorities to incoming tickets and ensuring that tickets nearing SLA breaches. With SLAB, that person is set by `@botname set`. You can check who is currently listed as triager by `@botname whois`

In future versions of SLAB, the person set as triager would then get notified on ticket creation of any new ticket, allowing them to triage tickets as soon as they come in. These notifications will be sent ephemerally, meaning only the person set as triager will see them. 

Along with that functionality, a new configuration option will be added to enable/disable the triager role, as not every team will utilize that side of the app. 

In the config, to enable the triager role, add:

```
Triager = true
```
