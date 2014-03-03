Theatre comes with several shortcodes which can be used to insert content inside posts and pages. 

## Event listing

Lists all upcoming events. 

The listing includes microdata which is used by Google to index your events.

### Arguments

* `paginateby {month and/or category}` Paginate by month and/or category. If set a month and/or category navigation is added to the top of the listing. Default  `<empty>`.
* `groupby {month or category}` Group by month or category. If set a month or category header is added at the start of each group. Default `<empty>`.
* `fields {comma seperated list of fields}` Fields that should be included in the event listing. Default `title,remark,datetime,location`.
* `hide {comma seperated list of fields}` Fields that should be hidden. The field is not visibile in the browser, but still included in the output. This way Google can still index the field. 
* `limit {number}` The maximum number of events to show. No maximum when left emepty.

Show all upcoming events:

    [wpt_events]

Show all upcoming events, grouped by month:

    [wpt_events groupby="month"]

Show all upcoming events, paginated by category:

    [wpt_events paginateby="category"]

Show all upcoming events, paginated by category and month:

    [wpt_events paginateby="category,month"]

Show all upcoming events, paginated by month and grouped by category:

    [wpt_events paginateby="month" groupby="category"]

Show all upcoming events with the event title, date and location (excluding the remark):

    [wpt_events fields="title,datetime,location"]

Show all upcoming events with the event title, date and location (hiding the location and excluding the remark):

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

## Production listing

Lists all productions. 

The listing includes microdata which is used by Google to index your events.

### Arguments

* `paginateby {season and/or category}` Paginate by season and/or category. If set a season and/or category navigation is added to the top of the listing. Default  `<empty>`.
* `groupby {season or category}` Group by season or category. If set a season or category header is added at the start of each group. Default `<empty>`.
* `upcoming {true or false}` Only show productions that have upcoming events. Default `false`.
* `fields {comma seperated list of fields}` Fields that should be included in the event listing. Default `title,dates,cities`.
* `limit {number}` The maximum number of productions to show. No maximum when left empty.

Show all productions:

    [wpt_productions]

Show all upcoming productions:

    [wpt_productions upcoming="1"]

Show all productions, grouped by season:

    [wpt_productions upcoming groupby="season"]

Show all productions, paginated by season:

    [wpt_productions paginateby="season"]

Show all productions, paginated by season and grouped by category:

    [wpt_productions paginateby="season" groupby="category"]

Show all upcoming events with the production title and summary:

    [wpt_productions fields="title,summary"]

Show the first 10 upcoming productions:

    [wpt_productions limit="10"]
