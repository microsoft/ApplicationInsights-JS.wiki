![](https://cloud.githubusercontent.com/assets/10049593/9047212/306655d6-39e5-11e5-9c5a-dde11fad06f1.png)

.nuget
	- Package configuration
Solution Items
	- PostTestScript.cmd
		○ This file copies built nuget packages to the release directory


JavaScriptSDK
	- Context
		○ This folder contains all classes associated with gathering context required by the schema


	- Min
		○ This folder contains minification and post-build packaging. The .in file uses ajaxmin to minify ai.js. The .ps1 file produces a well-formatted snippet. There are four flavors of the snippet, prod/int and Ibiza/vsix. Int snippets redirect to our int environment, VSIX snippets require double '}' and '{' so that the VSIX can string.format the instrumentation key.
	- Telemetry
		○ This folder contains types from the V1.9 schema (we need to update to v2 at some point). These files contain some logic in their constructors to sanitize input and convert native JavaScript objects to the schema (for example the JS Error object stack must be parsed).


	- AppInsights.ts 
		○ This contains API implementation and an interface for configuration (Iconfig) 
	- Init.ts
		○ This file contains untestable initialization code. It should be kept as small as possible.
	- Initialization.ts
		○ This file contains full initialization logic in testable classes/methods. It is responsible for loading default config values, handling API back-compat and emptying the pre-load function queue.
	- Logging.ts
		○ This file is a static logger. It handles debug mode and sending important error messages as traces to user
	- Sender.ts
		○ This file contains all code necessary to send payloads to the dc.services endpoint with batching
	- Serializer.ts
		○ This file is responsible for all serialization code.
	- snippet.js
		○ This file is the un-minified snippet we ship to customers in Ibiza UI and in the VSIX greenfield scenario. It is responsible for setting up a pre-load function queue, downloading the full script from CDN, and setting up auto-collection of exceptions.
	- TelemetryContext.ts
		○ This file is responsible for attaching context to telemetry and keeping context up to date (for example sessions)
	- Util.ts
		○ This contains miscellaneous static utility functions.
