# Managing User

Apigo provide a specialized bucket User that automatically handles much of the functionality required for user management. With this bucket, you’ll be able to manage user account functionality in your app.

## Signing Up

The first thing your app will do is probably ask the user to register. The following code illustrates a typical sign up:

```java
// create new instance of Mesosfer User
MesosferUser user = new MesosferUser();

// set default field
user.setUsername("user.one");
user.setPassword("user1234");
user.setEmail("user.one@mesosfer.com");

// set custom field
user.put("dateOfBirth", new Date());
user.put("height", 177.5);
user.put("weight", 78);
user.put("isMarried", true);
user.put("myObject", new JSONObject());
user.put("myArray", new JSONArray());

// execute register user asynchronous
user.signUpInBackground(new SignUpCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // register succeeded
    }
}); 
```

This call will `asynchronously` create a new user in your Mesosfer App. Before it starts, the call will checks to make sure that the `email` are unique. Also, it also securely hashes the `password` in the cloud using bcrypt. We never store passwords in plaintext, nor transmit passwords back to the client in plaintext.

If a register isn’t successful, you should read the `MesosferException` that is returned. The most likely case is that the `email` has already been taken by another user. You should communicate this to your user clearly, and ask them to try a different `email`.

## Logging In

After you allow users to register, you need be able to let them log in to their account in the future. To do this you can use several method for handling action in login process.

After you allow users to register, you need be able to let them login to their account in the future. To do this, you can use the class method `logInInBackground`.

```java
MesosferUser.logInInBackground("myUsername", "myPlainPassword", new LogInCallback() {
    @Override
    public void done(MesosferUser user, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // log in succeeded
    }
});
```

## Session

It would be bothersome if the user had to login every time they open your app. You can avoid this by using the cached `currentUser` object.

Whenever you use any `register` or `login` methods, the user is cached on disk. You can treat this cache as a session, and automatically assume the user is logged in:

```java
MesosferUser user = MesosferUser.getCurrentUser();
if (user != null) {
    // user logged in, open main activity
} else {
    // session not found, open login activity
}
```

## Log Out

You can clear the current user by logging them out:

```java
MesosferUser.logOutInBackground(new LogOutCallback() {
    @Override
    public void done(MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // log out succeeded
    }
});
```

## Querying

To query for users, you need to use the special user query:

```java
MesosferQuery<ParseUser> query = MesosferUser.getQuery();
query.whereEqualTo("gender", "female");
query.findInBackground(new FindCallback<MesosferUser>() {
    public void done(List<MesosferUser> objects, MesosferException e) {
        // check if there is an exception happen
        if (e != null) {
            // handle the exception
            return;
        }

        // query succeeded
    }
});
```

In addition, you can use `get` to get a `MesosferUser` by id.