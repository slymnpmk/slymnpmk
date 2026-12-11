<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Süleyman, Senior System & Network Administrator, Ankara" />
</p>

For 9+ years I have looked after infrastructure in defense, finance and the public sector, where "have you tried restarting it?" needs a change request first.

- **Data centers**, from bare racks to the quiet hum that means it worked
- **Disaster recovery** that is rehearsed, so the real day is dull
- **Network segmentation** that makes lateral movement somebody else's hobby
- **Automation** for anything I have had to do twice

After hours I make games at [Badnite Games](https://badnitegames.co). The bugs there are more forgiving: nobody pages me about them.

### How it fits together

```text
                .-~~~~~~~~-.
           .-~~(  THE      )~~-.
          (     INTERNET        )     <- assume the worst
           `-.___________________.-'
                          |
   +----------------------+---------------------+
   | EDGE // NGFW                               |  <- polite, firm, logs everything
   | FortiGate . Palo Alto . Check Point        |
   | pfSense . WatchGuard                       |
   | IPS/IDS . WAF . IPsec/SSL VPN . SD-WAN     |
   | CIS Benchmarks . vuln assessment           |
   +--------------------------------------------+
                          |
   +----------------------+---------------------+
   | CORE // SWITCHING & ROUTING                |  <- it is never the network*
   | Cisco IOS/NX-OS . Huawei                   |
   | BGP . OSPF . STP . LACP . NAT . ACL        |
   +------+------------------------------+------+
          |               |              |
      [VLAN 10]       [VLAN 20]      [VLAN 99]
        users          servers         mgmt  <- by invitation only
                          |
   +----------------------+---------------------+
   | COMPUTE // VIRTUALIZATION                  |  <- more VMs than anyone admits to
   | VMware vSphere . ESXi . vCenter . vSAN     |
   | Hyper-V . Proxmox VE                       |
   | Docker . Kubernetes . LXC                  |
   +------+------------------------------+------+
          |                              |
  +-------+--------+             +-------+--------+
  | WINDOWS SERVER |             |     LINUX      |
  | AD . GPO . DNS |             | RHEL . Debian  |
  | Exchange . PKI |             | Ubuntu . Rocky |
  | ADFS . WSUS    |             | Satellite      |
  +-------+--------+             +-------+--------+
          |                              |
   +------+------------------------------+------+
   | DATA // DATABASES                          |  <- WHERE clause checked twice
   | SQL Server . MySQL . MariaDB . PostgreSQL  |
   | Always On . replication . backup/restore   |
   | indexing . query tuning                    |
   +--------------------------------------------+
                          |
   +----------------------+---------------------+
   | BACKUP // DR                               |  <- a backup counts once it restores
   | Veeam B&R . Acronis . storage replication  |
   | SAN . NAS . iSCSI . NFS . RAID             |
   +--------------------------------------------+
                          |
   +----------------------+---------------------+
   | EYES // MONITORING & SIEM                  |  <- finds out before the users do
   | Wazuh . Zabbix . Grafana . SolarWinds      |
   +--------------------------------------------+
                          |
   +----------------------+---------------------+
   | HANDS // AUTOMATION                        |  <- twice by hand is once too many
   | Ansible . PowerShell . Bash . Python       |
   +--------------------------------------------+

   * it was DNS
```

### Open source

| Project | What it does |
|---|---|
| [**Crowflight**](https://github.com/Badnite-Tech-Games/crowflight) | A friendly window for iperf3: network speed, latency under load, browser test for phones |
| [**Confcrow**](https://github.com/Badnite-Tech-Games/confcrow) | Checks and tidies YAML, nginx, netplan, sshd, fstab and more, with a preview before any change |
| [**WifiMotion**](https://github.com/slymnpmk/WifiMotion) | Experimental Wi-Fi based motion detection for Windows, no extra hardware |
| [**grundig-tv-debloat**](https://github.com/slymnpmk/grundig-tv-debloat) | Reversible debloat list for Grundig Android TV |

### Toolbox

<table>
  <tr>
    <td align="center" width="200"><b>Systems</b></td>
    <td>
      <img src="https://img.shields.io/badge/Windows%20Server-1f2630?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNjY2ZiNCI%2BPHBhdGggZD0iTTEgMy41IDEwIDIuM3Y4LjlIMXpNMTEgMi4xIDIzIC41djEwLjdIMTF6TTEgMTIuMmg5djguOWwtOS0xLjJ6TTExIDEyLjJoMTJ2MTAuOWwtMTItMS42eiIvPjwvc3ZnPg%3D%3D&logoColor=3ccfb4" alt="Windows Server" />
      <img src="https://img.shields.io/badge/Active%20Directory-1f2630?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNjY2ZiNCI%2BPHBhdGggZD0iTTEgMy41IDEwIDIuM3Y4LjlIMXpNMTEgMi4xIDIzIC41djEwLjdIMTF6TTEgMTIuMmg5djguOWwtOS0xLjJ6TTExIDEyLjJoMTJ2MTAuOWwtMTItMS42eiIvPjwvc3ZnPg%3D%3D&logoColor=3ccfb4" alt="Active Directory" />
      <img src="https://img.shields.io/badge/Red%20Hat-1f2630?style=flat-square&logo=redhat&logoColor=3ccfb4" alt="Red Hat" />
      <img src="https://img.shields.io/badge/Debian-1f2630?style=flat-square&logo=debian&logoColor=3ccfb4" alt="Debian" />
      <img src="https://img.shields.io/badge/Ubuntu-1f2630?style=flat-square&logo=ubuntu&logoColor=3ccfb4" alt="Ubuntu" />
      <img src="https://img.shields.io/badge/Rocky%20Linux-1f2630?style=flat-square&logo=rockylinux&logoColor=3ccfb4" alt="Rocky Linux" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Network & Security</b></td>
    <td>
      <img src="https://img.shields.io/badge/Cisco-1f2630?style=flat-square&logo=cisco&logoColor=3ccfb4" alt="Cisco" />
      <img src="https://img.shields.io/badge/Fortinet-1f2630?style=flat-square&logo=fortinet&logoColor=3ccfb4" alt="Fortinet" />
      <img src="https://img.shields.io/badge/Palo%20Alto-1f2630?style=flat-square&logo=paloaltonetworks&logoColor=3ccfb4" alt="Palo Alto" />
      <img src="https://img.shields.io/badge/Check%20Point-1f2630?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNjY2ZiNCI%2BPHBhdGggZD0iTTEyIDEgMyA1djZjMCA1LjUgMy44IDEwLjcgOSAxMiA1LjItMS4zIDktNi41IDktMTJWNXoiLz48L3N2Zz4%3D&logoColor=3ccfb4" alt="Check Point" />
      <img src="https://img.shields.io/badge/pfSense-1f2630?style=flat-square&logo=pfsense&logoColor=3ccfb4" alt="pfSense" />
      <img src="https://img.shields.io/badge/Wazuh-1f2630?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNjY2ZiNCI%2BPHBhdGggZD0iTTEyIDEgMyA1djZjMCA1LjUgMy44IDEwLjcgOSAxMiA1LjItMS4zIDktNi41IDktMTJWNXoiLz48L3N2Zz4%3D&logoColor=3ccfb4" alt="Wazuh" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Virtualization & Containers</b></td>
    <td>
      <img src="https://img.shields.io/badge/VMware%20vSphere-1f2630?style=flat-square&logo=vmware&logoColor=3ccfb4" alt="VMware vSphere" />
      <img src="https://img.shields.io/badge/Hyper--V-1f2630?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNjY2ZiNCI%2BPHBhdGggZD0iTTEgMy41IDEwIDIuM3Y4LjlIMXpNMTEgMi4xIDIzIC41djEwLjdIMTF6TTEgMTIuMmg5djguOWwtOS0xLjJ6TTExIDEyLjJoMTJ2MTAuOWwtMTItMS42eiIvPjwvc3ZnPg%3D%3D&logoColor=3ccfb4" alt="Hyper-V" />
      <img src="https://img.shields.io/badge/Proxmox-1f2630?style=flat-square&logo=proxmox&logoColor=3ccfb4" alt="Proxmox" />
      <img src="https://img.shields.io/badge/Docker-1f2630?style=flat-square&logo=docker&logoColor=3ccfb4" alt="Docker" />
      <img src="https://img.shields.io/badge/Kubernetes-1f2630?style=flat-square&logo=kubernetes&logoColor=3ccfb4" alt="Kubernetes" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Databases</b></td>
    <td>
      <img src="https://img.shields.io/badge/SQL%20Server-1f2630?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzNjY2ZiNCI%2BPGVsbGlwc2UgY3g9IjEyIiBjeT0iNSIgcng9IjkiIHJ5PSIzIi8%2BPHBhdGggZD0iTTMgN3Y1YzAgMS43IDQgMyA5IDNzOS0xLjMgOS0zVjdjMCAxLjctNCAzLTkgM1MzIDguNyAzIDd6bTAgN3Y1YzAgMS43IDQgMyA5IDNzOS0xLjMgOS0zdi01YzAgMS43LTQgMy05IDNzLTktMS4zLTktM3oiLz48L3N2Zz4%3D&logoColor=3ccfb4" alt="SQL Server" />
      <img src="https://img.shields.io/badge/MySQL-1f2630?style=flat-square&logo=mysql&logoColor=3ccfb4" alt="MySQL" />
      <img src="https://img.shields.io/badge/MariaDB-1f2630?style=flat-square&logo=mariadb&logoColor=3ccfb4" alt="MariaDB" />
      <img src="https://img.shields.io/badge/PostgreSQL-1f2630?style=flat-square&logo=postgresql&logoColor=3ccfb4" alt="PostgreSQL" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Backup & Monitoring</b></td>
    <td>
      <img src="https://img.shields.io/badge/Veeam-1f2630?style=flat-square&logo=veeam&logoColor=3ccfb4" alt="Veeam" />
      <img src="https://img.shields.io/badge/Zabbix-1f2630?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjM2NjZmI0IiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEgMTJoNWwzLTggNiAxNiAzLThoNSIvPjwvc3ZnPg%3D%3D&logoColor=3ccfb4" alt="Zabbix" />
      <img src="https://img.shields.io/badge/Grafana-1f2630?style=flat-square&logo=grafana&logoColor=3ccfb4" alt="Grafana" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Automation</b></td>
    <td>
      <img src="https://img.shields.io/badge/Ansible-1f2630?style=flat-square&logo=ansible&logoColor=3ccfb4" alt="Ansible" />
      <img src="https://img.shields.io/badge/PowerShell-1f2630?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjM2NjZmI0IiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIj48cGF0aCBkPSJNMyA1bDcgNy03IDdNMTIgMTloOSIvPjwvc3ZnPg%3D%3D&logoColor=3ccfb4" alt="PowerShell" />
      <img src="https://img.shields.io/badge/Bash-1f2630?style=flat-square&logo=gnubash&logoColor=3ccfb4" alt="Bash" />
      <img src="https://img.shields.io/badge/Python-1f2630?style=flat-square&logo=python&logoColor=3ccfb4" alt="Python" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>After hours</b></td>
    <td>
      <img src="https://img.shields.io/badge/Unity-1f2630?style=flat-square&logo=unity&logoColor=3ccfb4" alt="Unity" />
      <img src="https://img.shields.io/badge/C%23-1f2630?style=flat-square&logo=dotnet&logoColor=3ccfb4" alt="C#" />
      <img src="https://img.shields.io/badge/JavaScript-1f2630?style=flat-square&logo=javascript&logoColor=3ccfb4" alt="JavaScript" />
      <img src="https://img.shields.io/badge/Git-1f2630?style=flat-square&logo=git&logoColor=3ccfb4" alt="Git" />
    </td>
  </tr>
</table>

### Certifications

<p>
  <img src="https://img.shields.io/badge/Cisco-CCNA-3ccfb4?style=flat-square&logo=cisco&logoColor=3ccfb4&labelColor=1f2630" alt="CCNA" />
  <img src="https://img.shields.io/badge/LPI-LPIC--1-3ccfb4?style=flat-square&logo=linux&logoColor=3ccfb4&labelColor=1f2630" alt="LPIC-1" />
  <img src="https://img.shields.io/badge/LPI-Linux%20Essentials-3ccfb4?style=flat-square&logo=linux&logoColor=3ccfb4&labelColor=1f2630" alt="LPI Linux Essentials" />
</p>

<p align="center">
  <a href="https://badnite.tech"><img src="https://img.shields.io/badge/badnite.tech-1f2630?style=flat-square" alt="badnite.tech" /></a>
  <a href="https://badnitegames.co"><img src="https://img.shields.io/badge/badnitegames.co-1f2630?style=flat-square" alt="badnitegames.co" /></a>
  <a href="https://github.com/Badnite-Tech-Games"><img src="https://img.shields.io/badge/Badnite--Tech--Games-1f2630?style=flat-square&logo=github&logoColor=white" alt="GitHub organization" /></a>
</p>

<p align="center"><sub>Most of my work lives behind firewalls. If you can see it from here, we should talk.</sub></p>
