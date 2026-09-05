
**Solução de problemas**

[Troubleshooting e Comandos de Rede](https://www.youtube.com/playlist?list=PLLXMG3RVAx2vhemHb89186ayo7_tnqCcW) <br>
[Analisar o relatório de rede sem fio](https://support.microsoft.com/pt-br/help/4000462/windows-10-analyzing-wireless-network-report) <br> 
[Problema com IP/DHCP terminal não capitura IP dinamico](https://www.youtube.com/watch?v=4vOkx8-ArHg) <br>
[Comando de Troubleshooting de Redes Windows Server/Windows ](https://www.udemy.com/course/rede-com-windows-server-2016-70-741-prep/learn/lecture/11380224#announcements) <br>
[Troubleshooting e Comandos de Rede](https://www.youtube.com/playlist?list=PLLXMG3RVAx2vhemHb89186ayo7_tnqCcW)<br>

Associado a [CMD-Prompt-de-Comando](https://github.com/Wanderson304/CMD-Prompt-de-Comando/wiki/Outros) <br>

**Outros**

[Route Print Command – Show Routing Table on Windows](https://www.configserverfirewall.com/windows-10/show-routing-table-windows/#google_vignette) <br>
[Comandos de rede cmd - ping, tracert, pathping e arp](https://www.youtube.com/watch?v=6vFtsXJ1eTI) - OK<br>
[X WTR do PoP-BA: Troubleshooting de Redes, Computadores e Sistemas](https://www.youtube.com/watch?v=EnqN3Tf3EPc) - OK <br>
[Caso de Estudo de Troubleshooting de Redes](https://www.youtube.com/watch?v=fOmiTi6VtgY) - OK <br>

[Sete comandos para realizar troubleshooting de redes](https://thiagoti.wordpress.com/2013/07/16/sete-comandos-para-realizar-troubleshooting-de-redes/) <br>
[Solução de problemas avançada de conectividade de rede sem fio](https://docs.microsoft.com/pt-br/windows/client-management/advanced-troubleshooting-wireless-network-connectivity) <br>
[Como Rastrear a sua Conexão de Rede com NETSTAT](https://www.youtube.com/watch?v=YCYNSb50EL4) <br>
[How to Use the Ping Command for Testing in Windows](https://www.lifewire.com/ping-command-2618099) - [[TOP de mais]] <br>

**Check list para problemas de redes**

A primeira coisa a se **verificar é o cabo de rede**, pois os problemas físicos no cabo são muito comuns. Você pode utilizar um testador simples de cabos ou <br> simplesmente pegar esse cabo suspeito e colocar em um ponto que você tem 100% de certeza que esteja funcionando, se ao conectar o cabo ele funcionar<br> com certeza não será o cabo o problema. <br>
Não é o cabo? **Faça um ping para 127.0.0.1 que é a loopback do computador**, **se ele responder você garante que não tem problemas no driver**. Se sua rede for <br> IPv6 o ping deve ser dado para o endereço ::1.
Com o**ipconfig /all** ou os **comandos do Linux (ifconfig)** verifique as configurações da placa de rede, pois se forem manuais (IP Fixo) você pode ter errado <br>algum parâmetro como gateway, máscara ou DNS.
Utilize o **ipconfig** ou os comandos do Linux mostrados e verifique qual seu gateway para realizar um ping para ele. <br>
Se o gateway responder procure pingar o DNS, pois ele é quem resolve os nomes de Internet. <br>
Com esse passo a passo você consegue identificar onde está a maior parte dos problema e ir até essa fonte, procure sempre isolar o problema para saber <br>onde atacar para a resolução. <br>

**Telnet**

[Como fazer testes de conectividade: Tracert e Telnet | KingHost](https://www.youtube.com/watch?v=YDk-QMoQwlY) <br>
[Teste de envio e recebimento via Telnet](https://ajuda.locaweb.com.br/wiki/teste-de-envio-e-recebimento-via-telnet/) <br>
[Testando a conectividade de porta com Telnet (2015980)](https://kb.vmware.com/s/article/2015980?lang=pt_PT) <br> 
[Como utilizar o Telnet](https://ajuda.locaweb.com.br/wiki/como-utilizar-o-telnet/) <br>
[Como usar o Iperf para testes em redes](https://www.youtube.com/watch?v=-rZmfBtTqA8) <br>
[Telnet como instalar e usar no windows](https://educoutinho.com.br/windows/telnet-como-instalar-e-usar-no-windows/) <br>

**Comandos** 

**Trecert**

Exemplo: Trecert [ IP ]

Usado para mostrar a rota do ping e atéonde o trafego ta chegando.

**route print**

Exemplo: route print

Mostra as rotas que o computador conhece.

