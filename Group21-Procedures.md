# Common Procedures
> Preparaton for puppet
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

# Puppet
1. Overview
2. Build
3. Deploy
4. Common Tasks
5. Pager Playbook
6. Disaster Recovery Plan
7. Service Level Agreement (SLA)

# Nagios