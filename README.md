# App Relay

App Relay prenáša okná vybranej aplikácie Windows na druhý počítač. Jeden klient aplikáciu ovláda a ďalší ju môžu sledovať. Po odpojení ovládajúceho klienta prevezme ovládanie najdlhšie pripojený pozorovateľ.

**Testovacia verzia 0.1.0 pre Windows x64** obsahuje .NET 10. Živý prenos obrazu a zvuku medzi dvoma počítačmi ešte čaká na prevádzkové overenie. Pri kritických upozorneniach zachovaj pôvodný spôsob monitorovania.

## Stiahnutie

| Súbor | Určenie |
| --- | --- |
| [AppRelay.exe](https://github.com/enthilza/App-Relay/releases/latest/download/AppRelay.exe) | Server a konfigurácia na počítači, kde beží aplikácia |
| [AppRelayClient.exe](https://github.com/enthilza/App-Relay/releases/latest/download/AppRelayClient.exe) | Klient na počítači, z ktorého sa pripájaš |
| [AppRelay-0.1.0.zip](https://github.com/enthilza/App-Relay/releases/download/v0.1.0/AppRelay-0.1.0.zip) | Obe aplikácie, návod a licenčné informácie |

## Prvé spustenie

1. Na serveri spusti `AppRelay.exe`, potvrď UAC a vyber **Nainštalovať službu**. Služba AppRelay Agent beží ako LocalSystem. Inštalácia pridá pravidlo firewallu pre TCP 41588. Prístup obmedz na dôveryhodnú LAN alebo VPN.
2. V karte **Certifikát a kľúče** ulož zálohu PFX chránenú heslom mimo servera. Záloha patrí správcovi.
3. V karte **Aplikácie** vyber EXE, nastav identifikátor a používateľa relácie. Používateľ musí byť prihlásený a relácia odomknutá. V jednej relácii môže byť spustená jedna publikovaná inštancia.
4. V karte **Klienti** vytvor klienta, povoľ mu aplikácie a zadaj dostupnú adresu servera. Po uložení exportuj JSON. Pre každý počítač vytvor samostatného klienta.
5. Exportovaný JSON prenes dôvernou cestou do zapisovateľného priečinka vedľa `AppRelayClient.exe`. Spusť klienta a vyber **Otvoriť**. Zaškrtnutím jednej aplikácie nastavíš jej otvorenie pri ďalšom spustení klienta.

## Prevádzka a súkromie

- Na prvý test odporúčame Windows 11 alebo Windows Server 2022 a novší s funkčným grafickým a zvukovým zariadením. Pri teste cez RDP ponechaj reláciu pripojenú a okno vzdialenej plochy otvorené.
- Pri zapnutom zvuku a nedostupnom zachytávaní zvuku konkrétneho procesu môže server prenášať celý predvolený zvukový výstup. Môže obsahovať aj zvuk iných aplikácií. Textová schránka je spoločná pre reláciu.
- Klient pri prvom spustení chráni prístupový kľúč cez Windows DPAPI v režime LocalMachine. Používatelia daného počítača s prístupom k súboru ho môžu použiť. Nezverejňuj JSON, PFX, heslá ani prístupové kľúče.
- Službu a jej pravidlo firewallu odstrániš v konfigurácii cez **Odinštalovať**.

## Aktualizácie

Prvú verziu nainštaluj ručne. Ďalšie vydania kontroluje aplikácia pri štarte a cez tlačidlo **Aktualizácie**. Inštaláciu musíš potvrdiť.

Server používa `update.json` a `update.sig`, klient používa `update-client.json` a `update-client.sig`. Tieto súbory sťahuje aplikácia automaticky. Nekopíruj ich medzi klientské konfigurácie.

Aplikácia overuje podpis manifestu RSA-3072 a následne názov, architektúru, dĺžku, SHA-256 a verziu súboru. Samotné EXE nemajú podpis Authenticode, preto môže Windows zobraziť neznámeho vydavateľa.
