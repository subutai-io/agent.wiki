In case of troubles with agent, you can collect logs on a resource host by executing the following commands:

`journalctl -u snap.subutai.agent-service.service --since "2015-01-10" --until "2015-01-11 03:00"` 

where date is in "YYYY-MM-DD HH:MM:SS" format