# Send Message
This module is handling function for sending sms, mms, or ussd with 4 types sending method :

* `Direct` -> This method used to sending direct message.
* `BroadCast` -> This method used to sending broadcast message refer to group name in _MessageRecipient.
* `Template` -> This method used to sending message with template refer to templateId in _MessageTemplate.
* `BroadCast with Template` -> this method used to sending message refer to _MessageRecipient and _MessageTemplate.  

## Send Template
### Properties 

* `sender` -> `String`, sender number, refer to data in `MessageSender`.
* `recipient` -> `String`, recipient number.
* `templateId` -> `String`, objectId, refer to data in `MessageTemplate`.
* `params` -> `String`, json object string that replace template variable eg. `{"kode":"918"}`.
* `sandBox` -> `Boolean`, default `false`, set `true` if you want to store data only.

### Sending Message
```java
Message message = new Message.BuilderDirectTemplate()
    .setSender(MessageSender.createWithoutData(MessageSender.class, "SENDER_ID"))
    .setRecipient(MessageRecipient.createWithoutData(MessageRecipient.class, "RECIPIENT_ID"))
    .setTemplate(MessageTemplate.createWithoutData(MessageTemplate.class, "TEMPLATE_ID"))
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

## Send Template BroadCast
### Properties 

* `sender` -> `String`, sender number, refer to data in `MessageSender`.
* `group` -> `String`, group name, refer to data in `MessageRecipient`.
* `templateId` -> `String`, objectId, refer to data in `MessageTemplate`.
* `sandBox` -> `Boolean`, default `false`, set `true` if you want to store data only.

### Sending Message
```java
Message message = new Message.BuilderBroadcastTemplate()
    .setSender(MessageSender.createWithoutData(MessageSender.class, "SENDER_ID"))
    .setTemplate(MessageTemplate.createWithoutData(MessageTemplate.class, "TEMPLATE_ID"))
    .setGroup("EyroDev")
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