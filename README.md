# FossilNotify
Send audio artist/track and telegram notifications summary to watch's "custom text" widgets.

> This project does not work without [Gadgetbridge](https://codeberg.org/Freeyourgadget/Gadgetbridge/wiki/Fossil-Hybrid-HR#custom-widgets-firmware-dn1-0-2-20r-and-newer) for Fossil/Skagen and [Pebble](https://play.google.com/store/apps/details?id=coredevices.coreapp) for Pebble

## Functions
Most functions are based on currently displaing notifications (media session is also a notification)

### Telegram (org.telegram.messenger.web)
Prints last mesage sender name and number of unread messages from it in the `custom widget 1` 1st line.  
Reformats telegram's "X new messages from Y chats" and prints it as "Xc Ym" in the `custom widget 1` 2nd line.

### Music
Prints currently playing track artist/title in the `custom widget 2`. Does not show anything if music is paused.  
Supposedly works for any music player.  
Explicitly ignores tiktok.

### Total notifications
If there is no music playing, prints total number of apps with pending notifications instead of music in the `custom widget 2` 1st line.

### Steps (new!)
If there is no music playing, prints today's steps count retrieved from health connect app.

### Preview

<details>
  <summary>watch photo:</summary>

  <img width="500" height="700" alt="image" src="https://github.com/user-attachments/assets/a1013ea8-0f2d-4932-9067-7b820b8c5f5d" />
  
</details>

## Pebble
**Note!** 
Requires the new pebble [official app](https://play.google.com/store/apps/details?id=coredevices.coreapp) >= 1.0.7.10  
Also requires a watchface supporting the phone-text widget keys, such as https://github.com/alexbilevskiy/halcyon (branch `master`).

Works similar to fossil but doesn't use custom text widgets and instead interacts directly with the watchface: it sends the same 4 lines as AppMessage cstrings on keys 100–103 (`PHONE_TEXT_1..4`), up to 48 characters per line. In the watchface settings the lines are available as the "Phone: Line 1..4" widgets (`{phone1}`..`{phone4}` tokens) and can be assigned to any widget slot.

The line contents match the fossil widget layout: line 1 = Telegram sender + unread count, line 2 = Telegram "Xc, Ym" summary, line 3 = music artist / steps count, line 4 = music title / total notification count.

<details>
  <summary>no text:</summary>
  <img width="360" height="418" alt="image" src="https://github.com/user-attachments/assets/8debd0a6-688a-49a1-94d1-a135a0f45d99" />

</details>

<details>
  <summary>same 4 lines of text as fossil:</summary>
<img width="360" height="422" alt="image" src="https://github.com/user-attachments/assets/6eda33f0-22fc-4d86-a113-dea8f2607ed5" />
</details>


## Thanks
This project was created by extending an example of https://github.com/roma321m/NotificationListenerExample.

