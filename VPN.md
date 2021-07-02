Om te verbinden is een VPN verbinding met de productie VM (Virtuele Machine) nodig. Hiervoor is een VPN server op de productie VM opgezet. Dit maakt gebruik van OpenVPN.

Voor de verbinding is het benodigd om de OpenVPN Connect client te installeren op jouw host PC. De download - voor een windows omgeving - kan verkregen worden via deze [link](https://openvpn.net/client-connect-vpn-for-windows/). Middels deze applicatie kun je vervolgens een configuratie inladen waarmee je verbinding kan maken met de productie VM. In de files van de [secured files](https://github.com/Zuyd-Team-F/secured-files/releases) repo, staat een map genaamd '*ovpn*'. Hierin bevindt zich de VPN configuratie file waarmee verbinding gemaakt kan worden met productie. Deze file heeft de benaming '*zuydvpn.ovpn*'.

Het importeren van dit configuratie bestand is simpel. Als OpenVPN Connect correct geinstalleerd staat op jouw pc kun je het configuratie bestand gewoon openen, waarmee het volgende getoond wordt:

![ovpn-config](https://github.com/Zuyd-Team-F/project-ruilwinkel-vaals/blob/development/wiki-files/ovpn-config.PNG)

Druk op 'OK', geef een naam aan de verbinding en de configuratie zal onder een profiel opgeslagen worden in de client. Door middel van de toggle kun je nu verbinding maken met de productie omgeving! Het virtuele netwerk infrastructuur is opgesteld als volgt:

* Productie VM IP: &nbsp;&nbsp; 10.8.0.1
* Host PC IP: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 10.8.0.(2+)

> Het Host IP zal afhankelijk van hoeveel gebruikers verbonden zijn met de VPN




