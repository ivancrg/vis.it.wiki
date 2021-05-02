# Introduction
First step in the development of this application, is developing login and register screen. In the registration step users have to provide their full name, unique username and password. Only after they are registered users can log into the app and start using it. User information is displayed in user profile where it can also be updated, as well as where passwords can be changed.

## Main features
The following part explains every feature of this part of the app seperately.

### Sign in

The image below shows the layout and design of "Sign in screen". The code for the visual layout of the screen is in fragment_login.xml file. Function in the background of the "SIGN IN" button compares data in the username and password textboxes to information located in Heroku database through API.

[[images/signin.png]]

### Sign up

The image below shows the layout and design of "Register screen". The code for the visual layout of the screen is in fragment_register.xml file.

[[images/signup.png]] <br>

Function in the background of the "SIGN UP" button checks data inputed into textboxes, validates them and makes a post request to the Heroku database also through API using retrofit. Code below shows the Java code managing the response from database.

> ```java
>        RegisterPost registerPost = new RegisterPost(username, email, password, firstName, lastName);
>        Retrofit retrofit = Database.getRetrofit();
>        HerokuAPI herokuAPI = retrofit.create(HerokuAPI.class);
>        Call<RegisterPost> call = herokuAPI.register(registerPost);
>
>        call.enqueue(new Callback<RegisterPost>() {
>            @Override
>            public void onResponse(@NotNull Call<RegisterPost> call, @NotNull Response<RegisterPost> response) {
>                if (!response.isSuccessful()) {
>                    Log.e("/register", "notSuccessful: Something went wrong. " + response.code());
>                    Toast.makeText(view.getContext(), "Sorry, there was an error.", Toast.LENGTH_LONG).show();
>                    return;
>                }
>
>                RegisterPost postResponse = response.body();
>                assert postResponse != null;
>                switch (postResponse.getFeedback()) {
>                    case "database_error":
>                        // Database error server-side
>                        Toast.makeText(view.getContext(), "Sorry, there was an error.", Toast.LENGTH_LONG).show();
>                        break;
>                    case "username_unavailable":
>                        // Username not available
>                        Toast.makeText(view.getContext(), "Sorry, this username is already taken.", Toast.LENGTH_LONG).show();
>                        break;
>                    case "user_registered":
>                        // User is registered
>                        Toast.makeText(view.getContext(), "Congratulations, you have been successfully registered.", Toast.LENGTH_LONG).show();
>                        break;
>                }
>            }
> ```


### User profile

[[images/userProfile.png]] [[images/changePassword.png]]

The "UPDATE" button copies data from textboxes, validates it and sends a post request to database. Button "CHANGE PASSWORD" opens the fragment on the right image which validates new password with confirmed password and posts new password to Heroku database. Information avaliable in the user profile is connected to the active session user. The code managing post for password update is structered in the same way as the code shown in the previous chapter.

## Transitions
When clicking on the app icon in the feed of a phone the first thing that opens up is the splash screen which immediately transitions to the login page.
If a user does not have an account they can access the registration interface through a click on text "Not a member? Sign up now!" After logging into the app user profile can be accessed through a button in the top right corner at all pages. 
All of the transitions in the app use the same function showed below.

> ```java
> button.setOnClickListener(v -> {
>            FragmentTransaction fragmentTransaction = getActivity()
>                    .getSupportFragmentManager().beginTransaction();
>            fragmentTransaction.replace(R.id.fragment_container, new Fragment());
>            fragmentTransaction.commit();
>        });
> ```

## Instructions - Adding the loading GIF
As the loading GIF was first added to login and register processes, we decided to explain the proces of adding the GIF on this Wiki page since we presume that it will be found useful in the future.

### Creating the layout view for the GIF
Standard ImageView is not able to show GIF files. Instead, I chose to use pre-coded implementation.

Implementation that we need to add to `build.gradle (Module: vis.it.app)`:

- ```java
    implementation 'pl.droidsonroids.gif:android-gif-drawable:1.2.17'
    ```

View that we need to add to the screen on which we want to display waiting GIF:

- ```xml
    <pl.droidsonroids.gif.GifImageView
        android:id="@+id/loadingGIFId"
        android:layout_width="100dp"
        android:layout_height="100dp"
        android:src="@drawable/loading"
        android:visibility="gone" />
     ```

You also need to center it inside the screen in order to look good. In my opinion, at least.

### `Fragment.java` level variable
GifImageView for GIF so that we can access it from anywhere inside of` Fragment.java`.

```java
private pl.droidsonroids.gif.GifImageView loadingImageView;
```

### Setting `loadingImageView` from fragment's `onCreateView` method
We need to add a value to `loadingImageView`.

```java
loadingImageView = (pl.droidsonroids.gif.GifImageView) view.findViewById(R.id.loginFragmentLoading);
```

### Showing and hiding the GifImageView
You will also need to pick appropriate places to show/hide the GIF which can be done as easy as it gets.

```java
// Showing the waiting GIF
loadingImageView.setVisibility(View.VISIBLE);

// Hiding the waiting GIF
loadingImageView.setVisibility(View.GONE);
```

## Problems and solutions

* When using Retrofit2 and executing its tasks, we should be careful concerning the sequency of executing the tasks. Upon calling the method that deals with network requests, downloading data etc., we should keep in mind that the method itself might not be fully executed before the program continues onto the next line. It will continue to execute in the background thread and this can lead to many undetected problems synchronisation-wise.
  * specifically in our app, user's information after updating still stayed the same because the method for updating executes slower than the method for retrieving the data


## Issues
[#1](https://github.com/ivancrg/vis.it/issues/1)
[#3](https://github.com/ivancrg/vis.it/issues/3)
[#4](https://github.com/ivancrg/vis.it/issues/4)
[#5](https://github.com/ivancrg/vis.it/issues/5)
[#6](https://github.com/ivancrg/vis.it/issues/6)
[#34](https://github.com/ivancrg/vis.it/issues/34)
[#35](https://github.com/ivancrg/vis.it/issues/35)
[#36](https://github.com/ivancrg/vis.it/issues/36)
[#37](https://github.com/ivancrg/vis.it/issues/37)

## Tasks and assignees
Following list shows an overview of tasks and team members who have chosen to do them:
* Splash screen - Vanja Ljubobratović
* Login and register (interface) - Hana Rut Lerga
* Login and register (database connection) - Ivan Rubinić 
* User profile (interface) - Ivana Štimac
* User profile (database connection) - Karlo Graf
* Password hashing and information validation - Ivan Rubinić
* Pull request for splash screen - merged by Ivan Rubinić
* Pull request for login and register - merged by Vanja Ljubobratović
* Pull request for user profile - merged by Vanja Ljubobratović
* Pull request for password hashing and information validation - reviewed by Ivana Štimac and Hana Rut Lerga, merged by Ivana Štimac