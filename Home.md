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

# ec2_cloudwatch_[cpu|net].php

Both the ec2 cloudwatch plugins are identical in nature. Only we have changed the Target of info gathering as per our need. These PHP scripts _**are using AWS API ver sdk-1.5.12**_

    Usage : php ec2_cloudwatch_cpu.php -a <access_key> -s <secrete_key> -i <instance_public_url> -w <warning_threshold> -c <critical_threshold> 

# ec2_event_check.php

Most of the time AWS carry out the Maintenance activities as a result they have asked to perform some activities on the EC2 instance. Such activities usually get informed to end user via mail. You can add an extra and effective way of check of events through Nagios plugin. This plugin can monitor the AWS even tab and alert you for any set event by AWS for your account.

    USAGE : ec2_event_check.php <access_key> <secret_key>
