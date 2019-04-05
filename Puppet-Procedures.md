# puppet

## Preparaton for puppet
1. On all server edit file "/etc/dhcp/dhclient.conf" <br>
```bash
supersede domain-name "foo.org.nz";
supersede domain-search "foo.org.nz";
supersede domain-name-servers 10.25.100.110;
```
put above code after the request directive.

2. Run the command "sudo dhclient"
3. then we check the changing does it working.
```bash
cat /etc/resolv.conf
```
make sure the nameserver is 10.25.100.110

## Set up the puppetmaster
on group21mgmt server: <br>

> sudo apt-get install puppetmaster

edit the file "/etc/puppet/puppet.conf":

```bash
[master]
certname=group21mgmt.foo.org.nz
```

create the file "/etc/puppet/manifests/site.pp"
> sudo touch /etc/puppet/manifests/site.pp

run "systemctl restart puppetmaster" <br><br>


PS: To check and sign agent: 
> sudo puppet cert --list

> sudo puppet cert --sign group21db

## Set up an agent
on any agent server(such as db, app, backups): <br>

> sudo apt-get install puppet

then run

> sudo puppet agent --server=group21mgmt.foo.org.nz --no-daemonize --verbose --onetime

all green is good.

create the file "/etc/puppet/manifests/nodes.pp", for example:
```bash
node 'group21db' {
    package { 'vim': ensure => present }
}
```

then create the file "/etc/puppet/manifests/site.pp":
```bash
import 'nodes.pp'
```

## Set alias command with run agent
1. add below code to the file "~/.bash_aliases":
>alias runagent='sudo puppet agent --server=group21mgmt.foo.org.nz --no-daemonize --verbose --onetime'

2. run command "source alias"

3. do some procedure on all agent server.

## Create sudo module
1. create file structure under the "/etc/puppet/modules"
```bash
sudo
sudo/files
sudo/templates
sudo/manifests
sudo/manifests/init.pp
```
2. edit the init.pp file
```bash
class sudo {
    package { 'sudo':
        ensure => present,
    }
    file { '/etc/sudoers':
        owner => "root",
        group => "root",
        mode => 0440,
        source => "puppet:///modules/sudo/etc/sudoers",
        require => Package['sudo'],
    }
}
```

3. copy sudoers files
>cp /etc/sudoers /etc/puppet/modules/sudo/files/etc/sudoers

4. add the code "include sudo" to "/etc/puppet/manifests/nodes.pp"

## Create NTP module
1. create file structure under the "/etc/puppet/modules"
```bash
ntp_service
ntp_service/files
ntp_service/templates
ntp_service/manifests
ntp_service/manifests/init.pp
```
2. edit the init.pp file
```bash
class ntp_service {
    include install, config, service
}
class ntp_service::install {
    package { "ntp":
    ensure => present,
    }
}
class ntp_service::config {
    if $hostname == "group21mgmt" {
        $restrict = "restrict 10.25.0.0 mask 255.255.0.0 nomodify notrap"
        $server = "server 127.127.1.0"
        $fudge = "127.127.1.0 stratum 10"
    } else {
        $restrict = ""
        $server = "server group21mgmt.foo.org.nz prefer"
        $fudge = ""
    }

file { "/etc/ntp.conf":
    ensure => present,
    owner => "root",
    group => "root",
    mode => 0444,
    content => template("ntp_service/ntp.conf.erb"),
    }
}
class ntp_service::service {
    service { "ntp":
    ensure => running,
    enable => true,
    }
}
```

3. create the file "ntp.conf.erb" under the "/etc/puppet/modules/ntp_service/templates/" and add code below:
```bash
# /etc/ntp.conf, configuration for ntpd; see ntp.conf(5) for help

driftfile /var/lib/ntp/ntp.drift

# Enable this if you want statistics to be logged.
#statsdir /var/log/ntpstats/

statistics loopstats peerstats clockstats
filegen loopstats file loopstats type day enable
filegen peerstats file peerstats type day enable
filegen clockstats file clockstats type day enable

# Specify one or more NTP servers.

# Use servers from the NTP Pool Project. Approved by Ubuntu Technical Board
# on 2011-02-08 (LP: #104525). See http://www.pool.ntp.org/join.html for
# more information.
pool 0.ubuntu.pool.ntp.org iburst
pool 1.ubuntu.pool.ntp.org iburst
pool 2.ubuntu.pool.ntp.org iburst
pool 3.ubuntu.pool.ntp.org iburst

# Use Ubuntu's ntp server as a fallback.
pool ntp.ubuntu.com

# Access control configuration; see /usr/share/doc/ntp-doc/html/accopt.html for
# details.  The web page <http://support.ntp.org/bin/view/Support/AccessRestrictions>
# might also be helpful.
#
# Note that "restrict" applies to both servers and clients, so a configuration
# that might be intended to block requests from certain clients could also end
# up blocking replies from your own upstream servers.

# By default, exchange time with everybody, but don't allow configuration.
restrict -4 default kod notrap nomodify nopeer noquery limited
restrict -6 default kod notrap nomodify nopeer noquery limited

# allow local systems to query
<%= restrict %>

# Local users may interrogate the ntp server more closely.
restrict 127.0.0.1
restrict ::1

# Needed for adding pool entries
restrict source notrap nomodify noquery

# Clients from this (example!) subnet have unlimited access, but only if
# cryptographically authenticated.
#restrict 192.168.123.0 mask 255.255.255.0 notrust


# If you want to provide time to your local subnet, change the next line.
# (Again, the address is an example only.)
#broadcast 192.168.123.255

# If you want to listen to time broadcasts on your local subnet, de-comment the
# next lines.  Please do this only if you trust everybody on the network!
#disable auth
#broadcastclient

#Changes recquired to use pps synchonisation as explained in documentation:
#http://www.ntp.org/ntpfaq/NTP-s-config-adv.htm#AEN3918

#server 127.127.8.1 mode 135 prefer    # Meinberg GPS167 with PPS
#fudge 127.127.8.1 time1 0.0042        # relative to PPS for my hardware

#server 127.127.22.1                   # ATOM(PPS)
#fudge 127.127.22.1 flag3 1            # enable PPS API

<%= server %>
<%= fudge %>
```

4. go to the file "/etc/puppet/manifests/nodes.pp", add the code "include ntp_service".
```bash
node 'group21db' {
    package { 'vim': ensure => present }
    include ntp_service
}
```