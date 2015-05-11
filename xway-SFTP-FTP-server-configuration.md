By default <strong>vsftpd</strong> is configured for anonymous access with read-only permissions.  Let's edit the configuration file:
<pre>sudo nano /etc/vsftpd.conf
</pre>
We want to change or uncomment the following values
<pre>anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
local_root=/
</pre>
Now you only have to run (as sudo):
<pre>service vsftpd restart
</pre>
<p>Any doubt reach us at @netbeast_co (twitter) or staff [at] netbeast.co.</p>
<p>Written with ♥, by Pablo Pizarro</p>