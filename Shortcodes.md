Theatre comes with several shortcodes which can be used to insert content inside posts and pages. 

## Event listing

Lists all upcoming events.

### Arguments

`paged {true or false}` Paginate events by month. If set to `true` a month-naviagtion is added to the top of the listing. Default `false`.
`grouped {true or false}` Group events by month. If set to `true` a month header is added at the start of each month. Default `false`.
`fields {comma seperated list of fields}` Fields that should be included in the event listing. Default `title,remark,datetime,location`.
`hide {comma seperated list of fields}` Fields that should be hidden. 

Examples:

    [wpt_events grouped="1"]

    [wpt_events paged="1"]

    [wpt_events]

    [wpt_events]

    [wpt_events]

    [wpt_events]