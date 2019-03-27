Welcome to the envatu wiki!

	            `   $url = 'https://api.envato.com/v1/discovery/search/search/item?term=Autrics&site=themeforest.net';
			  $args = array(
				'headers' => array(
				  'Authorization' => 'Bearer UtYTHyPDvL7Rn753jdqaf4pyZqmoMqOq' 
				  )
				);
			 
			 $data=wp_remote_request( $url, $args );

			 print_r($data);`
