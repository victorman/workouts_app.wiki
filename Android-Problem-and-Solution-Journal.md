Since this is really my first android app I will run into a lot of problems. This is a page to have a record of those obstacles.

####  Binary XML file line #1: Error inflating class fragment
This error would occur on start up.

_activity_welcome.xml_  
`<fragment xmlns:android="http://schemas.android.com/apk/res/android"`  
    `xmlns:tools="http://schemas.android.com/tools"`  
    `android:layout_width="match_parent" android:layout_height="match_parent"`  
    `android:id="@+id/fragment_workout_list"/>`  

_WelcomeActivity.java_  
`@Override`  
`protected void onCreate(Bundle savedInstanceState) {`  
`...`  
`WorkoutListFragment listFragment = ((WorkoutListFragment) getSupportFragmentManager()`  
            `.findFragmentById(R.id.fragment_workout_list));`  
`}`  

**Solution:**  
The solution was to add the following lines to activity_welcome.xml
`android:name="se.frand.app.workout.WorkoutListFragment"`
`tools:context="se.frand.app.workout.WorkoutListFragment"`
`tools:layout="@android:layout/list_content"`

Actually the reasoning isn't exactly clear to me. I guess making a WorkoutListFragment object in WelcomeActivity is not enough to let the activity know which class to run when running the fragment.