# Introduction
At first, the plan was to display home screen after user successfully logs into the app. The idea was that it would consist of news about popular destinations. 
Second part of this milestone is developing navigation drawer which would offer all application features and could be accessed from any other part of the app. 

* After further consideration, we decided to display Explore Screen right after login, instead of news alone. We decided that for the best outcome, we should incorporate travelling news to Explore Screen. That means that the Explore Screen will not only recommend travelling destinations but also display the most interesting news from the travelling world.

## Navigation drawer
Navigation drawer is shown after user swipes right. 
The image below shows screenshot of the navigation drawer consisting the links to other parts of the application. Users can choose if they want to futher explore destinations, plan actual trip, if they are starting planned trip, if they arrived on destination or if they want to check out or update their personal data.

[[images/navigationDrawer.png]]

# Problems and solutions
* When changing navigation view textview from another fragment, we should create a header view from the navigation view. We can get the navigation view from getActivity() and then get the header view with navigationView.getHeaderView(). After that, we use headerView.findViewById(R.id.EXAMPLE).

  * SOURCE: https://forums.xamarin.com/discussion/179589/change-textview-from-another-layout


   > If you mean changing a textview from an navigation view, then try this one.
   > ```c
   > NavigationView navigationView = (NavigationView)FindViewById(Resource.Id.navigationView1);
   > View headerView = navigationView.GetHeaderView(0);
   > TextView navUsername = (TextView)headerView.FindViewById(Resource.Id.edituser);
   > navUsername.Text=("Your Text Here"); 
   > ```

# Issues
[#8](https://github.com/ivancrg/vis.it/issues/8)
[#42](https://github.com/ivancrg/vis.it/issues/42)

# Tasks and assignees
* Navigation drawer task was done by Ivan Rubinić