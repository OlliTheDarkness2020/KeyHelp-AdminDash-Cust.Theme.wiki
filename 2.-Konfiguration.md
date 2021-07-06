Die Konfiguration erfolgt über die im Theme vorhandene setting.php.

/*	Custom Block Anzeige Aktivierung (true) / Deaktivierung (false) */	


$block_teamspeak 	= 'true';

$block_smart	 	= 'true';

$block_raid	 	= 'true';

$block_diskspace	= 'true';

$block_temperatur	= 'true';

/*	KeyHelp Block Anzeige Aktivierung (true) / Deaktivierung (false) */

	$block_news 		= 'true';		// News Block
	$block_service 		= 'true';		// Service / Port Status
	$block_notes 		= 'true';		// Notiz Block
	$block_applications	= 'true';		// Anwendungen Block
	$block_resources	= 'true';		// Ressourcen Block
	$block_server		= 'true';		// Server Block

/*	>>TeamSpeak3 Konfiguration<<	*/

  $tsserver	= array('1.1.1.1' , '2.2.2.2');

  $tsquery 	= array('10011' , '10011');

  $tsport  	= array('9987' , '9987');

  $tsuser	= array('serveradmin' , 'serveradmin');

  $tspass	= array('KENNWORT' , 'KENNWORT');

/*	>>TeamSpeak3 Konfiguration<<	*/

  $diskspace	= array('/' , '/tmp' , '/dev/sda1');