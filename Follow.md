## What is Follow? 
<u></u>
```
- The Follow application notifies alarm and way to destination altogether 
  when user make an event based on providing schedule and calendar

- Follow는 시간표와 달력을 기반으로 제공하여 사용자가 일정을 추가하면, 
  일정을 수행하는데 늦지 않게 도착할 수 있도록 알람과 함께 경로를 제공해주는 어플리케이션이다.
```
<br></br>

## Which functions does Follow have? 
<u></u>
1. Schedule.
- It is possible to set regulary schedule with start time and departure and destination and so on.
2. Calendar.
- It is possible to make an event with basic info.
3. Alarm.
- It is possible to set an alarm manually.
- If user set some schedule or make some events, the alarm will be set automatically. 
4. Searching the route.
- If user set some schedule or make some events, searching the way from departure to destination will be worked automatically. 
<br>And then, user can check the result how to get destination.
<br></br>
<br></br>

## How was the Follow developed?
- Basically schedule and calendar and alarm was developed based on open sources.
- For implementing map and searching the way, Google Map API, Google places API and Odysay API were used.
- All data of schedule and events are stored in SQL database which is provided in Android Studio itself.
- The key function of Follow is searching the way is worked automatically.<br> For this, it is implemented by thread in background.
<u></u>

