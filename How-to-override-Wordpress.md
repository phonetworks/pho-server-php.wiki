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

Useful Links
-----

* [Wordpress Templates](https://github.com/taniarascia/startwordpress)
* [Wordpress Plugins](https://premium.wpmudev.org/blog/wordpress-plugin-development-guide)



Filters & Actions
--------------------

Filters: code side:  (https://core.trac.wordpress.org/browser/tags/4.5.3/src/wp-includes/comment-template.php)
--> see apply filters at the end!

    function get_comment_author_link( $comment_ID = 0 ) {
     
        $comment = get_comment( $comment_ID );
        $url     = get_comment_author_url( $comment );
        $author  = get_comment_author( $comment );
    
        if ( empty( $url ) || 'http://' == $url )
            $return = $author;
        else
            $return = "<a href='$url' rel='external nofollow' class='url'>$author</a>";
    
        return apply_filters( 'get_comment_author_link', $return, $author, $comment->comment_ID );
    }


Actions Reference: https://codex.wordpress.org/Plugin_API/Action_Reference/  
Sample Action:

    add_action( 'send_headers', 'add_header_xua' );
    function add_header_xua() {
        header( 'X-UA-Compatible: IE=edge,chrome=1' );
    }


send_headers hook can be found at: wp-includes/class-wp.php

at the end of the send_headers function: do_action_ref_array( 'send_headers', array( &$this ) );

To add script and style
----------
* wp_enqueue_script
* wp_enqueue_style

or for more:

     add_action( 'wp_enqueue_scripts', 'my_enqueued_assets' );
     function my_enqueued_assets() {
         wp_enqueue_script( 'my-script', plugin_dir_url( __FILE__ ) . '/js/my-script.js', array( 'jquery' ), '1.0', true );
     }

Creating a plugin settings page
--------

    add_action('admin_menu', 'my_plugin_menu');
    function my_plugin_menu() {
        add_menu_page('My Plugin Settings', 'Plugin Settings', 'administrator', 'my-plugin-settings', 'my_plugin_settings_page', 'dashicons-admin-generic');
    }
    function my_plugin_settings_page() { /* .... */ }


add_menu_page parameters:  

1. Page title – used in the title tag of the page (shown in the browser bar) when it is displayed.
2. Menu title – used in the menu on the left.
3. Capability – the user level allowed to access the page.
4. Menu slug – the slug used for the page in the URL.
5. Function – the name of the function you will be using to output the content of the page.
6. Icon – A url to an image or a Dashicons string.
7. Position – The position of your item within the whole menu.

The HTML inside my_plugin_settings_page function:

    <div class="wrap">
    <h2>Staff Details</h2>

    <form method="post" action="options.php">
    <?php settings_fields( 'my-plugin-settings-group' ); ?>
    <?php do_settings_sections( 'my-plugin-settings-group' ); ?>
    <table class="form-table">
        <tr valign="top">
        <th scope="row">Accountant Name</th>
        <td><input type="text" name="accountant_name" value="<?php echo esc_attr( get_option('accountant_name') ); ?>" /></td>
        </tr>
         
        <tr valign="top">
        <th scope="row">Accountant Phone Number</th>
        <td><input type="text" name="accountant_phone" value="<?php echo esc_attr( get_option('accountant_phone') ); ?>" /></td>
        </tr>
        
        <tr valign="top">
        <th scope="row">Accountant Email</th>
        <td><input type="text" name="accountant_email" value="<?php echo esc_attr( get_option('accountant_email') ); ?>" /></td>
        </tr>
    </table>
    
    <?php submit_button(); ?>

    </form>
    </div>


i18n
-------

__ or _e (former to return, latter to echo)

    <h2><?php _e( 'Staff Details', 'my-staff-plugin' ) ?></h2>
