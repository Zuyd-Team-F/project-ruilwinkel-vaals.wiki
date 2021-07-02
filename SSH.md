SSH wordt gebruikt om direct de filestructuur van de productie VM in te kunnen zien. Voor veiligheidsredenen kan alleen een SSH verbinding gemaakt worden via een VPN verbinding. Dit is gedaan om de productie VM af te schermen van vreemden. 

Het gebruik van SSH is simpel. Echter, kan het zijn dat jouw windows PC niet automatisch de feature aan heeft staan. Dit kan gemakkelijk getest worden door CMD te openen en het commando 'ssh' in te voeren:

![cmd-ssh](https://github.com/Zuyd-Team-F/project-ruilwinkel-vaals/blob/development/wiki-files/cmd-ssh.PNG)

Als het bruikbaar is, zie je het berricht in de bovenstaande image. Wanneer dit niet het geval is, raad ik aan om deze [guide](https://www.howtogeek.com/336775/how-to-enable-and-use-windows-10s-built-in-ssh-commands/) voor windows 10 gebruikers te volgen.

> Linux gebruikers hebben altijd ssh tot beschikking in de terminal

Wanneer je zeker weet dat je SSH kan gebruiken en verbonden bent d.m.v. de VPN, is het tijd voor de volgende stap. Voor een SSH verbinding is net zoals bij de VPN een configuratie bestand nodig. Daarnaast wordt bij het gebruik van SSH ook een speciale key vereist. Deze key is in principe je 'wachtwoord' voor de verbinding. In de [secured files](https://github.com/Zuyd-Team-F/secured-files/releases) staat een folder, genaamd '*.ssh*'. Deze folder bevat de bestanden om de SSH verbinding mogelijk te maken.

Navigeer naar de root van jouw gebruiker in de file explorer. Als het goed is, zou hierin ook een map moeten staan genaamd '*.ssh*'. Waneer dit niet zo is, moet je het handmatig aanmaken. Sleep vervolgens alle file contents van de .ssh folder van de secured files in de .ssh folder van de gebruiker.

![user-root](https://github.com/Zuyd-Team-F/project-ruilwinkel-vaals/blob/development/wiki-files/user-root.png)

Vervolgens kun je nu via CMD (VSCode heeft hier overigens ook een [plugin](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) voor ) verbinding via SSH maken d.m.v. het volgende commando:

```console
ssh productievm
```

Wanneer geslaagd, log je in als 'zuydguest' gebruiker op de productie VM in een gesloten omgeving van het project.

> Er bestaat ook super user voor algemeen beheer van de VM. Deze kan echter niet gebruikt worden via de VPN verbinding en staat alleen opengesteld voor specifieke IP's.