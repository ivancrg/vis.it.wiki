# Introduction
The final part of the app is connected with users arrival at the destination. Therefore, it includes all the functionalities associated with the visited location. Those functionalities are: currency converter, precise 48h weather forecast, important local news and events, interesting places to visit on the visited location and lastly, available public transportation options.

# TEMPORARY FEATURES
As the team did not manage to close the Destination screen milestone before the project's deadline, we implemented an animation that congratulates you on arriving to your destination, but actually serves as a placeholder for the Destination screen that will be implemented in future.

## Creating the confetti animation
Animation was really easy to create - we just followed the instructions given at [a GitHub page](https://github.com/DanielMartinus/Konfetti) that @lergahana found. 

Firstly, we added the dependency needed in order to create the view that is not available by default:
```java
dependencies {
      implementation 'nl.dionsegijn:konfetti:1.3.2'
}
```

After that, we can add the view to the wanted layout file as follows:
```xml
<nl.dionsegijn.konfetti.KonfettiView
        android:id="@+id/viewKonfetti"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```

The last step for creating confetti animation is writing the code which will be executed in order to start the animation:
```java
confetti.build()
             .addColors(Color.YELLOW, Color.GREEN, Color.RED, Color.BLUE, Color.CYAN)
             .setDirection(0.0, 359.0)
             .setSpeed(1f, 5f)
             .setFadeOutEnabled(true)
             .setTimeToLive(2000L)
             .addShapes(Shape.Square.INSTANCE, Shape.Circle.INSTANCE, starShape, carShape, exploreShape, locationShape, airplaneShape)
             .addSizes(new Size(16, 35f))
             .setPosition(-50f, confetti.getWidth() + 50f, -50f, -50f)
             .streamFor(300, 5000L);
```

We think that all of the methods being executed on an instance of KonfettiView are pretty straightforward to understand.

## Vibrating View
In order to make the destination screen more engaging, we created an animation on two of the Views that imitates vibration. For that purpose, we created a simple method that animates any given View.

```java
private void animateVibrate(View v){
        ObjectAnimator rotate = ObjectAnimator.ofFloat(v, "rotation", 0f, 15f, 0f, -15f, 0f); // Rotate to 15 degrees then -15 degree for one loop of rotation

        rotate.setRepeatCount(15); // Repeat the loop 15 times
        rotate.setDuration(200); // Animation play time 200 ms
        rotate.start(); // Start the animation
}
```

# Closed issues and milestones
While this Pull Request Closes #91, it doesn't close any milestones as it just marks a beginning for the Destination milestone.

# Assignees
Team members who participated in this milestone until the last edit:
* Ivan Rubinić