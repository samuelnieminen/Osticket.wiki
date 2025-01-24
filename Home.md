# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallintaan tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

# Hyper-V virtuaalikone

Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**-virtuaalikoneeseen. Hyper-V-koneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
RAM | 4 GB
CPU / ydin | 3 kpl
Levytila | 20 GB
Verkkoliitäntä | NatSwitch
Secure Boot | Microsoft UEFI Certificate Authority
Kiintolevy | helpdesk.vhdx
DVD-asema | `M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso`

![image](https://github.com/user-attachments/assets/977cfc9c-6970-4f15-a263-abc484c09a14)


Nimetään virtuaalikone (1)
Valitaan tallennushakemisto (2)
Ja painetaan next (3)

![image](https://github.com/user-attachments/assets/85b03628-e5af-4652-95d4-b2c71da75047)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneiksi (Generation 2)

![image](https://github.com/user-attachments/assets/6cc3e078-b876-44c5-997f-2b2d31106c40)


Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaaminen muistin kasvatus.
Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.

![image](https://github.com/user-attachments/assets/90a58b4c-94da-4684-8f23-3f21573c0d02)


Valitaan tarkoitukseen soveltuva virtuaalikytkin. `Bridged`-verkko mahdollistaa virtuaalkoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneelle on silloin annettava oikeassa verkossa toimivat IP-asetukset. `NatSwitch` mahdollistaa sen, että virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi Internetiin, sen IP-osoitteen tilalle annetaan oikean koneen IP-osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä Internetiin.

![image](https://github.com/user-attachments/assets/593f6ad5-171d-49bb-b0af-310a2e7fc1ca)


Virtuaalikoneelle määritellään kiintolevy, joka voidaan luoda samalla kuin virtuaalikone (1)
tai virtuaalikone voi käyttää aiemmin luotua levyä (2)
tai se voidaan luoda myöhemmin (3).

:warning: Oletuksena kiintolevyn koko on 127 GB, levyn koko OSTicketin levylle voi olla esim 20GB.

![image](https://github.com/user-attachments/assets/ea95cd87-2b2d-4014-a586-0c70b914bd93)


Lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmän asennusmedia löytyy. Usein on järkevää valita myöhemmin tapahtuva asennus (1).
Asennuksen voi tehdä myös oikealta DVD-asemalta ISO-tiedostosta (2).
Levykkeeltä (3).
Tai verkon asennuspalvelimelta (4).

```
Name: helpdesk
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\helpdesk\helpdesk\Virtual Hard Disks\helpdesk.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed at a later time
```

## Asetusten korjaaminen

![image](https://github.com/user-attachments/assets/a4269563-6cdf-4aaf-909f-15dc50199ad0)


> :warning: DVD-asema ei toimi, jos asennusmedia lisätään jälkikäteen. Valitse siis asennusmedian sijainti luontivaiheessa. DVD-aseman toimimattomuus johtuu siitä, että käynnistysjärjestys asettaa verkkokäynnistyksen (PXE - Preboot Execution Environment) ensimmäiseksi laitteeksi, josta käyttöjärjestelmää etsitään. Sille ei ole määritelty aikakatkaisua (timeout), joten virtuaalikoneen käynnistyminen jumittuu tähän vaiheeseen. `Firmware`-kuvakkeen avulla voi avata ikkunan, jossa DVD-asema saadaan siirrettyä ennen verkkokorttia, jolloin käynnistys onnistuu.


![image](https://github.com/user-attachments/assets/649e7388-a0f3-4a34-9e7b-004ca9425ec2)


Valitse Firmware (1). DVD-asema (2) ja siirrä se verkkokortin yläpuolelle (3).