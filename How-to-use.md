Its use is simple:
* In the Moodledata creates a directory for the backups. Copies the backups to be restored there.
* In the Moodledata creates a directory for the process, once it has been restored successfully, the tool copy the backups restored there. For example 'restored' folder.
* Login into Moodle, and goes to the autorestore configuration section. Specify what you want preferences.
* If it executed by task, just wait for it to run.
* If you run for cli, goes to the environment and run it. (php admin/tool/autorestore/cli/autorestore_backups.php)