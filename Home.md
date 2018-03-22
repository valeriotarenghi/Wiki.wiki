Restart ZFS Storage Appliance
Il riavvio viene fatto con comandi specifici dello ZFS (takeover/failback) che garantiscono lo switch delle risorse da una testa all'altra e fanno in modo che i FS esportati restino montati e disponibili sui dbserver.

L’esempio e’ fatto sullo ZFS utilizzato da CBA (ite01), composto dalle teste it029ass e it030ass. Se fosse possibile operare via interfaccia grafica (https://it029ass:215 e https://it030ass:215) la procedura e' abbastanza semplice, tuttavia e' richiesto essere in VPN, se l'interfaccia grafica non dovesse funzionare queste sono le operazioni da fare command line.

Procedura Operativa:
Operare da ite01db01 come oracle (per collegarsi allo ZFS root/oracle123)

Collegarsi da ssh_milan come utente oracle/welcome1

++
vtarengh@vossh2ss:/home/vtarengh$ ssh oracle@ite01db01

Password: welcome1

[CBA1] oracle@ite01db01 [/home/oracle] $ ssh root@it029ass ( se non funziona usare it029ass-priv)

Password: oracle123

Last login: Fri Jun 30 08:22:20 2017 from 10.246.24.134

it029ass:> configuration

it029ass:configuration> cluster

it029ass:configuration cluster>``