Node Setup
- Node>HTTPRequest(Rename to GETRANK`)

Attach a script to the node, use a seperate HTTPRequest node for each query you will be using for simplicity sakes and for ease of signaling.

`extends Node`

`var score `

`var playername `

`var ranking`

`var rankurl`

`var SyncKey "*****ENTER***OWN***KEY***HERE******"`

`# Empty query string to get around Godot request bug`
`query = ""`

`onready var rank = $GETRANK`
`var hash = ((str(playername)+str(score)+str(SyncKey)).md5_text())`
`func _ready():`
	`pass`

`func _getrank():`
	`rank.request(rankurl, [] ,use_ssl, HTTPClient.METHOD_GET, query)`
	`print(rankurl)`

`func _on_GETRANK_request_completed(result, response_code, headers, body):`

	 `ranking = (body.get_string_from_utf8())`

	`if response_code == 200:`

		`_DOSOMETHINGFUNCTION()`

	`else:`

		`_DOSOMETHINGELSEFUNCTION()`


NOTE: You need to add your own IF/ELSE logic in the request_completed function for HTTP response_codes 200(OK), and everything else (NOT OK).