<p align="center">
  <img src="./assets/header.svg" width="100%" alt="$ whoami — Senior System & Network Administrator" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=2800&pause=900&color=39FF14&center=true&vCenter=true&width=640&lines=It's+not+the+network.;OK+fine%2C+it's+DNS.+It's+always+DNS.;Have+you+tried+turning+it+off+and+on+again%3F;Uptime%3A+99.9%25+%C2%B7+Patience%3A+12%25;Works+on+my+server+%C2%AF%5C_(%E3%83%84)_%2F%C2%AF" alt="typing" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/experience-9%2B%20years-39ff14?style=flat-square&labelColor=000000" alt="experience" />
  <img src="https://img.shields.io/badge/uptime%20SLA-%3E99.9%25-39ff14?style=flat-square&labelColor=000000" alt="uptime" />
  <img src="https://img.shields.io/badge/coffee-critical-ff3131?style=flat-square&labelColor=000000" alt="coffee" />
  <img src="https://img.shields.io/badge/tickets%20closed-yes-39ff14?style=flat-square&labelColor=000000" alt="tickets" />
</p>

```console
root@prod:~# cat /etc/motd

  Senior System & Network Administrator · Ankara, TR
  9+ years keeping defense, finance and public-sector infrastructure alive.

  - Builds data centers from bare racks to "why is it so quiet in here"
  - Designs DR so the trading floor never finds out something broke
  - Segments networks until lateral movement gives up and goes home
  - Automates the boring parts, then gets asked to automate the rest

  By night: making games at Badnite Games. Different bugs, same coffee.

root@prod:~# uptime
  up 9 years, load average: way too many tickets
```

### 🗺️ The stack, drawn by someone who has to fix it

```text
                .-~~~~~~~~-.
           .-~~(  THE      )~~-.
          (     INTERNET        )     <- hostile. as usual.
           `-.___________________.-'
                          |
   +----------------------+---------------------+
   | EDGE // NGFW                               |  <- says "no" for a living
   | FortiGate . Palo Alto . Check Point        |
   | pfSense . WatchGuard                       |
   | IPS/IDS . WAF . IPsec/SSL VPN . SD-WAN     |
   | CIS Benchmarks . vuln assessment           |
   +--------------------------------------------+
                          |
   +----------------------+---------------------+
   | CORE // SWITCHING & ROUTING                |  <- the reason it's never the network*
   | Cisco IOS/NX-OS . Huawei                   |
   | BGP . OSPF . STP . LACP . NAT . ACL        |
   +------+------------------------------+------+
          |               |              |
      [VLAN 10]       [VLAN 20]      [VLAN 99]
        users          servers         mgmt  <- don't.
                          |
   +----------------------+---------------------+
   | COMPUTE // VIRTUALIZATION                  |  <- where the VMs breed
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
   | DATA // DATABASES                          |  <- nobody drops a table on my watch
   | SQL Server . MySQL . MariaDB . PostgreSQL  |
   | Always On . replication . backup/restore   |
   | indexing . query tuning                    |
   +--------------------------------------------+
                          |
   +----------------------+---------------------+
   | BACKUP // DR                               |  <- RTO/RPO: tested, not hoped
   | Veeam B&R . Acronis . storage replication  |
   | SAN . NAS . iSCSI . NFS . RAID             |
   +--------------------------------------------+
                          |
   +----------------------+---------------------+
   | EYES // MONITORING & SIEM                  |  <- I see everything. mostly.
   | Wazuh . Zabbix . Grafana . SolarWinds      |
   +--------------------------------------------+
                          |
   +----------------------+---------------------+
   | HANDS // AUTOMATION                        |  <- if I did it twice, it's a script
   | Ansible . PowerShell . Bash . Python       |
   +--------------------------------------------+

   * it's DNS.
```

### 🚀 Open source

| Project | What it does |
|---|---|
| [**Crowflight**](https://github.com/Badnite-Tech-Games/crowflight) | A friendly window for iperf3: network speed, latency under load, browser test for phones |
| [**Confcrow**](https://github.com/Badnite-Tech-Games/confcrow) | Checks and tidies YAML, nginx, netplan, sshd, fstab and more, with a preview before any change |
| [**WifiMotion**](https://github.com/slymnpmk/WifiMotion) | Experimental Wi-Fi based motion detection for Windows, no extra hardware |
| [**grundig-tv-debloat**](https://github.com/slymnpmk/grundig-tv-debloat) | Reversible debloat list for Grundig Android TV |

### 🧰 Toolbox

<table>
  <tr>
    <td align="center" width="200"><b>Systems</b></td>
    <td>
      <img src="https://img.shields.io/badge/Windows%20Server-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM5ZmYxNCI%2BPHBhdGggZD0iTTEgMy41IDEwIDIuM3Y4LjlIMXpNMTEgMi4xIDIzIC41djEwLjdIMTF6TTEgMTIuMmg5djguOWwtOS0xLjJ6TTExIDEyLjJoMTJ2MTAuOWwtMTItMS42eiIvPjwvc3ZnPg%3D%3D&logoColor=39ff14" alt="Windows Server" />
      <img src="https://img.shields.io/badge/Active%20Directory-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM5ZmYxNCI%2BPHBhdGggZD0iTTEgMy41IDEwIDIuM3Y4LjlIMXpNMTEgMi4xIDIzIC41djEwLjdIMTF6TTEgMTIuMmg5djguOWwtOS0xLjJ6TTExIDEyLjJoMTJ2MTAuOWwtMTItMS42eiIvPjwvc3ZnPg%3D%3D&logoColor=39ff14" alt="Active Directory" />
      <img src="https://img.shields.io/badge/Red%20Hat-0d1117?style=for-the-badge&logo=redhat&logoColor=39ff14" alt="Red Hat" />
      <img src="https://img.shields.io/badge/Debian-0d1117?style=for-the-badge&logo=debian&logoColor=39ff14" alt="Debian" />
      <img src="https://img.shields.io/badge/Ubuntu-0d1117?style=for-the-badge&logo=ubuntu&logoColor=39ff14" alt="Ubuntu" />
      <img src="https://img.shields.io/badge/Rocky%20Linux-0d1117?style=for-the-badge&logo=rockylinux&logoColor=39ff14" alt="Rocky Linux" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Network & Security</b></td>
    <td>
      <img src="https://img.shields.io/badge/Cisco-0d1117?style=for-the-badge&logo=cisco&logoColor=39ff14" alt="Cisco" />
      <img src="https://img.shields.io/badge/Fortinet-0d1117?style=for-the-badge&logo=fortinet&logoColor=39ff14" alt="Fortinet" />
      <img src="https://img.shields.io/badge/Palo%20Alto-0d1117?style=for-the-badge&logo=paloaltonetworks&logoColor=39ff14" alt="Palo Alto" />
      <img src="https://img.shields.io/badge/Check%20Point-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM5ZmYxNCI%2BPHBhdGggZD0iTTEyIDEgMyA1djZjMCA1LjUgMy44IDEwLjcgOSAxMiA1LjItMS4zIDktNi41IDktMTJWNXoiLz48L3N2Zz4%3D&logoColor=39ff14" alt="Check Point" />
      <img src="https://img.shields.io/badge/pfSense-0d1117?style=for-the-badge&logo=pfsense&logoColor=39ff14" alt="pfSense" />
      <img src="https://img.shields.io/badge/Wazuh-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM5ZmYxNCI%2BPHBhdGggZD0iTTEyIDEgMyA1djZjMCA1LjUgMy44IDEwLjcgOSAxMiA1LjItMS4zIDktNi41IDktMTJWNXoiLz48L3N2Zz4%3D&logoColor=39ff14" alt="Wazuh" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Virtualization & Containers</b></td>
    <td>
      <img src="https://img.shields.io/badge/VMware%20vSphere-0d1117?style=for-the-badge&logo=vmware&logoColor=39ff14" alt="VMware vSphere" />
      <img src="https://img.shields.io/badge/Hyper--V-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM5ZmYxNCI%2BPHBhdGggZD0iTTEgMy41IDEwIDIuM3Y4LjlIMXpNMTEgMi4xIDIzIC41djEwLjdIMTF6TTEgMTIuMmg5djguOWwtOS0xLjJ6TTExIDEyLjJoMTJ2MTAuOWwtMTItMS42eiIvPjwvc3ZnPg%3D%3D&logoColor=39ff14" alt="Hyper-V" />
      <img src="https://img.shields.io/badge/Proxmox-0d1117?style=for-the-badge&logo=proxmox&logoColor=39ff14" alt="Proxmox" />
      <img src="https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=39ff14" alt="Docker" />
      <img src="https://img.shields.io/badge/Kubernetes-0d1117?style=for-the-badge&logo=kubernetes&logoColor=39ff14" alt="Kubernetes" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Databases</b></td>
    <td>
      <img src="https://img.shields.io/badge/SQL%20Server-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM5ZmYxNCI%2BPGVsbGlwc2UgY3g9IjEyIiBjeT0iNSIgcng9IjkiIHJ5PSIzIi8%2BPHBhdGggZD0iTTMgN3Y1YzAgMS43IDQgMyA5IDNzOS0xLjMgOS0zVjdjMCAxLjctNCAzLTkgM1MzIDguNyAzIDd6bTAgN3Y1YzAgMS43IDQgMyA5IDNzOS0xLjMgOS0zdi01YzAgMS43LTQgMy05IDNzLTktMS4zLTktM3oiLz48L3N2Zz4%3D&logoColor=39ff14" alt="SQL Server" />
      <img src="https://img.shields.io/badge/MySQL-0d1117?style=for-the-badge&logo=mysql&logoColor=39ff14" alt="MySQL" />
      <img src="https://img.shields.io/badge/MariaDB-0d1117?style=for-the-badge&logo=mariadb&logoColor=39ff14" alt="MariaDB" />
      <img src="https://img.shields.io/badge/PostgreSQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=39ff14" alt="PostgreSQL" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Backup & Monitoring</b></td>
    <td>
      <img src="https://img.shields.io/badge/Veeam-0d1117?style=for-the-badge&logo=veeam&logoColor=39ff14" alt="Veeam" />
      <img src="https://img.shields.io/badge/Zabbix-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMzlmZjE0IiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEgMTJoNWwzLTggNiAxNiAzLThoNSIvPjwvc3ZnPg%3D%3D&logoColor=39ff14" alt="Zabbix" />
      <img src="https://img.shields.io/badge/Grafana-0d1117?style=for-the-badge&logo=grafana&logoColor=39ff14" alt="Grafana" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>Automation</b></td>
    <td>
      <img src="https://img.shields.io/badge/Ansible-0d1117?style=for-the-badge&logo=ansible&logoColor=39ff14" alt="Ansible" />
      <img src="https://img.shields.io/badge/PowerShell-0d1117?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMzlmZjE0IiBzdHJva2Utd2lkdGg9IjIuNSIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIj48cGF0aCBkPSJNMyA1bDcgNy03IDdNMTIgMTloOSIvPjwvc3ZnPg%3D%3D&logoColor=39ff14" alt="PowerShell" />
      <img src="https://img.shields.io/badge/Bash-0d1117?style=for-the-badge&logo=gnubash&logoColor=39ff14" alt="Bash" />
      <img src="https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=39ff14" alt="Python" />
    </td>
  </tr>
  <tr>
    <td align="center" width="200"><b>After hours</b></td>
    <td>
      <img src="https://img.shields.io/badge/Unity-0d1117?style=for-the-badge&logo=unity&logoColor=39ff14" alt="Unity" />
      <img src="https://img.shields.io/badge/C%23-0d1117?style=for-the-badge&logo=dotnet&logoColor=39ff14" alt="C#" />
      <img src="https://img.shields.io/badge/JavaScript-0d1117?style=for-the-badge&logo=javascript&logoColor=39ff14" alt="JavaScript" />
      <img src="https://img.shields.io/badge/Git-0d1117?style=for-the-badge&logo=git&logoColor=39ff14" alt="Git" />
    </td>
  </tr>
</table>

### 📜 Certified (so it's official)

<p>
  <img src="https://img.shields.io/badge/Cisco-CCNA-39ff14?style=for-the-badge&logo=cisco&logoColor=39ff14&labelColor=0d1117" alt="CCNA" />
  <img src="https://img.shields.io/badge/LPI-LPIC--1-39ff14?style=for-the-badge&logo=linux&logoColor=39ff14&labelColor=0d1117" alt="LPIC-1" />
  <img src="https://img.shields.io/badge/LPI-Linux%20Essentials-39ff14?style=for-the-badge&logo=linux&logoColor=39ff14&labelColor=0d1117" alt="LPI Linux Essentials" />
</p>

### 📈 Proof of life

<p align="center">
  <img src="https://streak-stats.demolab.com?user=slymnpmk&hide_border=true&background=000000&ring=39FF14&fire=FF3131&currStreakLabel=39FF14&sideLabels=39FF14&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8B949E&stroke=0D3B1E" alt="streak" />
</p>

<p align="center">
  <a href="https://badnite.tech"><img src="https://img.shields.io/badge/badnite.tech-000000?style=for-the-badge&logo=googlechrome&logoColor=39ff14" alt="badnite.tech" /></a>
  <a href="https://badnitegames.co"><img src="https://img.shields.io/badge/badnitegames.co-000000?style=for-the-badge&logo=unity&logoColor=white" alt="badnitegames.co" /></a>
  <a href="https://github.com/Badnite-Tech-Games"><img src="https://img.shields.io/badge/@Badnite--Tech--Games-000000?style=for-the-badge&logo=github&logoColor=white" alt="org" /></a>
</p>

<p align="center"><sub><i>Most of my work runs behind firewalls you're not allowed to see. That's kind of the point.</i></sub></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&color=0:0d3b1e,100:000000&height=100&section=footer" alt="footer" />
</p>
