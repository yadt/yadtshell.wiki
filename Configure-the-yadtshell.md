### Logging configuration
Relevant file: `/etc/yadtshell/loggingconf.py`

#### Contents

 * LOG_DIR_PREFIX: top level dir for all logs, must exist and be writeable
   example:
   `LOG_DIR_PREFIX='/var/log/yadtshell'`

#### Note
The package providing this configuration must also rpm-provide the capability `yadtshell-config`.

### Configuring the broadcast-client (for use with a yadtbroadcast-server and yadtreceiver)
TODO @mriehl (ETA: 03.11.2014)