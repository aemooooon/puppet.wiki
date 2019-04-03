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