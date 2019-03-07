As of Slab 2.0, notifications are based on the tags on a given ticket. This allows for an unlimited number of notification options. 

Currently, the different types of notifications are:

- **New Tickets**
    - Receive a notification when a new ticket with a specified tag is created.
- **SLA Breach Alerts**
    - Receive a notification when a ticket with a given tag is coming up on an SLA breach. 
- **Ticket Updates**
    - Receive a notification when a ticket with a given tag is updated. 

## Creating a New Rule
To create a new notification rule:

1. In the channel that Slab is primarily used in, run the command `@slab tag create`. Slab will respond with a button to launch the tag creator
![tag-creator](https://user-images.githubusercontent.com/3723686/53985674-1cfa0280-40d1-11e9-9bc2-943dcf8fab0f.png)

2. A dialog box will pop up with 3 fields - Tag, Channel and Notification Type. Tag is the tag used in Zendesk that you would like to be notified about. Channel is the Slack conversation that you would like those notifications to appear in. Notification type is one of the 3 notification types seen above that you would like to be notified about.
![tag-dialog](https://user-images.githubusercontent.com/3723686/53985688-28e5c480-40d1-11e9-9884-3516fa220c06.png)

## Viewing All Available Rules
To view all configured rules for tag notifications:

1. In the channel that Slab is primarily used in, run the command `@slab tag list`. Slab will direct message you with a list of the configured tag rules that are currently active.
![tag-list](https://user-images.githubusercontent.com/3723686/53985889-a1e51c00-40d1-11e9-855e-8215a7d38aa3.png)

## Updating an Existing Rule
To edit an existing notification rule:

1. In the channel that Slab is primarily used in, run the command `@slab tag update <ID>`, where ID is the ID number of the tag you'd like to update. You can retrieve the ID number from running `@slab tag list`. Slab will respond with a button to launch the tag creator.
![tag-update](https://user-images.githubusercontent.com/3723686/53986000-e2dd3080-40d1-11e9-916b-9d489a81130b.png)

2. A dialog box will pop up with 3 fields - Tag, Channel and Notification Type. Tag is the tag used in Zendesk that you would like to be notified about. Channel is the Slack conversation that you would like those notifications to appear in. Notification type is one of the 3 notification types seen above that you would like to be notified about.
![tag-update-dialog](https://user-images.githubusercontent.com/3723686/53986025-ed97c580-40d1-11e9-93e2-aff28278205d.png)

## Deleting an Existing Rule
To delete an unused rule:

1. In the channel that Slab is primarily used in, run the command `@slab tag delete <ID>`, where ID is the ID number of the tag you'd like to delete. You can retrieve the ID number from running `@slab tag list`.

2. Slab will respond with a confirmation to delete this tag. When deleted the tag will no longer appear on the tag list, and that notification configuration will stop.
![tag-delete](https://user-images.githubusercontent.com/3723686/53986171-4e270280-40d2-11e9-8c86-f69e7cab9f8d.png)