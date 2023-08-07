Useful advice while developing the Heimdall application.

* When encountering reactivity issues after a database change, please make sure that the store is properly calling its corresponding "Fetch" command. Otherwise, the frontend will not propagate the database change. 