## Date Track Summary (Draft)


Now you can easily keep track of those important dates you always forget and reference them on your website or application.  Our free service will allow you track "annual" and "special one time" events.  To get started, request an unique userName from dateTrack2018@gmail.com.  Once you receive your unique Id (1 to 5 business days), you can begin using our service to track and reference your upcoming events.

Our Service will host the following information related to your event:
* Event Name
* Event Date (would be the actual date of the event. For example a birthday would have a date in the past)
* Event Type (annual or one time)

Once added to our database, you can make requests to access your data.  You can request data for all your events or request data based on event name.  When requesting data, our service will only return upcoming event data (nothing in the past).  If there is an annual event the service will display next occurrence of that event (i.e. the next birthday).

To request data the following URL patterns can be used:

### Request all upcoming events
* http://localhost:8080/dateTracker/services/events/search/all

### Request by event name
* http://localhost:8080/dateTracker/services/events/searchbyName/steveSokasits

Successful request will return the following data in JSON format:
* Event Name
* Event Type
* Event Date
* Time Until Event
* Event Length (Great for determining persons age)
* Next upcoming Event

Here's an example of the JSON response

```
{
"eventName": "Steve's Birthday"
"eventType": "annual"
"eventDate": "1972-06-09"
"timeUntil": "6 Months and 24 Days"
"eventLenght": "46 Years, 5 Months and 7 Days"
"nextUpcomingEventDate": "2019-06-09"
}
```
