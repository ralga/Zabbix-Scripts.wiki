
## Purpose
When using Zabbix discovery, I noticed that when monitoring with SNMP stuff like CPU or memory, we have a trigger on each item. 
But I don't want to have a trigger on each core of the CPU or one trigger for physical memory, one for swap, one for virtual memory. It makes far too many false alarms.
So this script is there to create a mean trigger for several similar items and disable the linked triggers.
This way, we have only one alarm for several items on discovery.

And of course, because we don't want to search for every host with the right item, it will search them automatically.

## Install
You need to install pyzabbix : 

`pip install pyzabbix`

***

Also, you need to create a front-end user on which the script can connect.
Then you can create a file `$HOME/.zbx.conf` and write : 

> [Zabbix API]
> 
> username=johndoe
> 
> password=verysecretpassword
> 
> api=https://zabbix.mycompany.com/path/to/zabbix/frontend/
> 
> no_verify=true

Or you can specify it directly when calling the script.

## How to use : 
Allow the script to be executed : 

#`chmod 700 createMean.py`

***

The command to use is : 

$`./createMean.py -k [itemKey] -T [TriggerName] -t[Tag] -v [Value to compare to]`

* The [itemKey] and the [TriggerName] can be incomplete.
* The [Tag] must be unique, it will be used to check if the script has already created the trigger before.
* The [Value] can be an integer or a MACRO if defined in the context.

***

With the `-O` option, you can decide to override already existing trigger.

With the `-N` option, you can check what modifications will be made without actually doing any changes in Zabbix.

Also, if you need help, you can use `./createMean.py -h ` to check the parameters

## Example
Please check the file `scripts/meanProc&Mem` if you want to see an example.