# Visualizing Clarity Recorded Events

This tutorial is a continuation from [Storing clarity events using a wordpress REST API](storing_clarity)

After having some events stored in a DB, its now time to fetch and display then on the front end.
We now open the admin/settings_callbacks.php file, 

The first section we want to take a look at the definiton of the function `clarity_section_project_id_callback` . This php functions runs on the backend when the page is generated,  this functions queries the databases, and returns a list of all events that are stored in the db.
```
function clarity_section_project_id_callback(){
  global $wpdb;

  $table_name = $wpdb->prefix . 'clarity';
  $results_all = $wpdb->get_results( "SELECT * FROM {$table_name}");
  $column = $results[0]->eventNumber;
  $last = count($results)-1;
  ?>
```
This list is then displayed with the following php code
```
          <?php for ($x = 0; $x <= $last; $x++) {
            ?>
              <a  href="javascript:void(0)" style="text-decoration: none;" onclick="loadAndRenderClarityEvents('<?=getEventIdName($results_all[$x])?>')">
                <div class="clarity_render_page_container_user" style="width: 60%; margin: auto;">
                  
									<p style="margin:0; text-align: center; border: 1px solid rgba(0,0,0,0.5); font-size: 0.95rem; background-color: cadetblue; color: white;"><span id='jrt<?=$x?>'><script>ComputerIdToName('<?= $results_all[$x]->sessionId1; ?>', document.getElementById('jrt<?=$x?>')); </script></span> <?= $results[$x]->eventNumber; ?></p>
                </div>
              </a>

            <?php
          } ?>
```

# Decoding Clarity events

We call our php backend by doing an ajax request, this returns a json, which need to be decoded by the clarity js library:

```
		async function loadAndRenderClarityEvents(id) {
     	const url = '<?= get_site_url(); ?>/wp-json/clarity/event?id='+id;
     	const resp = await fetch(url);
     	console.log('resp ', resp);
			const r = await resp.json();
			const decPayload = clarityDecoder.decode(r);
			await clarityVideoPlayer.initVideo(decPayload);
		}
```

# Displaying Clarity events

To display the saved events, we need to render the page in which the events where events tracked,
we can do this with an iframe: 

```
    <iframe id="clarity-render-iframe" src="<?= get_home_url() ?>" width="80%" height="100%" onload="onLoadHandler();">
    </iframe>
```
