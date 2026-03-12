Daylight saving is when the clocks go forward in the Spring and back in the Autumn. In the UK, this happens on the last Sunday in March (1 hour forward at 1am) and October (1 hour back at 2am).

This is actually a change in the time zone for the region. In the UK, we change from using Greenwich Mean Time (Time) to British Summer Time (BST). Here's what you see in the inverter data when the clocks go forward:
<br><br>
<img width="400" alt="daylight saving change" src="https://github.com/user-attachments/assets/42e17958-5eda-4a45-8c08-2829780ee20f" />
<br><br>
Data uploaded from the inverter shows the local time and time zone. At midnight, the time zone is GMT but this changes at 1am to BST. BST+0100 is showing that the time zone is now 1 hour ahead of GMT. GMT is also known as UTC (co-ordinated universal time) and is the way computers keep track of time. When the time zone is BST, it adds 1 hour to the computer time when showing the current local time.

## How does it affect my inverter

The inverter clock doesn't use time zones and always runs in local time (except for a few hours when the clocks change - more about that later). This means when you configure Grid Charge Times and Schedules, the inverter runs these using local time. So a charge time of 02:00-05:00 is always this time. In Winter, this is 02:00-05:00 GMT and in Summer, it is 02:00-05:00 BST. The upshot of this is that there is normally no need to amend your charge times or schedules when the clocks go forward or backwards if you are on a Smart tariff.

<i>The exception that you may need to check is if you are on an Economy 7 tariff. For some suppliers, cheap rates for Economy 7 are always GMT so you may need to alter your charge times so they are an hour earlier in the Summer.</i>

## How does it affect the app

When the clock changes, the local time will have a 1 hour gap or loop back 1 hour. You may see this when looking at charts in the app where you see a gap or values that don't look right:
<br><br>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/cf64fbc9-fce9-485f-b57f-614348b8ffcd" />
<br><br>

It is possible to setup charts that show the data correctly. The Energy Stats app, for example, handles charts that cross day light saving changes.