# API Usage Guide
 `GET http://zotmeal-backend.vercel.app/api?location=<location>` Returns the menu for the current day and time at the specified location.  
> `<location>` can be `anteatery`, `brandywine`, `Anteatery`, `Brandywine`, or `TheAnteatery` 
 
`GET http://zotmeal-backend.vercel.app/api?location=<location>?meal=<meal>&date=<date>` Returns the menu for the specified meal and date.  
> `<meal>` can be 0, 1, or 2 for breakfast, lunch (or brunch), or dinner respectively.  
> `<date>` is formated MM/DD/YY, except the slashes (/) need to be URL-encoded.  
> &nbspFor example, January 23rd, 2022 is encoded as `01%2F23%2F2022`
 