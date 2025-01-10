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

