# Introduction
First step in the development of this application, is developing login and register screen. In the registration step users have to provide their full name, unique username and password. Only after they are registered users can log into the app and start using it. User information is displayed in user profile where it can also be updated, as well as where passwords can be changed.

## Main features
--pod ovaj naslov idu 3 podnaslova


### Sign in

[[images/signin.png]]

--detaljnije opisan backend dijela s kopiranim važnim dijelovima koda (ako su stvarno važni) za sign in layout pa screenshot kako izgleda

### Sign up

[[images/signup.png]]

--detaljnije opisan backend dijela s kopiranim važnim dijelovima koda za sign up layout pa screenshot kako izgleda

### User profile

[[images/userProfile.png]]

[[images/changePassword.png]]

--detaljnije opisan backend dijela s kopiranim važnim dijelovima koda za user profile layout pa screenshot kako izgleda + opisati isto tako i backend update-a i možda screenshot toga

## Transitions
When clicking on the app icon in the feed of a phone the first thing that opens up is the splash screen which immediately transitions to the login page.
If a user does not have an account they can access the registration interface through a click on text "Not a member? Sign up now!" After logging into the app user profile can be accessed through a button in the top right corner at all pages.

## Problems and solutions
* When changing navigation view textview from another fragment, we should create a header view from the navigation view. We can get the navigation view from getActivity() and then get the header view with navigationView.getHeaderView(). After that, we use headerView.findViewById(R.id.EXAMPLE).

SOURCE: https://forums.xamarin.com/discussion/179589/change-textview-from-another-layout

If you mean changing a textview from an navigation view, then try this one.
```c
NavigationView navigationView = (NavigationView)FindViewById(Resource.Id.navigationView1);
View headerView = navigationView.GetHeaderView(0);
TextView navUsername = (TextView)headerView.FindViewById(Resource.Id.edituser);
navUsername.Text=("Your Text Here");
```
* When using Retrofit2 and executing its tasks, we should be careful concerning the sequency of executing the tasks. Upon calling the method that deals with network requests, downloading data etc., we should keep in mind that the method itself might not be fully executed before the program continues onto the next line. It will continue to execute in the background thread and this can lead to many undetected and synchronisation-wise problems.
  * Specifically, in our app, after updating users information, it still displayed old information (before update) because method for updating is slower than method for getting data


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
* Pull request for splash screen - merged by Ivan Rubinić
* Pull request for login and register - merged by Vanja Ljubobratović
* Pull request for user profile - merged by Vanja Ljubobratović

