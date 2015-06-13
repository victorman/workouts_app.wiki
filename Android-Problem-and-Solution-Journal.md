Since this is really my first android app I will run into a lot of problems. This is a page to have a record of those obstacles.


#### Working with Fragments
This is a problem that arose after the previous problems solution, and a subtle disagreement with the plan for this application. I plan on having multiple views shown on tablet and only one view at a time on a phone. But my phone layout specified one fragment. And after the previous solution, and after banging my head against it for some time I realized it became tied to that one fragment class `WorkoutListFragment`. So when the time came to implement `WorkoutPlanViewFragment` I could not add the fragment because it seemed to be reserved only for `WorkoutListFragment`.

_activity_welcome.xml_  
`<fragment xmlns:android="http://schemas.android.com/apk/res/android"`  
    `xmlns:tools="http://schemas.android.com/tools"`  
    `android:name="se.frand.app.workout.WorkoutListFragment"`  
    `android:layout_width="match_parent" android:layout_height="match_parent"`  
    `tools:context="se.frand.app.workout.WorkoutListFragment"`  
    `tools:layout="@android:layout/list_content"`  
    `android:id="@+id/fragment_workout_list"/>`  

This is the layout after the solution of the previous problem. Obviously it expects to show a `WorkoutListFragment`.

Then I began to think. With my large screen layout, I plan on interchanging `WorkoutPlanViewFragment` and `WorkoutPlanEditFragment`. Indeed I could use one Fragment and change the List Item's layout but I thought I'd simplify the problem. I think it still can be simpler, but I still have a problem.

**Solution:**  
So I ended up replacing fragment with relativeLayout and omitting the very part that solved the last problem. Here's the new `welcome_activity.xml`. Notice I renamed it to differentiate it from the fragment layout file `fragment_workout_list.xml`.

_activity_welcome.xml_  
`<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"`  
    `android:layout_width="match_parent" android:layout_height="match_parent"`  
    `android:id="@+id/list_workouts_fragment_segment_small"/>`  

then I added the fragment in `WelcomeActivity.java` at the end of the `onCreate()`

_WelcomeActivity.java_  
`getSupportFragmentManager().beginTransaction()`
     `.add(R.id.list_workouts_fragment_segment_small, new WorkoutListFragment())`
     `.commit();`

####  Binary XML file line #1: Error inflating class fragment
This error would occur on start up.  
> java.lang.RuntimeException: Unable to start activity ComponentInfo{se.frand.app.workout/se.frand.app.workout.WelcomeActivity}: android.view.InflateException: Binary XML file line #1: Error inflating class fragment

_activity_welcome.xml_  
`<fragment xmlns:android="http://schemas.android.com/apk/res/android"`  
`    xmlns:tools="http://schemas.android.com/tools"`  
`    android:layout_width="match_parent" android:layout_height="match_parent"`  
`    android:id="@+id/fragment_workout_list"/>`  

_WelcomeActivity.java_  
`@Override`  
`protected void onCreate(Bundle savedInstanceState) {`  
`    ...`  
`    WorkoutListFragment listFragment = ((WorkoutListFragment) getSupportFragmentManager()`  
`        .findFragmentById(R.id.fragment_workout_list));`  
`}`  

**Solution:**  
The solution was to add the following lines to activity_welcome.xml  
`android:name="se.frand.app.workout.WorkoutListFragment"`  
`tools:context="se.frand.app.workout.WorkoutListFragment"`  
`tools:layout="@android:layout/list_content"`  

Actually the reasoning isn't exactly clear to me. I guess making a WorkoutListFragment object in WelcomeActivity is not enough to let the activity know which class to run when running the fragment.