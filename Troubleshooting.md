| Symptom       | Suggestion    |
| ------------- |---------------| 
| Databases and Journal Titles queries are down, but the other boxes are working     | Is Jetty running?  If not, and Jetty cannot be `sudo service jetty start`ed, check to verify that `/var/run/jetty/jetty.pid` is still owned by `jetty:jetty`.  It has become re-owned by `root` before.  Recommend running `chown -R jetty:jetty /var/run/jetty` (re-chowning the pid file may not always suffice) | 
