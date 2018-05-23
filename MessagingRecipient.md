# Messaging Recipients
Recipient is number that plot by user for receiving message. This module is used to send broadcast, with template, and broadcast with template.

## Properties

* `number` -> `String`, used to store number of recipient validate min.9 max.15 start with 62.
* `group` -> `String`, used to store group name.
* `params` -> `Object`, used to store params value of template validate json object string.


## Creating Recipient
```java
MessageRecipient recipient = new MessageRecipient();
recipient.setNumber("6281234567890");
recipient.setGroup("IT");

Map<String, String> map = new HashMap<>();
map.put("kode", "901");
recipient.setParams(map);

recipient.saveInBackground(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // recipient saved, show success message
    }
});
```

## Updating Recipient
```java
// saved sender
MessageRecipient recipient;
// changing data
recipient.setNumber("6281234234234");
recipient.setGroup("Staff");

Map<String, String> map = new HashMap<>();
map.put("kode", "902");
recipient.setParams(map);

recipient.saveInBackground(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // sender recipient, show success message
    }
});
```

## Deleting Recipient
```java
// saved recipient
MessageRecipient recipient;
recipient.deleteInBackground(new DeleteCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // recipient deleted, show success message
    }
}); 
```

## Querying Recipient
request :
```java
MesosferQuery<MessageRecipient> query = MesosferQuery.getQuery(MessageRecipient.class);
query.findInBackground(new FindCallback<MessageRecipient>() {
    @Override
    public void done(List<MessageRecipient> list, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // show recipients in a list
    }
});
```