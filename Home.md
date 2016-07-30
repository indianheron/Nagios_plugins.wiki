Welcome to the Nagios_plugins wiki!

# Mandrill_check.py

This plugin will help you to monitor the Mandrill activities. You can plot a trending of your Mandrill activities using this Plugin. 

    ubuntu@Dev:~/indianheron/Nagios_plugin$ ./Mandrill_check.py
    USAGE :  ./Mandrill_check.py <sender add> <delay in days> <nag_check_interval>
    E.g. ./Mandrill_check.py xyz@pqr.com 3 5
    Check https://mandrillapp.com/login/ for more details

# apache_solr_check.sh

Very simple and effective plugin for Solr status check. With Nagios integration you can keep an eye on your Index data, when it going to flush, whether your Solr is up or not and how frequently your index data is getting changed.

    USAGE: $0 <host_address> <context_path>

here **host_address** is your target solr instance and **context_path** is nothing but your solr core to be monitor.

 

