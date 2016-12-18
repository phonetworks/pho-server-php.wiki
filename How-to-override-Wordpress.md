WORK IN PROGRESS

Based on: https://github.com/phonetworks/pho-server/wiki/Core-Components

No Search
Stream = Blog

A bar at the top
Right: person's name, hover, settings, profile
also Notifications


    add_filter('template_redirect', 'my_404_override' );
    function my_404_override() {
    global $wp_query;
    if (<some condition is met>) {
        status_header( 200 );
        $wp_query->is_404=false;
    }

http://wordpress.stackexchange.com/questions/1876/are-there-any-hooks-that-alter-the-404-logic