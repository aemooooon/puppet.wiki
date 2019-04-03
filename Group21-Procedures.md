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