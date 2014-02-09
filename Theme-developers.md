## Event listings

Theatre comes with two types of event listings:

* A list of all upcoming events.
* A list of upcoming events for a particular production.

### A list of upcoming events for a particular production.

The Wordpress admin already has [some options](Wordpress-users#wiki-production-pages) to add events listings to production pages.

For more flexibility you can use the [WPT_Production](WPT_Production) class to add an event listing to your template:

    $production = new WPT_Production();
    $production->render_events();

Or, for even more flexibility:

    $production = new WPT_Production();
    foreach ($productions->get_events as $event) {
        echo $event->post()->post_title;
        // do other stuff with your event
    }


