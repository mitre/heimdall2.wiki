# Details on the mappings between 3rd party formats and the Heimdall Data Format

## Conveyor
   in the controls, properties that are not able to map directly into a heimdall property are put into the code_desc, additionally a handful of properties are not saved, as they are always empty in the orignal file. The below shows properties for an indiviudal scanner, (one control in heimdall) 


`scanner results properties`
`"archive_ts": tags.archive_ts`
`"classification": tags.classification`
`"created": preserved`
`"drop_file": always false not preserved`
`"expiry_ts": tags.expiry_ts`
`"response": {`
	`"extracted": always empty not preserved`
	`"milestones": {`
		`"service_completed": start_time`
		`"service_started": run_time (as service_started-service_completed)`
	`},`
	`"service_context": (alwasy null not preserved)`
	`"service_debug_info": (alwasy null not preserved)`
	`"service_name": title`
	`"service_tool_version": (alwasy empty not preserved)`
	`"service_version": saved as version for hdf`
	`"supplementary": (alwasy empty not preserved)`
`},`
`"result": {`
`{<shown by scanner below>}`
`},`
`"sha256": id`
`"size": tags.size`
`"type": name`

`moldy properties:`
`"score": impact`
`"sections": [`
	`{`
		`"auto_collapse": always null not preserved`
		`"body": code_desc`
		`"body_format": code_desc`
		`"classification": code_desc`
		`"depth": code_desc`
		`"heuristic": {`
			`"attack": (alwasy empty not preserved)`
			`"heur_id":code_desc`
			`"name": no preserved`
			`"score": code_desc`
			`"signature": always empty not preserved`
		`},`
		`"tags": always empty not preserved`
		`"title_text": code_desc`
	`}`
`]`

`stigma properties:`


	`"score": impact`
	`"sections": [`
		`{`
			`"auto_collapse": always false not preserved`
			`"body": code_desc`
			`"body_format": code_desc`
			`"classification": code_desc`
			`"depth":code_desc`
			`"heuristic": {`
				`"attack": always empty not preserved`
				`"heur_id": code_desc`
				`"name": code_desc`
				`"score":code_desc`
				`"signature": always empty not preserved`
			`},`
			`"tags": always empty no preserved`
			`"title_text": code_desc`
		`}`
	`]`

	`CodeQuality properites`

	`"score": impact`
	`"sections": [`
		`{`
			`"auto_collapse":always false not preserved`
			`"body": code_desc`
			`"body_format":code_desc`
			`"classification": code_desc`
			`"depth":code_desc`
			`"heuristic":always null not preserve`
			`"tags":always empty not preserved`
			`"title_text": code_desc`
		`}`
