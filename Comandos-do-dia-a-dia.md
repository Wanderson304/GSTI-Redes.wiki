
**Comandos do dia a dia**

**Configuração de rede:** <br>

**IP** – Endereço contendo 4 Octetos que identifica o computador em uma rede. <br>
**Máscara** - Identifica a classe do IP usado, na verdade indica a quantidade de computadores que<br>
podem ser configurados em uma rede contínua.<br>
**Gateway** – identifica o endereço do equipamento que é a saída da rede para se comunicar com a <br>
Internet ou outras redes da empresa, pode ser um servidor Proxy ou um roteador. <br>
**DNS** – Endereço do servidor de DNS (servidor de nomes) para facilitar o encontro de outros <br>
computadores na rede ou na Internet. <br>



**Redefinição básica das configurações de rede** <br>

ipconfig /release <Enter> <br>
ipconfig /renew <Enter> <br>
ipconfig /flushdns <Enter> <br>
ipconfig /registerdns <Enter> <br>
nbtstat -rr <Enter> <br>
netsh int ip reset all <Enter> <br>
netsh winsock reset <Enter> <br>

**Configurando e Solucionando problemas IPv4** <br>

Comandos importantes no Windows para verificar a configuração da rede:<br>
**IPCONFIG**– Visualiza informações de interfaces e IP da máquina <br>
**IPCONFIG /ALL** – Visualização completa <br>
**IPCONFIG /displaydns** - Exibe o cache de resolução de hosts (DNS)<br>
**IPCONFIG /FLUSHDNS** – Limpa o CACHE DNS da máquina <br>
**IPCONFIG /REGISTERDNS** – força o PC a se registrar o DNS <br>
**IPCONFIG /RELEASE** – Limpa a configuração IP da máquina via DHCP <br>
**IPCONFIG /RENEW**– Renova a configuração via DHCP <br>
**PING <ip>** – Testa a conectividade entre computadores <br>
**PING <ip>** – T – Testa de forma contínua <br>
**TRACERT <ip>** – Testa a rota utilizada para se conectar a um outro computador <br>
**PathPing** - Recursos do PING e TRACERT com estatísticas mais detalhadas <br>
**ARP** –a – Resolve endereçamento IP /MAC <br>
**NetDiag** - Bateria de diagnostico de rede** <br>

**Endereço APIPA** - 169.254.x.x/16 <br>
**LoopBack [endereço]** – Deve retornar o IP do endereço ou endereço do IP  <br>

**Exibir tabela de rotiamento do computador (Dos) <br>
- route print <br>

**Exibir conexões ativas/abertas
- netstat -an
- netstat -n

**Exibir portas ativas/abertas
- netstat -a

**Exibir portas TCP abertas
- netstat -ano | findstr -i LISTENING 

**Exibir portas UDP abertas
- netstat -ano | findstr -i * : * 




**Exibir tabela ARP <br>
- arp -a <br>

**Limpar cache tabela ARP <br>
- arp -d <br>

**Descobrir o MTU da interface** <br>
- netsh interface ipv4 show subinterfaces <br>

**Ping determinando o tamanho do MTU - Determinando a quantidade de bytes** <br>
**Um MTU por padrão é enviado com 1500 Bytes, mas pode ser alterado** <br>
**-l - Letra L** <br>

**Evio com fragmentação** <br>
ping -l [1500] www.google.com.br <br>

**Evio sem fragmentação** <br>
ping -l [1500] -f www.google.com.br <br>

**Exibir os nomes NetBIOS que estão em uso por um dispositiv** <br>
NbtStat -n <br>

**Exibir cache de resolução de nomes NetBIOS** <br>
NbtStat -c <br>

**Exibir quantos nomes NetBIOS o dispositivo conseguiu resolver recentemente** <br>
NbtStat -r <br>

**Exibir o Hostname do dispositivo** <br>
Hostname <br>

**Exibir endereço e IP do servidor associados ao dispositivo** <br>
NSLookup <br>

**teste de ping com perda de pacote**

Obs. 1024 é o tamanho do pacote.

ping -t site_ou_ip -1024