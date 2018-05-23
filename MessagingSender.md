# Messaging Senders
Sender is number that plot by admin for sending message, you can't subscribe number that not in backend list. The number that allowed to subscribe are  : FREENUM0, FREENUM1.

## Properties 

* `number` -> `String`, used to store number object id.
* `price` -> `Number`, used to store price of this number (readonly).
* `active` -> `Boolean`, used to store status active this record (readonly).


## Creating Sender
```java
MessageSender sender = new MessageSender();
sender.setNumber("FREENUM1");
sender.saveInBackground(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // sender saved, show success message
    }
});
```

## Updating Sender
```java
// saved sender
MessageSender sender;
// changing new number
sender.setNumber("FREENUM0");
sender.saveInBackground(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // sender updated, show success message
    }
});
```

## Deleting Sender
```java
// saved sender
MessageSender sender;
sender.deleteInBackground(new DeleteCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // sender deleted, show success message
    }
});
```

## Querying Sender
```java
MesosferQuery<MessageSender> query = MesosferQuery.getQuery(MessageSender.class);
query.findInBackground(new FindCallback<MessageSender>() {
    @Override
    public void done(List<MessageSender> list, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // show senders in a list
    }
});
```