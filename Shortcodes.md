Theatre comes with several shortcodes which can be used to insert content inside posts and pages. 

## Event listing

Lists all upcoming events. 

The listing includes microdata which is used by Google to index your events.

### Arguments

* `paged {true or false}` Paginate events by month. If set to `true` a month-naviagtion is added to the top of the listing. Default `false`.
* `grouped {true or false}` Group events by month. If set to `true` a month header is added at the start of each month. Default `false`.
* `fields {comma seperated list of fields}` Fields that should be included in the event listing. Default `title,remark,datetime,location`.
* `hide {comma seperated list of fields}` Fields that should be hidden. The field is not visibile in the browser, but still included in the output. This way Google can still index the field. 
* limit {number} The maximum number of events to show. No maximum when left emepty.

Show all upcoming events:

    [wpt_events]

Show all upcoming events, grouped by month:

    [wpt_events grouped="1"]

Show all upcoming events, paginated by month:

    [wpt_events paged="1"]

Show all upcoming events with the event title, date and location (excluding the remark):

    [wpt_events fields="title,datetime,location"]

Show all upcoming events with the event title, date and location (hidig the location and excluding the remark):

    [wpt_events fields="title,datetime,location" hide="location"]

Show the first 10 upcoming events:

    [wpt_events limit="10"]

## Production event listing

Lists all upcoming events for a production. Can be used on the page of a production.

The listing includes microdata which is used by Google to index your events.

### Arguments

* `fields {comma seperated list of fields}` Fields that should be included in the event listing. Default `title,remark,datetime,location`.
* `hide {comma seperated list of fields}` Fields that should be hidden. The field is not visibile in the browser, but still included in the output. This way Google can still index the field. 

Example:

    [wpt_production_events]

## Event ticket link

Display the ticket link for an event.

### Arguments

* `id` The ID of the event.

Example: 

    [wpt_event_ticket_button id="123"]