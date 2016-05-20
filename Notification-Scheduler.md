```java
import android.app.AlarmManager;
import android.app.Notification;
import android.app.PendingIntent;
import android.content.Context;
import android.content.Intent;
import android.os.SystemClock;
import android.support.v4.app.NotificationCompat;
import android.view.View;

import com.example.Activities.MainActivity;
import com.example.Object;
import com.example.R;

import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class NotificationScheduler
{
    //this is a generic object that we pass with all data that we want display in the notification
    private Object object;

    //also we asociate an id for the notification for make it unique
    private int id;
    private Context mContext;

    //we use this alarm manager to create the alarm with the notification
    private AlarmManager alarmManager;

    public NotificationScheduler(Context mContext, Object object)
    {
        this.mContext = mContext;
        this.object = object;
        this.id = Integer.parseInt(object.getId());
        this.alarmManager = (AlarmManager) mContext.getSystemService(Context.ALARM_SERVICE);
    }
    
    //This method will create our custom Notification and return it.
    public Notification getDefaultNotification(int id, Object object)
    {
        //In this example we use NotificationCompat
        NotificationCompat.Builder builder = new NotificationCompat.Builder(mContext);

        //We create two intents, the main intent would be executed when the user click into the notification
        //and launch the MainActivity, and a second PendingIntent, in that intent we put into the main Intent.
        //this pendidng intent would be asocited with the alarm that we would create after.
        Intent intent = new Intent(mContext, MainActivity.class);
        PendingIntent pi = PendingIntent.getActivity(mContext, id, intent, PendingIntent.FLAG_UPDATE_CURRENT);

        //In this part we set up the Notification, we configure their icon, title, message, ticker and display time.
        builder.setSmallIcon(R.mipmap.ic_launcher_filmsfy)
                .setWhen(System.currentTimeMillis())
                .setContentTitle("New Notification from Object")
                .setContentText(object.getTitle() + " " + "has a message")
                .setTicker("New Notification")
                .setContentIntent(pi);

        return builder.build();
    }
    
    //This method will send the notification with the alarm
    public void scheduleNotification()
    {
        //We create our custom notification passing the id and the object data that the notification will display.
        Notification notification = getDefaultNotification(id, object);
        //We create an Intent to the class that will do the publish of the notification, in this case this class will be a Broadcast Receiver
        Intent notificationIntent = new Intent(mContext, NotificationPublisher.class);

        //The next step is asociate to the intent the id and our notification.
        notificationIntent.putExtra("NOTIFICATION_ID", id);
        notificationIntent.putExtra("NOTIFICATION", notification);

        //Create a PendingIntent and put into our notificationIntent and our id.
        PendingIntent pendingIntent = PendingIntent.getBroadcast(mContext, id, notificationIntent, PendingIntent.FLAG_UPDATE_CURRENT);

        //Int this part we calculate the date in millis that the notification will be show.
        SimpleDateFormat fmtIn = new SimpleDateFormat("yyyy-MM-dd");
        Date date = null;
        try
        {
            date = fmtIn.parse(object.getDate());
        }
        catch (ParseException e)
        {
            e.printStackTrace();
        }
        
        //Calculate the delay of the future date and the current date
        long delay = date.getTime() - System.currentTimeMillis();
        //We add this delay to the current time of the app and save it in a varible.
        long futureInMillis = SystemClock.elapsedRealtime() + delay;
        
        //Set the allarm with the specified time in millis and our PendingIntent with our custom notification
        alarmManager.set(AlarmManager.ELAPSED_REALTIME_WAKEUP, futureInMillis, pendingIntent);
    }

    //This method give us the possibility of cancel an active notification before it will be displayed
    public void cancelNotification()
    {
        Intent notificationIntent = new Intent(mContext, NotificationPublisher.class);
        PendingIntent pendingIntent = PendingIntent.getBroadcast(mContext, id, notificationIntent, PendingIntent.FLAG_UPDATE_CURRENT);
        alarmManager.cancel(pendingIntent);
    }
}
```