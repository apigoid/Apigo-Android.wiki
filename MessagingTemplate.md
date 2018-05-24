# Messaging Templates
Template is string content message that can possible to custom value by variable with prefix `#`. eg. Hi `#name`, please use this code `#code` to redeem point.

## Properties

* `title` -> `String`, used to store of title template.
* `content` -> `String`, used to store template content.
* `approved` -> `Boolean`, approved status of this template (readonly).


## Creating Template
```java
MessageTemplate template = new MessageTemplate();
template.setContent("Dapatkan diskon belanaja s.d 50% dengan menukarkan kode #kode ini.");
template.setTitle("Promo Akhir Tahun");
template.saveInBackground(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // template saved, show success message        
    }
});
```

## Updating Templates
```java
// saved template
MessageTemplate template;
template.setContent("Dapatkan diskon belanaja s.d 70% dengan menukarkan kode kupon berikut #kode.");
template.setTitle("Promo Awal Tahun");
template.saveInBackground(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // template saved, show success message        
    }
});
```

## Deleting Templates
```java
MessageTemplate template;
template.deleteInBackground(new DeleteCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // template deleted, show success message
    }
}); 
```

## Querying Templates
```java
MesosferQuery<MessageTemplate> query = MesosferQuery.getQuery(MessageTemplate.class);
query.findInBackground(new FindCallback<MessageTemplate>() {
    @Override
    public void done(List<MessageTemplate> list, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // show templates in a list
    }
});
```