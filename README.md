# App Relay

App Relay prenáša okná vybranej aplikácie Windows alebo celý hlavný monitor na druhý počítač. Jeden klient aplikáciu ovláda a ďalší ju môžu sledovať. Po odpojení ovládajúceho klienta prevezme ovládanie najdlhšie pripojený pozorovateľ.

**Testovacia verzia 0.2.4 pre Windows x64** obsahuje .NET 10. Pri kritických upozorneniach zachovaj pôvodný spôsob monitorovania. Prenos alarmov ešte vyžaduje prevádzkové overenie.

## Inštalácia a prechod na 0.2.4

Ak už máš staršiu verziu, ukonči prácu vo vzdialenej aplikácii a ulož údaje. V správe servera vyber **Aktualizácie** a potvrď inštaláciu. Počkaj na reštart služby. V klientovi tiež vyber **Aktualizácie** a potvrď inštaláciu. Server sa aktualizuje v Program Files. Pri ďalšom spustení správy použi nainštalovaný súbor `%ProgramFiles%\AppRelay\AppRelay.exe`. Aktualizácia môže dočasne prerušiť spojenie.

Pri prvej inštalácii stiahni [server](https://github.com/enthilza/App-Relay/releases/latest/download/AppRelay.exe), [klienta](https://github.com/enthilza/App-Relay/releases/latest/download/AppRelayClient.exe) alebo [celý balík ZIP](https://github.com/enthilza/App-Relay/releases/download/v0.2.4/AppRelay-0.2.4.zip).

## Prvé spustenie

1. Na serveri spusti `AppRelay.exe`, potvrď UAC a vyber **Nainštalovať službu**. Služba AppRelay Agent beží ako LocalSystem. Inštalácia pridá pravidlo firewallu pre TCP 41588. Prístup obmedz na dôveryhodnú LAN alebo VPN.
2. V karte **Certifikát a kľúče** ulož zálohu PFX chránenú heslom mimo servera. Záloha patrí správcovi.
3. V karte **Aplikácie** vyber EXE, nastav identifikátor a používateľa relácie. Použi celý názov účtu v tvare `POČÍTAČ\meno` alebo `DOMÉNA\meno`. Používateľ musí byť prihlásený a relácia odomknutá. Jeden klient môže v jednej relácii ovládať viacero povolených aplikácií.
4. V karte **Klienti** vytvor klienta, povoľ mu aplikácie a zadaj dostupnú adresu servera. Po uložení exportuj JSON. Pre každý počítač vytvor samostatného klienta.
5. Exportovaný JSON prenes dôvernou cestou do zapisovateľného priečinka vedľa `AppRelayClient.exe`. Spusť klienta a vyber **Otvoriť**. Zaškrtnutím jednej aplikácie nastavíš jej otvorenie pri ďalšom spustení klienta.

## Computer – celá pracovná plocha

1. Na serveri vyber **Aplikácie → Nová položka → Computer · celá pracovná plocha**. Ponechaj názov Computer a nastav používateľa prihlásenej relácie, napríklad `DOMENA\meno`. Hviezdička `*` povoľuje ľubovoľného aktívneho používateľa a uprednostní konzolu. Na zdieľanom serveri odporúčame konkrétne konto. Ulož položku. **Otestovať** len overí dostupnosť relácie.
2. V karte **Klienti** povoľ Computer iba dôveryhodnému klientovi, potvrď oprávnenie a ulož zmenu. Tento klient uvidí aj ostatné otvorené aplikácie a bude môcť používať textovú schránku. Pri zapnutom zvuku počuje celý predvolený zvukový výstup relácie.
3. Na klientovi vyber **Obnoviť zoznam → Computer → Otvoriť**. Existujúci klient s platným kľúčom nepotrebuje nový JSON. Používateľa Windows určuje server.

Po prijatí prvého úplného obrazu prevezme ovládanie klient Computer. Klienti bežnej aplikácie (napríklad Winmag) môžu ďalej sledovať jej okná a počúvať zvuk. Ovládanie má vždy len jeden klient. Po odpojení posledného klienta Computer sa ovládanie vráti klientovi aplikácie. Miestny používateľ môže presunúť oznam potiahnutím za text alebo vybrať **Ukončiť zdieľanie**. Otvorené programy zostanú spustené.

Prenáša sa len hlavný monitor aktívnej odomknutej relácie vrátane panela úloh. Computer neprihlasuje používateľa a neumožňuje ovládať uzamknutú obrazovku ani zabezpečenú plochu UAC.

## Ako pridať aplikáciu existujúcemu klientovi

Na serveri ulož povolenú aplikáciu. V karte **Klienti** vyber klienta podľa ID, zaškrtni aplikáciu v zozname **Povolené aplikácie** a zvoľ **Uložiť**. Na klientovi vyber **Obnoviť zoznam**. Kľúč aj JSON zostávajú v platnosti. Zoznam obnoví aj dvojklik na ikonu AppRelay pri hodinách.

## Viac otvorených aplikácií

Zoznam aplikácií zostane po otvorení vzdialeného okna naďalej otvorený. Nájdeš ho aj na paneli úloh. Vyber ďalšiu povolenú aplikáciu a klikni na **Otvoriť**. Obe okná môžu zostať otvorené. Pri prepnutí klikni do okna aplikácie, v ktorej chceš písať. Automaticky sa pri štarte naďalej otvorí len jedna zvolená aplikácia.

V jednej relácii ovláda bežné aplikácie jeden klient podľa ID a adresy pripojenia. Ďalší klienti môžu sledovať svoje povolené zdieľané aplikácie. Po odpojení ovládajúceho klienta zo všetkých bežných aplikácií prevezme ovládanie najdlhšie pripojený pozorovateľ v rozsahu svojich pripojení. Computer dočasne preberie ovládanie celej relácie.

## Prevádzka a súkromie

- Na prvý test odporúčame Windows 11 alebo Windows Server 2022 a novší s funkčným grafickým a zvukovým zariadením. Pri teste cez RDP ponechaj reláciu pripojenú a okno vzdialenej plochy otvorené.
- Pri zapnutom zvuku a nedostupnom zachytávaní zvuku konkrétneho procesu môže server prenášať celý predvolený zvukový výstup. Môže obsahovať aj zvuk iných aplikácií. Textová schránka je spoločná pre reláciu.
- Klient pri prvom spustení chráni prístupový kľúč cez Windows DPAPI v režime LocalMachine. Používatelia daného počítača s prístupom k súboru ho môžu použiť. Nezverejňuj JSON, PFX, heslá ani prístupové kľúče.
- Službu a jej pravidlo firewallu odstrániš v konfigurácii cez **Odinštalovať**.

## Aktualizácie

Prvú verziu nainštaluj ručne. Ďalšie vydania kontroluje aplikácia pri štarte a cez tlačidlo **Aktualizácie**. Inštaláciu musíš potvrdiť.

Server používa `update.json` a `update.sig`, klient používa `update-client.json` a `update-client.sig`. Tieto súbory sťahuje aplikácia automaticky. Nekopíruj ich medzi klientské konfigurácie.

Aplikácia overuje podpis manifestu RSA-3072 a následne názov, architektúru, dĺžku, SHA-256 a verziu súboru. Samotné EXE nemajú podpis Authenticode, preto môže Windows zobraziť neznámeho vydavateľa.

