Beginning from version 0.1.3 there is support for serverkeys.  
Serverkeys can be used to associate a server to a group of admins, thus making it easier to have serverspecific reports.  
Modules which support this feature are the mysqlmodule and the ts3 module.  

## Server
On the server side each module has a convar for the server key, in this example we'll show the config of those.  
Each server can have either the same key, or a different one.  
We recommend to use the same key for each module per server.  

## Mysql module
The mysqlmodule key can be set as followed  
`sm_calladmin_server_key "CSS_MINIGAME"`    

## Ts3 module
The ts3modulekey can be set as followed  
`sm_calladmin_ts3_key "CSS_MINIGAME"`  


## Web

## Mysql
The base keylist looks like this  

	$access_keys = array
	(
		'' => array
		(
			'',
		),
	);
The first array key is the key which is associated with the following keys.  

Here is an example for the setup we've done above. 
 
	$access_keys = array
	(
		'SomeSecureKeyYourAdminUses' => array
		(
			'CSS_MINIGAME',
		),
	);
 
The first key is the key which your admin set's in his client, the following entries define which servers are associated with that key.  

Here is a bigger example.  

	$access_keys = array
	(
		'SomeKeyForCssAdmins' => array
		(
			'CSS_Server',
			'CSS_Server2',
		),
		
		'SomeKeyForCsgoAdmins' => array
		(
			'CSGO_Server_1',
			'CSGO_Server_2',
		),
	);


## Ts3
We use the same technique for the ts3 script, though it differs a little bit.  
Here is an example for the setup we've done above.  

	$access_keys = array
	(
		'CSS_MINIGAME' => array
		(
			'uid1',
			'uid2',
		),
	);

In this case the given uids will only receive a message if the server had the given key.  

Here is a bigger example.  

	$access_keys = array
	(
		'CSS_MINIGAME' => array
		(
			'uid1',
			'uid2',
		),
		
		'CSS_SURF' => array
		(
			'uid2',
		),
		
		'CSS_BHOP' => array
		(
			'uid3',
		)
	);

 

  


  