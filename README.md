# Guida completa alla configurazione IPv6 Dual-Stack con NAT66 e Hardening su ImmortalWrt (Quectel RM551E-GL + Wind Tre)

Questa guida permette di ricostruire da zero su un'installazione vergine di **ImmortalWrt 24.10** (con modem **Quectel RM551E-GL** su rete mobile **Wind Tre** e client **Parrot OS**) un ambiente **IPv6 Dual-Stack** stabile, persistente al riavvio e isolato tramite **NAT66**.

---

## 1. Architettura della soluzione

Le reti mobili 3GPP (come Wind Tre) assegnano all'interfaccia del modem (`wwan0_1`) un singolo prefisso `/64` punto-punto senza delegare un prefisso aggiuntivo per la rete locale (`DHCPv6-PD`) e instradano verso la SIM esclusivamente l'indirizzo registrato dal modem stesso.

Per evitare packet loss e mantenere isolata la rete interna:

* **LAN (`br-lan`)**: utilizza esclusivamente indirizzi privati **ULA** (`fd06:db47:5ca6::/64`) annunciati tramite SLAAC (`odhcpd`).
* **WAN Mobile (`wwan0_1` / `USBv6`)**: negozia un contesto dual-stack `IPV4V6` nativo e applica **NAT66** (`masq6='1'`) tramite `fw4` (`nftables`), mascherando tutto il traffico LAN dietro l'unico indirizzo IPv6 pubblico del router.
* **Hardening**: tutti i servizi di amministrazione (`LuCI` e `SSH`) sono vincolati agli indirizzi interni della LAN; la zona `wan` blocca ogni connessione non richiesta (`REJECT`).

---

## 2. Configurazione NVRAM del modem Quectel RM551E-GL

Prima di intervenire sul router, è necessario assicurarsi che il contesto PDP primario (`CID 1`) del modem sia impostato in modalità dual-stack `IPV4V6` e salvato nella memoria non volatile (NVRAM), così da negoziare IPv6 ad ogni accensione a freddo.

Collegati in SSH al router (`ssh root@192.168.100.1`) ed esegui:

```sh
echo -e 'AT+CGDCONT=1,"IPV4V6","internet.it"\r' > /dev/ttyUSB3
sleep 1
echo -e 'AT&W\r' > /dev/ttyUSB3

```

*(Nota: se la porta AT del tuo modem corrisponde a `/dev/ttyUSB2`, sostituisci il percorso del dispositivo).*

---

## 3. Configurazione rapida su ImmortalWrt vergine (Script unico)

Su un'installazione pulita di **ImmortalWrt 24.10**, collegati via SSH (`root@192.168.100.1`) ed esegui i seguenti blocchi di comandi (suddivisi per evitare troncamenti del buffer SSH).

### Blocco A: Parametri Kernel (`sysctl.conf`)

Quando il routing IPv6 (`forwarding=1`) è attivo su un router Linux, il kernel ignora di default i Router Advertisement in ingresso sulla WAN. Impostando `accept_ra=2`, le interfacce `wwan0` e `wwan0_1` accettano regolarmente il prefisso e il gateway dalla cella Wind Tre:

```sh
grep -q "wwan0.accept_ra=2" /etc/sysctl.conf || printf "\nnet.ipv6.conf.wwan0.accept_ra=2\nnet.ipv6.conf.wwan0_1.accept_ra=2\n" >> /etc/sysctl.conf
sysctl -p

```

### Blocco B: Rete, QModem e Annunci LAN (`network`, `qmodem`, `dhcp`)

Disattiva l'estensione del prefisso pubblico verso la LAN (`extend_prefix='0'`), consente l'instradamento di sorgenti ULA sulla WAN mobile (`sourcefilter='0'`) e forza `odhcpd` ad annunciare sempre il router come gateway IPv6 predefinito (`ra_default='1'`):

```sh
uci set qmodem.2_1.pdp_type='ipv4v6'
uci set qmodem.2_1.extend_prefix='0'
uci commit qmodem

uci set network.USBv6.sourcefilter='0'
uci set network.lan.ip6assign='64'
uci commit network

uci set dhcp.lan.dhcpv6='disabled'
uci set dhcp.lan.ra='server'
uci set dhcp.lan.ra_slaac='1'
uci set dhcp.lan.ra_default='1'
uci set dhcp.lan.ra_flags='none'
uci commit dhcp

```

### Blocco C: Firewall, NAT66 e Hardening dei servizi (`firewall`, `uhttpd`, `dropbear`)

Attiva il NAT66 (`masq6='1'`) sulla zona `wan`, include `USBv6` nella zona `wan`, chiude l'inoltro di pacchetti non richiesti (IPSec pass-through ed Echo-Request verso la LAN) e vincola `LuCI` (`uhttpd`) e `SSH` (`dropbear`) esclusivamente agli indirizzi IPv4 e IPv6 della LAN:

```sh
ULA_PREFIX=$(uci get network.globals.ula_prefix | cut -d'/' -f1)

uci del_list firewall.@zone[1].network='USBv6' 2>/dev/null
uci add_list firewall.@zone[1].network='USBv6'
uci set firewall.@zone[1].input='REJECT'
uci set firewall.@zone[1].forward='REJECT'
uci set firewall.@zone[1].masq6='1'
uci del_list firewall.@rule[6].icmp_type='echo-request' 2>/dev/null
uci set firewall.@rule[7].enabled='0'
uci set firewall.@rule[8].enabled='0'
uci commit firewall

uci delete uhttpd.main.listen_http 2>/dev/null
uci add_list uhttpd.main.listen_http='192.168.100.1:80'
uci add_list uhttpd.main.listen_http="[${ULA_PREFIX}1]:80"
uci commit uhttpd

uci set dropbear.@dropbear[0].Interface='lan'
uci commit dropbear

```

### Blocco D: Applicazione delle modifiche

Riavvia i servizi di rete e sicurezza (oppure esegui direttamente `reboot` per testare l'avvio a freddo):

```sh
/etc/init.d/network restart
/etc/init.d/odhcpd restart
/etc/init.d/firewall restart
/etc/init.d/uhttpd restart
/etc/init.d/dropbear restart

```

---

## 4. Hardening del client Linux (Parrot OS)

### Attivazione delle IPv6 Privacy Extensions

Sul client **Parrot OS**, attiva in modo permanente le **IPv6 Privacy Extensions** (`use_tempaddr=2`) affinché il sistema generi e ruoti indirizzi IPv6 temporanei invece di derivarli dall'indirizzo MAC della scheda di rete (`enx00e04c680012`):

```sh
printf "net.ipv6.conf.all.use_tempaddr=2\nnet.ipv6.conf.default.use_tempaddr=2\n" | sudo tee /etc/sysctl.d/99-ipv6-privacy.conf >/dev/null
sudo sysctl --system >/dev/null

```

### Priorità del traffico IPv6 ULA rispetto a IPv4 (`/etc/gai.conf`)

Poiché la rete locale utilizza indirizzi privati **ULA** (`fd06:db47:5ca6::/48`) tradotti in uscita tramite **NAT66**, i sistemi Linux e i browser applicano di default le regole di selezione degli indirizzi dello standard **RFC 6724**, che assegnano a IPv4 pubblico (precedenza `35`) una priorità superiore rispetto alle sottoreti ULA (precedenza `3`). Senza questa correzione, sui siti dual-stack il sistema preferirebbe comunque IPv4, relegando IPv6 al solo traffico IPv6-only.

Aggiungendo queste due direttive a `/etc/gai.conf` si istruisce `glibc` (e i browser che si appoggiano al resolver di sistema, come Chromium) ad associare il prefisso locale `fd06:db47:5ca6::/48` allo spazio degli indirizzi IPv6 globali (`label 1`) e ad elevarne la precedenza a `50` (superiore al `35` di IPv4), rendendo IPv6 il canale principale predefinito per tutta la navigazione:

```sh
sudo sh -c 'printf "\nlabel fd06:db47:5ca6::/48 1\nprecedence fd06:db47:5ca6::/48 50\n" >> /etc/gai.conf'

```

*(Nota: se si reinstalla ImmortalWrt da zero e il router genera un nuovo `ula_prefix` casuale in `/etc/config/network`, sostituire `fd06:db47:5ca6::/48` con il nuovo prefisso `/48` assegnato).*

---

## 5. Checklist di verifica post-riavvio

Dopo un riavvio completo del router (`reboot`), attendi circa **50–60 secondi** affinché il modem completi la registrazione sulla rete Wind Tre, quindi esegui questi controlli:

| Ambito | Comando | Risultato atteso |
| --- | --- | --- |
| **Indirizzi Client (Parrot OS)** | `ip -6 addr show scope global` | Presente **solo** il prefisso ULA (`fd06:...`) con flag `temporary dynamic`; nessun indirizzo pubblico `2a02:...` esposto sul PC. |
| **Uscita IPv6 (Parrot OS)** | `curl -6 ifconfig.io` | Restituisce l'indirizzo IPv6 pubblico assegnato al router (`2a02:b125:...`). |
| **Stabilità (Parrot OS)** | `ping -6 -c 5 2620:fe::fe` | `0% packet loss`. |
| **Socket Router (ImmortalWrt)** | `netstat -tlpn | grep -E "uhttpd|dropbear"` | In ascolto **solo** su `192.168.100.1` e `[fd06:...::1]` (nessun `0.0.0.0` o `:::`). |
| **NAT66 Attivo (ImmortalWrt)** | `nft list chain inet fw4 srcnat` | Presente `oifname { "eth1", "wwan0_1" } jump srcnat_wan` con masquerade IPv6. |

---

## 6. Risoluzione rapida di eventuali anomalie (Troubleshooting)

* **Se dopo un cold boot `wwan0_1` non riceve il prefisso pubblico entro 60 secondi:**
In alcune condizioni di segnale cellulare debole all'avvio, `USBv6` può avviarsi prima che la cella invii il Router Advertisement. Puoi sollecitare manualmente la negoziazione (o inserirla in `/etc/rc.local` prima di `exit 0`) con:
```sh
rdisc6 -1 wwan0_1 && ifdown USBv6 && sleep 2 && ifup USBv6

```


* **Backup della configurazione funzionante:**
Per salvare su PC una copia completa di tutti i file di configurazione modificati sul router:
```sh
ssh root@192.168.100.1 "uci export network; uci export qmodem; uci export dhcp; uci export firewall; uci export uhttpd; cat /etc/sysctl.conf" > immortalwrt-ipv6-nat66-backup.txt

```
