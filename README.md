# Eksamen i ETH2100 Etisk Hacking høsten 2025

> **Periode:** 30. oktober 2025 – 22. desember 2025
>
> **Eksamensform:** Mappeeksamen i tre deler (del 3: individuell hjemmeeksamen, 14 dager)
>
> **Karakter:** B

## Teknologi & Rammeverk

![Kali Linux](https://img.shields.io/badge/KALI_LINUX-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Metasploit](https://img.shields.io/badge/METASPLOIT-2596CD?style=for-the-badge&logo=metasploit&logoColor=white)
![Owasp Zap](https://img.shields.io/badge/OWASP_ZAP-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Wireshark](https://img.shields.io/badge/WIRESHARK-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

Andre verktøy og rammeverk: Nmap, Nessus, Nikto, Gobuster, sqlmap, Hashcat, John the Ripper, OWASP WSTG v4.2 og CVSS 3.1.

---

## Om prosjektet

Dette er min besvarelse i faget Etisk Hacking ved Høyskolen Kristiania. Oppgaven bestod av en praktisk øvelse, en profesjonell pentest-rapport og en hjemmeeksamen med både teori og praktiske angrep.

### Sentrale elementer i besvarelsen:

* **[Pentest-rapport](ETH2100_Eksamen_DEL2.pdf):** Whitebox-test av en fiktiv nettbutikk, med statisk kodeanalyse, proof of concept og anbefalte tiltak for hvert funn.
* **Funn:** Blant annet bakdør, utdatert kernel, SQL injection, IDOR, XSS, path traversal og svak passordhashing.
* **[Teoretisk analyse](ETH2100_Eksamen_DEL3.pdf):** Testmetodikk (OWASP WSTG og PTES), cyberspace og cybersikkerhet, trusler knyttet til kunstig intelligens og en analyse av Lazarus Group.
* **Praktiske angrep:** Metasploit, SQL injection, Shellshock, EternalBlue og analyse av nettverkstrafikk.
* **[Låsdirking](ETH2100_Eksamen_DEL1.pdf):** Praktisk øvelse i fysisk sikkerhet.

### Mine erfaringer (Tidsbruk)

Bredden i oppgaven krevde prioritering. Jeg fulgte hovedpunktene i OWASP WSTG, men rakk ikke alle. I pentesten merket jeg at jeg hadde begrenset kunnskap om C-programmering da jeg skulle anbefale tiltak mot bakdøren. EternalBlue-oppgaven krevde feilsøking: maskinen ble først sårbar etter at jeg hadde avinstallert en Windows-oppdatering.

---

## Sensors begrunnelse (forkortet)

> "Studenten har gjort mye bra, og funnet telnet bakdøren, pwnkit exploit, men det mangler også litt i bredden av sårbarheter for å kunne nå opp til en topp karakter."
>
> *Forbedringspunkter:* Rapporten manglet en sårbarhetstabell, som var et krav for bestått på arbeidskravet. I del 3 mente sensor at teorien var litt tynn, ikke fikk fullt frem den tekniske forståelsen, og at kildene i varierende grad underbygget svarene.

Foreleser i faget var Bengt R. Østby.

---

## Innhold i repoet

| Fil | Innhold |
|---|---|
| [ETH2100_Eksamen_DEL1.pdf](ETH2100_Eksamen_DEL1.pdf) | Del 1 – praktisk |
| [ETH2100_Eksamen_DEL2.pdf](ETH2100_Eksamen_DEL2.pdf) | Del 2 – pentest-rapport |
| [ETH2100_Eksamen_DEL3.pdf](ETH2100_Eksamen_DEL3.pdf) | Del 3 – hjemmeeksamen |

All testing er utført i et lukket øvingsmiljø som del av undervisning og eksamen.
