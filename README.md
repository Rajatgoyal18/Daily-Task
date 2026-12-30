<img src="images/banner.jpg" alt="Daily Task on three phones: the week in the calendar, the tasks of today, and the rank of the month. Below the name are the six ranks from Rookie to Legendary.">

# Daily Task

An Android app for people who want to stick to a plan. Write down tomorrow's tasks today, tick them when they are done, and climb from Rookie to Legendary every month. Your habits, a calendar with festivals and holidays, and your expenses are in the same app.

<a href="https://github.com/Rajatgoyal18/Daily-Task/raw/main/Daily-Task.apk"><img src="images/download.png" width="280" alt="Download for Android"></a>

Version 1.4, 3.3 MB, for Android 8.0 and newer. It is free, has no ads and needs no account. The app is in English.

[How to install it](#install) · [The full guide](GUIDE.md) · [All screenshots](screenshots/README.md)

## What it does

<p>
<picture>
  <source media="(max-width: 700px)" srcset="images/features-1-phone.jpg">
  <img src="images/features-1.jpg" alt="Your day: tap a task when it is done. One you missed stays on top until you do it. Your week: every task stands at its time. Tap a free hour to plan something there. Holidays: Indian festivals are built in. Add the holidays of more than 130 countries. Days off: cancel all tasks of a trip or a sick day at once. Your rank is safe.">
</picture>
</p>

<p>
<picture>
  <source media="(max-width: 700px)" srcset="images/features-2-phone.jpg">
  <img src="images/features-2.jpg" alt="Your habits: the whole week in one table. Tap a name to see how that habit goes. One habit: how much of it you followed in 1, 3, 6 or 12 months, and when the gaps were. Your months: your rank starts again every month. Every past month stays in the record. Your money: what you can still spend, as a sum for each day. Rent and recharge add themselves.">
</picture>
</p>

All tasks and amounts in the pictures are samples. There is more behind these screens:

- **Reminders** come when a task starts, and once more at 2:00 at night with everything that is still open.
- **Counters** are for things you do many times a day, such as 8 glasses of water.
- **Bonus tasks** give extra XP for what you did outside your plan.
- **A look back** opens on the 1st, with your rank, your habits and your money of the month that has ended.
- **The picture at the top** shows the weather outside and turns to night in the evening.

## Install

Do this on your phone:

1. Tap the orange **Download for Android** button above. If the browser warns that the file might be harmful, that is its usual warning for an app from outside the Play Store. Choose to download it anyway.
2. When the download is finished, tap **Open**. If that message is already gone, open the browser's menu, tap **Downloads** and then **Daily-Task.apk**.
3. The first time, Android stops your browser from installing apps. Tap **Settings** and switch on **Allow from this source**. If the phone stays on that page, go back.
4. Tap **Install**. If Google Play Protect offers to scan the app, let it.
5. Open **Daily Task**.

**For an update,** download the new file from this page and install it over the old app. Your tasks stay. Do not uninstall the old app first, because that deletes them.

If the app says that one update is needed, update **Android System WebView** in the Play Store.

## Your first day

1. Write your name if you like, or leave it empty.
2. Tap a ready task such as **Gym** or **Study 1 hour**, or the orange **+** for your own.
3. Allow notifications when Android asks. Without them, no reminder can come.

Your plan starts tomorrow, because each day locks at the midnight before it. What you do today can be added as a bonus task.

To look around first, tap **Show me with sample tasks**. Nothing in the sample is saved.

The [full guide](GUIDE.md) explains every screen with pictures.

## How the ranks work

A planned task gives 10 XP and a bonus task gives 5 XP. All planned tasks of a month together are 100%, and the share you reach decides your rank:

|  | Rank | Share of your plan |
| :---: | --- | --- |
| <img src="images/ranks/rookie.png" width="44" alt=""> | Rookie | 15% |
| <img src="images/ranks/elite.png" width="44" alt=""> | Elite | 25% |
| <img src="images/ranks/pro.png" width="44" alt=""> | Pro | 50% |
| <img src="images/ranks/master.png" width="44" alt=""> | Master | 70% |
| <img src="images/ranks/grandmaster.png" width="44" alt=""> | Grandmaster | 80% |
| <img src="images/ranks/legendary.png" width="44" alt=""> | Legendary | 95% |

On the 1st of every month you start again, and the ranks of past months stay in the app. A day off does not count, so a holiday does not cost you a rank.

## Your data

What you enter stays on your phone. The app has no server, no account and no tracking. If you use Android's own backup, your Google account can hold a copy too.

The app uses the internet for two things:

- **Holidays.** It asks Google's public calendars and [Nager.Date](https://date.nager.at/) for the holidays of India and of every country you switch on. Only the country and the year are sent.
- **Weather.** Only after you choose a place, it asks [Open-Meteo](https://open-meteo.com/). It sends the city you type or a rough position, about 10 km wide.

| Android permission | What it is for |
| --- | --- |
| Notifications | The reminders |
| Alarms | Reminders at the exact minute, also after the phone was restarted |
| Approximate location | The weather, only if you tap **Use my location** |
| Internet | The holidays and the weather |

**Save a backup from time to time.** Open **Me**, the round picture at the top right, and tap **Save** beside **Backup**. If you uninstall the app or lose the phone, the backup brings your tasks back.

## Good to know

- Amounts are in rupees (₹).
- The app is not in the Play Store, and there is no version for iPhone. New versions appear on this page, the app does not update itself.
- Some phones hold reminders back to save battery. If yours come late, allow auto-start for Daily Task in the phone's settings.

## Credits

Weather data by [Open-Meteo.com](https://open-meteo.com/), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Holidays from [Nager.Date](https://date.nager.at/) and Google's public calendars. The fonts are Shippori Mincho and Barlow, and the app is built with [Capacitor](https://capacitorjs.com/). Their licences are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
