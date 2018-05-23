# Managing Objects

Storing data on Apigo is built around the `MesosferObject`. Each `MesosferObject` contains key-value pairs of JSON-compatible data. This data is using schema, which means that you need to specify ahead of time what keys exist on each `MesosferObject` from our Apigo Cloud. Then you can simply set a key-value pairs you want to save, and our backend will store it.

For example, let's say you set a Beacon parameters. A single `MesosferObject` could contain :

```json
{
    "isActive":true, 
    "major":1, 
    "name":"Beacon One", 
    "minor":284, 
    "proximityUUID":"CB10023F-A318-3394-4199-A8730C7C1AEC"
}
```

Keys must be alphanumeric strings. Values can be Strings, Numbers, Dates, Booleans, or even Arrays and Objects - anything that can be JSON-encoded.

## Saving Objects

Let’s say you want to save the Beacon described above to the Apigo Cloud. The interface is similar to a Map, plus the `saveInBackground` method:

```java
MesosferObject data = new MesosferObject("Beacon");
// set data
data.put("name", "Beacon One");
data.put("proximityUUID", "CB10023F-A318-3394-4199-A8730C7C1AEC");
data.put("major", 1);
data.put("minor", 284);
data.put("isActive", true);
data.put("timestamp", new Date());
// execute save data
data.saveInBackground(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // data saved, show success message
    }
});

```

## Retrieve an Object

If you need to fetch a data with the latest data that is in the cloud, you can call the fetchAsync method like so:

```java
// create data from existing objecId
MesosferObject data = MesosferObject.createWithoutData("Beacon", "objectId");
// fetching the data
data.fetchInBackground(new GetCallback<MesosferObject>() {
    @Override
    public void done(MesosferObject object, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // fetch data succeeded
    }
});

```

To get the values out of the `MesosferObject`, there’s a getX method for each data type:

```java
    boolean isActive = data.getBoolean("isActive"); 
    int major = data.getInt("major"); 
    String name = data.getString("name"); 
    int minor = data.getInt("minor"); 
    String proximityUUID = data.getString("proximityUUID");
```

If you don’t know what type of data you’re getting out, you can call `get(key)`, but then you probably have to cast it right away anyways. In most situations you should use the typed accessors like `getString`.

The three special values have their own accessors:
```java
String objectId = data.getObjectId();
Date updatedAt = data.getUpdatedAt();
Date createdAt = data.getCreatedAt();
```

## Updating Objects

After getting the data, you can update your data that stored in cloud using method `saveInBackground`.

```java
MesosferObject data; // fetched data
// set data
data.setData("name", "Beacon Two");
data.setData("proximityUUID", "CB10023F-A318-3394-4199-A8730C7C1AEC");
data.setData("major", 2);
data.setData("minor", 284);
data.setData("isActive", false);
data.setData("timestamp", new Date());
// execute save data
data.saveInBackground(new SaveCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // data updated, show success message
    }
});
```

## Deleting Object

To delete a data from the Apigo Cloud, use method `deleteInBackground`:

```java
MesosferData data;
data.deleteInBackground(new DeleteCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // data deleted successfully
    }
});
```

## Data Types

So far we’ve used values with type `String`, `Integer`, `boolean`. Apigo also supports `float`, `java.util.Date`, and `JSONObject.NULL`.

You can nest `JSONObject` and `JSONArray` objects to store more structured data within a single `MesosferObject`. Overall, the following types are allowed for each field in your object:

- String => `String`
- Number => primitive numeric values such as `int`s, `double`s, `long`s, or `float`s
- Bool => `boolean`
- Array => `JSONArray`
- Object => `JSONObject`
- Date => `java.util.Date`
- Null => `JSONObject.NULL`

Some examples:

```java
int myNumber = 42;
String myString = "the number is " + myNumber;
Date myDate = new Date();

JSONArray myArray = new JSONArray();
myArray.put(myString);
myArray.put(myNumber);

JSONObject myObject = new JSONObject();
myObject.put("number", myNumber);
myObject.put("string", myString);

ParseObject bigObject = new ParseObject("BigObject");
bigObject.put("myNumber", myNumber);
bigObject.put("myString", myString);
bigObject.put("myDate", myDate);
bigObject.put("myArray", myArray);
bigObject.put("myObject", myObject);
bigObject.put("myNull", JSONObject.NULL);
bigObject.saveInBackground();
```