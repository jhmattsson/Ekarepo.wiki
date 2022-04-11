# Käyttöjärjestelmä
Käyttöjärjestelmä on Windows 2019 Server 64 bit (mahdollisesti service pack ?) ja siihen asennettiin graafinen käyttöliittymä. Maa-asetukset Finnish ja näppäimistö Finland.

## Verkko-asetukset

| Asetus | Arvo | 
|---|---|
Konenimi(host) | MaanantaiAD
Toimialue(domain) | maanantai.intra
NetBIOS-toimialue | MAANANTAI
IP-osoite | 192.168.192.70 /24
Reititin (default gateway) | 192.168.192.2
Ensisijainen DNS-palvelin | 127.0.0.1

# Palvelinroolit
Palvelimeen asennettiin seuraavat roolit:
* Active Directory Directory Services (ADDS)
* DNS Server

Roolien asennuksen yhteydessä lisättiin niihin liittyvät hallintatyökalut.

Roolien lisäysasetukset on määritelty seuraavassa XML-tiedostossa: 
AD:n asetukset ilmenevät seuraavasta skriptistä, jolla voidaan suorittaa konfigurointi uudelleen:
(https://github.com/jhmattsson/Ekarepo/blob/main/ADAsetukset.xml)


``` powershell
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "maanantai.intra" `
-DomainNetbiosName "MAANANTAI" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```

## DNS-palvein
AD:n asennus lisää automaattisesti DNS-rollin ja tekee tarvittavat vyöhykkeet (zone) ja auktorisoi DNS-palvelimen AD-palveluun.
DNS forwarders-palvelimet määritellään käsin. VMWare-ympäristössä ensimmäinen Forwarder-palvelin on VMWaren DNS-palvelin `192.168.196.2`

### Maanantai.intran DNS-tietueet

Maanantai.intra-toimialueen DNS-palvelin on dynaaminen DNS-palvelin, jonka tiedot päivittyvät AD:n konetietojen perusteella. Windows-verkkoon kuulumattomat koneet on lisätty manuaalisesti. Vyöhyketiedot ovat seuraavassa taulukossa:

| Name | Type | Data | Timestamp | 
| --- | --- | --- | --- |
vmware-gateway | Alias (CNAME) | vmware-dns.maanantai.intra. | static
vmware-nat-server | Alias (CNAME) | vmware-dns.maanantai.intra. | static
maanantaiad | Host (A) | 192.168.192.70 | static
vmware-dns | Host (A) | 192.168.192.2 | static
ws1maanantai | Host (A) | 192.168.192.128 | dynamic 
maanantai.intra | Host (A) | 192.168.192.70 | dynamic
maanantai.intra | Name Server (NS) | maanantaiad.maanantai.intra. | static
maanantai.intra | Start of Authority (SOA) | [28], maanantaiad.maanantai.intra., hostmaster.maanantai.intra. | static


## DHCP-palvelin
Palvelin jakaa lähiverkkoon tarvittavat IP-asetukset. Konfiguraatio on luotu IPv4-asetuksille. IPv6-asetuksia ei jaeta. Palvelin jakaa ositteita väliltä `192.168.192.128 - 192.168.192.250`.

IPv4-asetukset (Scope Options) ilmenevät seuraavasta taulukosta:

| Option | Name | Vendor | Value |
|---|---|---|---|
002 | Time Offset | Standard | 0x1c20
002 | Microsoft Release DHCP Lease On Shutdown Option | Microsoft Options | 0x1
003 | Router | Standard | 192.168.192.2
006 | DNS Servers | Standard | 192.168.192.70
015 | DNS Domain Name | Standard | maanantai.intra

Työasemat saavat asetuksensa seuraavan varaustaulukon (Reservations) mukaisesti:

|IP address | Host |
|---|---|
192.168.192.128 | ws1maanantai.maanantai.intra
