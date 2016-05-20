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

        Intent notificationIntent = new Intent(mContext, NotificationPublisher.class);
        notificationIntent.putExtra("NOTIFICATION_ID", id);
        notificationIntent.putExtra("NOTIFICATION", notification);
        PendingIntent pendingIntent = PendingIntent.getBroadcast(mContext, id, notificationIntent, PendingIntent.FLAG_UPDATE_CURRENT);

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

        long delay = date.getTime() - System.currentTimeMillis();
        long futureInMillis = SystemClock.elapsedRealtime() + delay;

        alarmManager.set(AlarmManager.ELAPSED_REALTIME_WAKEUP, futureInMillis, pendingIntent);
    }

    public void cancelNotification()
    {
        Intent notificationIntent = new Intent(mContext, NotificationPublisher.class);
        PendingIntent pendingIntent = PendingIntent.getBroadcast(mContext, id, notificationIntent, PendingIntent.FLAG_UPDATE_CURRENT);
        alarmManager.cancel(pendingIntent);
    }
}
```