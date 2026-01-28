### Confirming problem
. date<br>
. logger -t test timingiseverything<br>
. sudo cat /var/log/syslog | grep timingiseverything<br>
. Should see: Jan 15 11:54:35 rw01-luna test: timingiseverything. (There is no timezone stated)<br>

### Fixing problem
. sudo vi /etc/rsyslog.conf<br>
Comment out: #$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat<br>
. sudo systemctl restart rsyslog<br>
. Try it again with same commands (but different filename) and you should see RFC3339 timezone.<br>
2026-01-15T11:58:19.674131-05:00 rw01-luna test: timingiseverything2<br>

### Difference in systems
. Rw01 is /var/log/syslog, but web01 and log01 are /var/log/messages.<br>
. The starting vi .conf stays the same<br>
. The line to comment out on web01 and log01 is:<br>
module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")<br>