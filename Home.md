Welcome to the lucidyze wiki!handler - (server)
	built on node.js or python?
	simplistic web ui
		pure?
	
	little dependencies
		internal web server	
		
	run as a daemon
	perform scheduled tasks
	communicate with agents
		benefits with websockets?
		
	collect data 
		agents present data in json format
		
	store data
		persistent storage?
		
	present data
		configurable dashboard
		warnings
		alerts
		statuses
	
	actions
		perform action on triggers
		send email
		post tweet
		prowl (android equiv.)
		IFTT
		execute js code?
		
	configuration
		add agents
			sleeper (passive i.e. network devices, external services)
			active (with agent daemon)
			
		remove agents
		select data from agents
		configure triggers on agent data
		configure actions

agent - (client)
	built on node.js or python?
	no persistent storage
	runs as daemon
	limited privileges
	can be platform/system dependent
	announce presence to handler?
	knows its own capabilities
	present commands to handler
	can push data to handler?
	can receive commands from handler
	
	
