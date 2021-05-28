# Introduction
Third part of application is the travelling part which follows users during their transit from home to destination. Some functionalities of this component are: displaying local time and time of arrival, weather forecast for destination and finally, the last feature is music with the possibility of implementing suggestions based on destination, time and weather.

# My trips part
First feature we decided to develop before actual travelling screen is list of all planned trips. In user profile interface button "My trips" is added below "Change password" button. After users click on it, button redirects them to list of all trips planned by logged in user. Interface which displays that list is shown in picture below.

[[ images/listOfTrips.png ]]

List of trips was implemented through recycler view which is explained in "Explore screen" page in more details.

For each trip in list users can click on button "View details". It redirects them to the following screen:

[[ images/chosenTrip.png ]] [[ images/chosenTrip1.png ]]

#RUBINICEV DIO


# Music feature
This part of the travelling screen gives the user a chance to listen to 20 different songs that are in the top-recommended music from the Shazam app.
The API used for the feature lists different songs each week.
The code that accesses Shazam API is shown below:
```java
        OkHttpClient client = new OkHttpClient().newBuilder()
                .build();
        Request request = new Request.Builder()
                .url("https://shazam.p.rapidapi.com/songs/list-recommendations?key=SHA_KEY")
                .method("GET", null)
                .addHeader("X-RapidAPI-Key", "API_KEY")
                .addHeader("X-RapidAPI-Host", "shazam.p.rapidapi.com")
                .build();
```
After accessing the API and reading the JSON answer, variable "track" gets the url for the song which is than parsed into MediaPlayer, as shown below:
```java
        JSONObject song = musicArr.getJSONObject(rand);
        track = song.getJSONObject("hub").getJSONArray("actions")
                .getJSONObject(1).getString("uri");
        MediaPlayer player = MediaPlayer.create(getContext(), Uri.parse(track));
```
The layout for music feature is shown on the image below.

![image](https://user-images.githubusercontent.com/46451875/119238288-f1dd1b80-bb41-11eb-9779-2d382650e4bd.png)

# Time feature
This part of the travelling screen gives the user information about the time at the current location following the user during travelling, and the destination city. Time at the current location is accessed through the user's phone location, and the destination time is gathered from destination latitude and longitude saved in the "My trips" part of the app and then forwarded to this part of the app.

Getting exact time at latitude and longitude is done in the method "private void getTimeZoneAPI()" which uses TimeZoneDB API.
Since the variable "destinationTime" textview is created in the main thread, the only way to change the text inside it is by calling the runOnUiThread method. So the code for the destination time feature is as follows:

```java
JSONObject timeObject = new JSONObject(myResponse);
time = timeObject.get("formatted").toString();

getActivity().runOnUiThread(new Runnable() {
      @Override
      public void run() {
             if (time.length() > 10){
                   destinationTime.setText(time.substring(time.length() - 8, time.length() - 3));
             } else {
                   destinationTime.setText("unavailable");
             }
      }
});
```
TextBox which displays time is updated through the timer which has to be stopped in case the user exists this fragment, therefore it is crucial to implement following function in the TimeFragment class.

```java
@Override
    public void onDetach(){
        super.onDetach();
        timer.cancel();
    }
```

The layout of the time feature is shown in the image below.

![Capture](https://user-images.githubusercontent.com/46451875/120026552-850acb00-bff2-11eb-9cb4-825f2e365eab.PNG)

# Weather feature
In progress...