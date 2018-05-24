# Send Message
This module is handling function for sending sms, mms, or ussd with 4 types sending method :

* `Direct` -> This method used to sending direct message.
* `BroadCast` -> This method used to sending broadcast message refer to group name in _MessageRecipient.
* `Template` -> This method used to sending message with template refer to templateId in _MessageTemplate.
* `BroadCast with Template` -> this method used to sending message refer to _MessageRecipient and _MessageTemplate.


## Send Direct (Single)
### Properties 

* `sender` -> `String`, sender number, refer to data in _MessageSender.
* `recipient` -> `String`, recipient number.
* `content` -> `String`, content message validate up to 160 characters.
* `sandBox` -> `Boolean`, default `false`, set `true` if you want to store data only.

### Sending Message
```java
Message message = new Message.BuilderDirect()
        .setSender(MessageSender.createWithoutData(MessageSender.class, "2JK2569eVw"))
        .setRecipient(MessageRecipient.createWithoutData(MessageRecipient.class, "RECIPIENT_OBJECT_ID"))
        .setContent("Test send sms from Android")
        .setSandbox(true)
        .setMessageType(MessageType.SMS)
        .build();
message.sendMessageInBackground(new SendMessageCallback() {
    @Override
    public void done(List<MessageLog> logs, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // message sent, show success message
    }
});
```

## Send BroadCast
### Properties 

* `sender` -> `String`, sender number, refer to data in `MessageSender`.
* `group` -> `String`, group name, refer to data in `MessageRecipient`.
* `content` -> `String`, content message validate up to 160 characters.
* `sandBox` -> `Boolean`, default `false`, set `true` if you want to store data only.

### Sending Message
```java
Message message = new Message.BuilderBroadcast()
        .setSender(MessageSender.createWithoutData(MessageSender.class, "SENDER_OBJECT_ID"))
        .setGroup("Apigo")
        .setContent("Test broadcast sms from Android")
        .setSandbox(true)
        .setMessageType(MessageType.SMS)
        .build();
message.sendMessageInBackground(new SendMessageCallback() {
    @Override
    public void done(List<MessageLog> logs, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // message sent, show success message
    }
});
```

## Send Template
### Properties 

* `sender` -> `String`, sender number, refer to data in `MessageSender`.
* `recipient` -> `String`, recipient number.
* `templateId` -> `String`, objectId, refer to data in `MessageTemplate`.
* `params` -> `String`, json object string that replace template variable eg. `{"kode":"918"}`.
* `sandBox` -> `Boolean`, default `false`, set `true` if you want to store data only.

### Sending Message
```

```

## Send Template BroadCast
### Properties 

* `sender` -> `String`, sender number, refer to data in `MessageSender`.
* `group` -> `String`, group name, refer to data in `MessageRecipient`.
* `templateId` -> `String`, objectId, refer to data in `MessageTemplate`.
* `sandBox` -> `Boolean`, default `false`, set `true` if you want to store data only.

### Sending Message
```

```


