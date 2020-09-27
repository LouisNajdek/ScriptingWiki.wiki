Basic syntax

`for somevariable and condition`

`do`

two tabs      `something`

`done`

###Lab example


`for eachIP in $(cat badIPs.txt)`

`do`

           `echo "iptables -A INPUT -s ${eachIP} -j DROP"

`done`

`eachIP` = the variable being searched, which in this case is each IP in the badIPs.txt file

