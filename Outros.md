**Outros**

[Cisco - Como configurar Switch Gerenciável e Roteado](https://www.youtube.com/watch?v=YEte1DDucLI&list=PLucm8g_ezqNoXWMJKS31D7kFVd_oTg_kk) <br>

**Ip loopback**  - 127.0.0.1 (Teste do host)<br>
**APIPA** - 169.254.0.1 até 169.254.255.254 (Atribuir um ip a um terminal) <br>

**Script de definição de rede**

ipconfig /release  <br>

ipconfig /renew  <br>

ipconfig /flushdns  <br>

Netsh winsock reset  <br> 

net localgroup administradores localservice /add   <br>

fsutil resource setautoreset true C:\   <br>

netsh int ip reset resetlog.txt    <br>

netsh winsock reset all  <br>

netsh int 6to4 reset all <br>

Netsh int ip reset all <br>

netsh int ipv4 reset all <br>

netsh int ipv6 reset all <br>

netsh int httpstunnel reset all <br>

netsh int isatap reset all <br>

netsh int portproxy reset all  <br>

netsh int tcp reset all <br>

netsh int teredo reset all <br>

Netsh int ip reset <br>

Netsh winsock reset <br>


Descobrir mac de outro computador na rede <br>

arp -a | findstr "digite o ip de destino"
