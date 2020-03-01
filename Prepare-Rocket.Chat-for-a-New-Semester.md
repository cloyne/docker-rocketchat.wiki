# Step 0: Email people to let them to know that they should download their data (if they want to)

This operation, should it fail, can delete all data for the previous semester. Hopefully people are using Rocket.Chat, and if they are they might have attachment to the messages they sent. They will be rightfully angry if you delete this without letting them know it will be gone.

# Step 1: Back-up the database

Hopefully this will automatically happen at some point. But you probably want to do a manual backup right before you start deleting data. To do this:
### Log into the mongo container
`docker exec --user root -ti rocketchat /bin/bash --login`

### Create the backup
`mongodump --host localhost --db rocketchat`

# Step 2: Delete all messages and users in database

### In rocketchat web client
Go to Administration->Rooms and delete each room individually (don't do from database or you get weird phantom room errors)

### Log into the mongo shell in the mongo container 
`mongo`

### Switch to rocketchat db
`use rocketchat`

### Delete users (that aren't admins)
`db.users.remove({roles: {$ne: "admin"}})`
(Don't exit shell yet)

# Step 3: Make all the new users

### Import people from csv (made from user email list)
TODO: Ask Ellie how to do this

### Make users active
`db.users.updateMany({active: false}, {$set: {active: true}})`

# Step 4: Promote Rocket.Chat
Help people install it, and push it at the first few councils and orientations.
