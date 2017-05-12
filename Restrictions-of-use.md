This section gives a non-exhaustive list of ProcessMaker features that are not managed by the plugin:

* **Sub-processes** are not managed: planned of a future version of the plugin
* **Auto-start of scheduled processes** is not supported: can be managed via an email sent to GLPI that will create a ticket and a case, see [[Automatic start of process]].
* ProcessMaker **Notifications** are not managed: this is intended as the GLPI notifications are used. But one can imagine (under special circumstances) to send PM notifications
* **Input and Output documents** are not managed: this is intended as the GLPI tickets should be used to permit easy access to any documents attached to tickets and such to cases.
* One and only one **start event** can be implemented in a process. If you need to have several starting tasks, then use a unique starting task that will derive to the multiple tasks you need.

* to be continued...
