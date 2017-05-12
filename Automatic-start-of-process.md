A process can be started during ticket creation via emails using a special regular expression.
If the email contains such an expression that match the following regex:   
`/##TicketProcess:\s*#([0-9a-f]{32})\s*##/i`    
Then it will start the corresponding process

ex: an email containing in the body such expression `##TicketProcess: #1195983885911cd97e490c7051924441##` then after the ticket creation the plugin will start a case from the process which has the matching UID.

This feature is currently restricted to ticket creation via emails, but it can be extended to any ticket creation.

Of course you can start only one process with this. And only the first matching expression will be taken into account. 

The sender of the email whom will be the requester of the ticket, will need to have the rights (in PM) to start this process.

