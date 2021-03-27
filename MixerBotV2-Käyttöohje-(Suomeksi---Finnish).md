      
MixerBotV2 toimii Dockerilla parhaiten.  Alla on ohjeistus MixerBotV2:n konfigurointiin.    
    
1. Lataa koodit joko .zip tiedostona tai git:illä:    
```
git clone https://github.com/Mixerboy24Tech/MixerbotV2.git
```      
     
2. Määritä "settings.js" tiedostoon Discord Botin avain. ([https://discord.com/developers/applications](https://discord.com/developers/applications)
     
3. Määritä "jäsenet.js" tiedostoon seuraavat:    
```js
    const channelId = 'ÄÄNIKANAVAN TUNNISTE' // Muista asettaa kanava siten ettei sinne voi yhdistää mutta, sen voi nähdä.       
```     
```js
    const guild = client.guilds.cache.get('DISCORD PALVELIMEN ID')
````    

4. Asenna Docker    
   Linux: 
```
4.1 sudo apt-get update

4.2 sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

4.3  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

4.4 echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

4.5 sudo apt-get update

4.6 sudo apt-get install docker-ce docker-ce-cli containerd.io

```   

  Windows: [Lataa Docker Hub](https://hub.docker.com/editions/community/docker-ce-desktop-windows/)

5. Dockerin asennuksen jälkeen mene MixerBotV2 hakemistoon. Suorita seuraava    
```
docker build -t <botinnimi> .
```    

6. Buildin jälkeen botti on valmis. Käynnistä se    
```
docker run -d <botinnimi>
```    
   
   
Jos on jotain kysyttävää tms tee issue tai laita Discordissa YV:tä (Mixerboy24#0024) tai liity [Miksaaja Cityyn](https://discord.mixerboy24.fi) 


