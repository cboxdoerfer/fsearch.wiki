For FSearch to find the files/folders you're looking for it's necessary to keep the database up to date with the filesystem.

Therefore there are currently multiple ways how to update the database:

* **FS Monitoring:** As of FSearch 0.3 it is possible to watch folders for changes. They will be reflected in the results almost immediately.
* **Manually:** At any time you can update the database manually from the menu (`File -> Update Database`) or via `Shift + Ctrl + r`
* **At startup:** With `Preferences -> Database -> Update database on start` the database will be automatically updated each time you start FSearch
* **Periodically:** 

  * As long as FSearch is running you can have it periodically update the database according to the `Preferences -> Database -> Update every X hour(s) and Y minute(s)` setting. Once you exit FSearch this setting won't have any effect.
  * If you want to update the database in the background, even when FSearch is not running, you can use tools like cron or systemd timers to periodically execute `fsearch --update-database`. See below for a short explanation how to do it.

### FS Monitoring

By enabling `Preferences -> Database -> Include -> *Select folder* -> Attempt to monitor` individual folders can monitored for changes. There are a few limitations however:

* Enabling it will automatically cause the folder to be rescanned when you launch the application. This ensures that any changes which happened while FSearch wasn't running are detected.
* Monitoring isn't supported on all filesystems. For exmaple it doesn't work on network-mounted filesystems like NFS.
* Monitoring large directory trees can hit kernel-imposed limits, which means not every change will be detected. However the kernel limits can usually be configured.

#### Fanotify:

This is the default monitoring mechanism. If it is supported by the system, FSearch will use Fanotify to monitor folders until the system runs out of `user_marks`. FSearch uses one `user_mark` per monitored folder, so watching a directory tree with 100 folders will consume 100 `user_marks`. Each consumed mark will use some memory in the Linux kernel, hence increasing the limit should be done with consideration.
* To show the current system limit for the total amount of marks for per user you can run: \
`sysctl fs.fanotify.max_user_marks`
* To increase this limit until the next reboot:\
`sudo sysctl -w fs.fanotify.max_user_marks=294630`
* To increase this limit persistently:\
`echo "fs.fanotify.max_user_marks=294630" | sudo tee /etc/sysctl.d/99-fsearch-fanotify.conf && sudo sysctl --system`

#### Inotify:
The is the fallback on systems which don't support Fanotify. For Inotify FSearch also uses one `user_watch` per monitored folder, so watching a directory tree with 100 folders will consume 100 watches. Each consumed watch will use some memory in the Linux kernel, hence increasing the limit should be done with consideration.

* To show the current system limit for the total amount of watches per user you can run:\
`sysctl fs.inotify.max_user_watches`
* To increase this limit until the next reboot:\
`sudo sysctl -w fs.inotify.max_user_watches=294630`
* To increase this limit persistently:\
`echo "fs.inotify.max_user_watches=294630" | sudo tee /etc/sysctl.d/99-fsearch-inotify.conf && sudo sysctl --system`


### Periodically update database with systemd timer

First you need to create a systemd unit so systemd knows how to execute a database update. In the command line enter the following:

`systemctl --user edit --force --full fsearch_update_database.service`

This will open your editor with an empty document where you want to paste the following:

    [Unit]
    Description=FSearch - Update database

    [Service]
    ExecStart=fsearch --update-database

    [Install]
    WantedBy=default.target

Once you saved the document and closed the editor the systemd unit will be installed for your user account. For a quick test you can manually launch it with:

`systemctl --user start fsearch_update_database.service`

When you have the FSearch window open at the same time you should see that the UI will now show that an update is taking place. Alternatively `journalctl --user -u fsearch_update_database.service` will give you the log of the last command.

Now you need to tell systemd how to periodically launch the update (i.e. create a systemd timer), in order to do so enter the following in the command line:

`systemctl --user edit --force --full fsearch_update_database.timer`

and enter the following content in the empty document:

    [Unit]
    Description=FSearch - Periodically update database

    [Timer]
    OnBootSec=10min
    OnUnitActiveSec=30min

    [Install]
    WantedBy=basic.target

`OnBootSec=10min` means that the database update will launch the first time 10 minutes after the system booted and `OnUnitActiveSec=30min` means that from then on the database will be updated every 30minutes. You can customize those values according to your preference. Note that a database update causes a certain amount of data to be written (~100MB for every 2 million files in the database), hence updating too frequently might have a significant effect on the wear level of certain storage devices (cheaper SSDs, USB sticks, ...). After saving that document and closing the editor the timer is installed for your user account. In order to enable it enter:

`systemctl --user enable --now fsearch_update_database.timer`

That's it, now the database will be updated periodically in the background.