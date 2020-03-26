The following tutorial will walk you through the activation of a rest api that will store clarity events. It functions for one of the most popular type of websites: wordpress websites. For this purpose, we use a wordpress plugin to facilitate the storing of Clarity events. The clarity events will be stored on a mysql database.

The project files can be found in the following git repository:
[https://github.com/saiphcita/wordpress_plugin](https://github.com/saiphcita/wordpress_plugin)

We will start by exploring the wordpress installation directory, and copying the clarity folder to the next directory  wordpress\htdocs\wp-content\plugins

Continue by opening the **clarity.php** file. In this file we will set up some general but essential functions.

# Register Activation Hook
First, we create a function named **clarity_on_activation** which will call **clarity_db_table_creation**. This second function creates a table to store the Clarity events and can be found in the file **plugin_dbtable_creation.php**.

For this function, a native Wordpress Function is called ‘register_activation_hook’, which sets the activation hook for a plugin. To read more about it, please visit its documentation at: [https://developer.wordpress.org/reference/functions/register_activation_hook/](https://developer.wordpress.org/reference/functions/register_activation_hook/)

```
register_activation_hook(FILE, 'clarity_on_activation');
function clarity_on_activation(){
  clarity_db_table_creation();
}
```
# Enqueue Clarity js Scripts
Secondly, we enqueue our two JavaScript files which compound the Clarity library: clarity_lib and clarity_decode.
To do so, we create a custom function that will call a Wordpress function named **wp_enqueue_script** twice, once for each file. To read more on how to use it, please check its documentation at [https://developer.wordpress.org/reference/functions/wp_enqueue_script/](https://developer.wordpress.org/reference/functions/register_activation_hook/)
Our custom function will be used as a second argument by the add_action hook. It will be hooked to the action named **admin_enqueue_scripts**, which functions as a first argument.
```
add_action('admin_enqueue_scripts', 'clarity_admin_scripts');
function clarity_admin_scripts(){
  wp_enqueue_script('clarity_lib',  plugins_url('clarity/clarity_lib/clarity.dev.js'), array());
  wp_enqueue_script('clarity-decode',  plugins_url('clarity/clarity_lib/decode.dev.js'), array());
}
```
# Adding tracking code to all wordpress pages
Thirdly, we create a custom function to insert the clarity script to all website pages. This function will use the **add_action** action hook. Its first parameter will be **wp_head** to add the script to the head of each HTML file.  Its second parameter is the name of our custom function.
Inside the function, we get the website url by calling **site_url**, another Wordpress function.
Since admins behaviour does not represent how a website is used, we prevent Clarity from storing such events in our database by checking whether the Wordpress user is logged or not. If no user is logged, add the script to the HTML head tags.

The script to be inserted is the following:
```
<script src="<?= plugins_url('clarity/clarity_lib/clarity.dev.js') ?>"></script>
      <script type="text/javascript">
        const e = {
          url: "<?= $server_url; ?>/wp-json/clarity/event",
          uploadHeaders:{
            "Content-Type":"application/json"
          },
          instrument: !0,
        }
        clarity.start(e);
      </script>
```
Together, it looks like the following function:
```
add_action('wp_head', 'clarity_add_script_to_header');
function clarity_add_script_to_header(){

  $server_url = site_url();
  if(!is_user_logged_in()){
    ?>
      <script src="<?= plugins_url('clarity/clarity_lib/clarity.dev.js') ?>"></script>
      <script type="text/javascript">
        const e = {
          url: "<?= $server_url; ?>/wp-json/clarity/event",
          uploadHeaders:{
            "Content-Type":"application/json"
          },
          instrument: !0,
        }
        clarity.start(e);
      </script>
    <?php
  }
}
```
# Frontend calls backend via AJAX POST request
Finally, we establish our url for AJAX calls by hooking our function to the  **wp_head** action in our add_action hook.
We open a script tag and define a variable named ajaxurl which calls **admin_url**, a Wordpress function which takes **admin-ajax.php** as a string parameter. **admin-ajax.php** is part of a Wordpress site architecture.
```
add_action('wp_head', 'clarity_admin_ajax');
function clarity_admin_ajax(){
  ?>
    <script type="text/javascript">
      var ajaxurl = "<?= admin_url('admin-ajax.php');?>";
    </script>
  <?php
}
```
# Configuring REST API

Now we will open the file under admin/clarity_api_to_backend.php

* This function uses a global Wordpress class named *wpdb*. 
* It inserts as a row each clarity event to a database table. The table name is a concatenation of the Wordpress database prefix and the word *clarity*.
* Such table is composed by the following columns: *time*, *eventNumber*, *eventInfo0*, *computerId*, *sessionId1*, *sessionId2*, *sessionId3*, *eventInfo1*, *sessionId2*, and *events*.
* Once the data is stored, it is prepared and stored in two documents. Both contain the same data, what changes is their format. The first is a PHP file and the second is a json file.
* File names have the following convention:
*computerId*
*sessionId1*
*sessionId2*
*sessionId3*
*eventNumber*

```
function clarity_api_to_backend( $data ) {

  $entityBody = file_get_contents('php://input');
  $body = json_decode($entityBody);

  global $wpdb;
  $table_name = $wpdb->prefix . "clarity";
  $charset_collate = $wpdb->get_charset_collate();
	$e = $body->e;
	$filename = $e[2]."_".$e[3]."_".$e[4]."_".$e[5]."_".$e[0].".txt";
	$wpdb->insert(
  	$table_name,
  	array(
  		'time' => current_time( 'mysql' ),
  		'eventNumber' => $e[0],
      'eventInfo0' => $e[1],
      'computerId' => $e[2],
      'sessionId1' => $e[3],
      'sessionId2' => $e[4],
      'sessionId3' => $e[5],
      'eventInfo1' => $e[6],
      'eventInfo2' => $e[7],
  		'events' => $filename
  	)
	);
}
```
## Enabling API backend

To enable the file *api_backend*, a rest route needs to be registered. 

This can be done by using a Wordpress function named *register_rest_route*. This function takes three parameters:
1. The first URL segment after core prefix
2. The base URL for the route you are adding
3. Either an array of options for the endpoint, or an array of arrays for multiple methods.
In this particular case, a get method is specified together with a callback function named *clarity_api_to_backend*.

For more information on how to use register_rest_route, check the Wordpress Documentation page: [https://developer.wordpress.org/reference/functions/register_rest_route/](https://developer.wordpress.org/reference/functions/register_rest_route/)

The function *register_rest_route* needs to be embedded in another custom function which will be used as the second parameter for the add_action hook. The first parameter is *rest_api_init*, which corresponds to the name of the action to which the custom function is hooked.

```
add_action( 'rest_api_init', 'register_clarit_rest_route');

function register_clarit_rest_route(){
	register_rest_route( 'clarity', '/event', array(
    'methods' => 'POST',
    'callback' => 'clarity_api_to_backend',
  ));

  register_rest_route( 'clarity', '/event', array(
    'methods' => 'GET',
    'callback' => 'clarity_get_event',
  ));
}

```

For more information on how to use the add_action hook, check the Wordpress Documentation page: [https://developer.wordpress.org/reference/functions/add_action/](https://developer.wordpress.org/reference/functions/add_action/)