Le streaming c'est bien pour tester si la connexion est stable - çà envoi "peu" de paquets et en continu.

J'ai donc mis en place un web Service chez moi avec une configuration DNS qui se tient (Certificats TLS/SSL).

Un serveur "[Icecast2](https://icecast.org/)" pour récupérer des flux streaming et les diffuser sur Internet (par le(s) protocole HTTP(s)) - et - en utilisant le langage.liq "[LiquidSoap](https://www.liquidsoap.info/)" pour la gestion des flux audio et video.

> _Icecast Server_ est un logiciel libre (sous licence GPL) de type serveur de diffusion de flux (streaming), audio et vidéo.

> _Liquidsoap_ est un outil puissant permettant de créer des générateurs de flux audio et vidéo complexes, généralement destinés aux radios internet et aux webtv.

- My ZW3B's LAB3W : The Web Radio (at home) : [https://📻.🇫🇷.◕‿◕.st](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/) (en France chez moi).

Le son du bureau est ici 😉

Écouter la musique (VLC, Winamp..)

- [https://📻.🇫🇷.◕‿◕.st/listen](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/listen)
- [https://📻.🇫🇷.◕‿◕.st/reggae](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/reggae)

Soundtracks Electro, Deep House, Groove, SoulFull, Funky, Reggae

---

J'ai fais une playlist : [https://zw3b.tv/pub/📻.◕‿◕.st.pls](https://zw3b.tv/pub/%F0%9F%93%BB.%E2%97%95%E2%80%BF%E2%97%95.st.pls) de mes web radios..

![Capture d'écran 2026-04-18 225329 radio.◕‿◕.st - Winamp](https://zw3b.tv/pub/screens/Capture%20d'%c3%a9cran%202026-04-18%20225329%20radio.%e2%97%95%e2%80%bf%e2%97%95.st%20-%20Winamp.png)

À lancer avec votre player audio préféré [VLC](https://www.videolan.org), [Winamp](https://www.winamp.com) ou votre naviguateur Web..

---

### Configuration DNS avec IDNA pour les futurs services

IDNA (Internationalized Domain Names in Applications) : [https://en.wikipedia.org/wiki/Internationalized_domain_name](https://en.wikipedia.org/wiki/Internationalized_domain_name)

Je vous colle le code à coller dans le formulaire Punycoder : https://www.punycoder.com/ en changeant "◕‿◕.st" par votre nom de domaine pour faire vos alias DNS (et installer les services qui vont bien) et pouvoir faire vos Certificats SSL/TLS :

Changes ton drapeau si tu n'es pas français ou met le dans l'URL pour essayer.

Full Emoji List and more : https://unicode.org/emoji/charts/full-emoji-list.html

```bash
; SSL Certificat 1
fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
🇫🇷.◕‿◕.st ; (alias AAAA x A for identificate IPs)
*.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
*.🇫🇷.◕‿◕.st ; (alias AAAA x A for identificate IPs)

; SSL Certificat 2
radio.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
📻.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
radio.🇫🇷.◕‿◕.st ; (alias AAAA x A for identificate IPs)
📻.🇫🇷.◕‿◕.st ; (alias AAAA x A / reverse PTR IP6.ARPA for identificate Container/Docker)

; SSL Certificat 3
tv.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
📺.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
tv.🇫🇷.◕‿◕.st ; (alias AAAA x A for identificate IPs)
📺.🇫🇷.◕‿◕.st ; (alias AAAA x A / reverse PTR IP6.ARPA for identificate Container/Docker)

; SSL Certificat 4
clap.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
🎬.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
clap.🇫🇷.◕‿◕.st ; (alias AAAA x A for identificate IPs)
🎬.🇫🇷.◕‿◕.st ; (alias AAAA x A / reverse PTR IP6.ARPA for identificate Container/Docker)

; SSL Certificat 5 or SSL Certificat 1
media.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
media.🇫🇷.◕‿◕.st ; (alias AAAA x A for identificate IPs)
💿.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
💿.🇫🇷.◕‿◕.st ; (alias AAAA x A for identificate IPs)
📀.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
📀.🇫🇷.◕‿◕.st ; (alias AAAA x A for identificate IPs)
💽.fr.◕‿◕.st ; (alias AAAA x A for identificate IPs)
💽.🇫🇷.◕‿◕.st ; (alias AAAA x A / reverse PTR IP6.ARPA for identificate Container/Docker)
```

### Installation et configuration des services pour la Web Radio

Installer et configurer "icecast2" et "liquidsoap"

#### IceCast2

Rendez-vous à l'adresse http://localhost:8000 ou sur l'adresse de votre serveur.

#### LiquidSoap

 * Liquidsoap / [Docs](https://www.liquidsoap.info/doc-dev/)

> [!NOTE]
> Pour pouvoir utiliser "`jingle = single("say: My Radio !")`" dans un script "`.liq`"
> 
> - Installer la librairie **Text-to-Speech** `pico2wave` "`libttspico-utils`".

Mon script program "`.liq`" qui lit mes fichiers "mp3" de Reggae et qui les encodent - À améliorer 👍 

```bash
⛔🔜 root@srv-fr.h1.media:~ # su - streaming

⛔🔜 streaming@srv-fr.h1.media:~ # liquidsoap --version
Liquidsoap 2.4.2+dev
Copyright (c) 2003-2026 Savonet team
Liquidsoap is open-source software, released under GNU General Public License.
See <http://liquidsoap.info> for more information.

⛔🔜 streaming@srv-fr.h1.media:~ # cat radio-reggae.liq
#!/usr/bin/liquidsoap

set("log.file",false)
set("log.stdout",true)
set("log.level",3)

set("log.file.path","/var/log/liquidsoap/liquidsoap.log")

set("send_icy_metadata", true)
#set("harbor.icy",true)

#%include "library.liq"

# ----- Functions --------------------------------------------------------------------------------

# This function turns a fallible
# source into an infallible source
# by playing a static single when
# the original song is not available
def my_safe(s) =
  # We assume that festival is installed and
  # functional in liquidsoap
  security = single("say:Hello, this is radio FOO! We are currently having some technical difficulties but we'll be back soon so stay tuned!")

  # We return a fallback where the original
  # source has priority over the security
  # single. We set track_sensitive to false
  # to return immediately to the original source
  # when it becomes available again.
  fallback(track_sensitive=false,[s,security])
end

# This function is called when
# a new metadata block is passed in
# the stream.
def apply_metadata(m) =
  title = m["title"]
  artist = m["artist"]
  print("Now playing: #{title} by #{artist}")
end

# Our custom request function
def get_request() =
  # Get the URI
  uri = list.hd(default="",get_process_lines("cat /tmp/request"))
  # Create a request
  [request.create(uri)]
end

# This function updates the title metadata with
# the content of "/tmp/metadata"
def update_title(m) =
  # The title metadata
  title = m["title"]
  # Our addition
   content = list.hd(get_process_lines("cat /home/streaming/metadata.reggae.title"))
  # If title is empty
  if title == "" then
    [("title", content)]
  # Otherwise
  else
    [("title","#{title} on #{content}")]
  end
end

# This function takes a metadata,
# check if it is of type "file"
# and add the replay_gain metadata in
# this case
def add_replaygain(m) =
  # Get the type
  type = m["type"]
  # The replaygain script is located there
  script = "#{configure.libdir}/extract-replaygain"
  # The filename is contained in this value
  filename = m["filename"]

  # If type = "song", proceed:
  if type == "song" then
    info = list.hd(get_process_lines("#{script} #{filename}"))
    [("replay_gain",info)]
  # Otherwise add nothing
  else
    []
  end
end

# ----- Script --------------------------------------------------------------------------------

security = single("say:Hello, this is radio FOO! We are currently having some technical difficulties but we'll be back soon so stay tuned!")

jingle_radio = amplify(1.0, single("say: The Web Radio!"))

src_reggae = mksafe(playlist("/var/pro/share/music/reggae/"))

list = src_reggae 

src = normalize(list)

#-----------------------------------

src = rotate(weights=[3,1], [src, jingle_radio])
#src = request.dynamic.list(id="s",get_request)

#-----------------------------------

s = fallback([request.queue(), src])

s = fallback(track_sensitive=true, [s, security])

s = amplify(override="replay_gain",1., s)

s = map_metadata(update_title, s)

s = normalize(s)

#-----------------------------------

timed_hours = switch (
#track_sensitive = true,
[
#  ({  00h59m55s }, amplify(5., override="replay_gain", single("say: une heure!")) ),
#  ({  01h59m55s }, amplify(5., override="replay_gain", single("say: deux heure!")) ),
#  ({  02h59m55s }, amplify(5., override="replay_gain", single("say: trois heure!")) ),
  ({  03h59m55s }, amplify(5., override="replay_gain", single("say: quatre heure! on the web radio !")) ),
#  ({  04h59m55s }, amplify(5., override="replay_gain", single("say: cinq heure!")) ),
#  ({  05h59m55s }, amplify(5., override="replay_gain", single("say: six heure!")) ),
#  ({  06h59m55s }, amplify(5., override="replay_gain", single("say: sept heure!")) ),
  ({  07h59m55s }, amplify(5., override="replay_gain", single("say: huigt heure! on the web radio !")) ),
#  ({  08h59m55s }, amplify(5., override="replay_gain", single("say: neuf heure!")) ),
#  ({  09h59m55s }, amplify(5., override="replay_gain", single("say: dix heure!")) ),
#  ({  10h59m55s }, amplify(5., override="replay_gain", single("say: onze heure!")) ),
  ({  11h59m55s }, amplify(5., override="replay_gain", single("say: midi! on the web radio !")) ),
#  ({  12h59m55s }, amplify(5., override="replay_gain", single("say: treize heure!")) ),
#  ({  13h59m55s }, amplify(5., override="replay_gain", single("say: quatorze heure!")) ),
#  ({  14h59m55s }, amplify(5., override="replay_gain", single("say: quinze heure!")) ),
  ({  15h59m55s }, amplify(5., override="replay_gain", single("say: quatre heure! on the web radio !")) ),
#  ({  16h59m55s }, amplify(5., override="replay_gain", single("say: dix sept heure!")) ),
#  ({  17h59m55s }, amplify(5., override="replay_gain", single("say: dix huigt heure!")) ),
#  ({  18h59m55s }, amplify(5., override="replay_gain", single("say: dix neuf heure!")) ),
  ({  19h59m55s }, amplify(5., override="replay_gain", single("say: vingt heure! on the web radio !")) ),
#  ({  20h59m55s }, amplify(5., override="replay_gain", single("say: vingt et une heure!")) ),
#  ({  21h59m55s }, amplify(5., override="replay_gain", single("say: vingt deux heure!")) ),
#  ({  22h59m55s }, amplify(5., override="replay_gain", single("say: vingt trois heure!")) ),
  ({  23h59m55s }, amplify(5., override="replay_gain", single("say: minuit! sur the web radio !")) )
])

s = add([s, timed_hours])

#-----------------------------------

s = my_safe(s)

s = skip_blank(max_blank=3.,s)
#s = skip_blank(id="blanc", threshold=-35., max_blank=5., min_noise=0., track_sensitive=true, s)

# ----- outputs(s) --------------------------------------------------------------------------------

output.icecast(
  %vorbis,
  host = "media.xn--j77hya.xn--hwgz2tba.st", port = 8000, password = "hackme",
  name = "ZW3B's Radio : The Web Radio - Reggae", description = "ZW3B's LAB3W : The Web Laroratory", genre = "Soundtracks Reggae", url = "https://📻.🇫🇷.◕‿◕.st",
  mount="reggae.ogg",s)

output.icecast(
  %mp3(bitrate=128),
  host = "media.xn--j77hya.xn--hwgz2tba.st", port = 8000, password = "hackme",
  name = "ZW3B's Radio : The Web Radio - Reggae", description = "ZW3B's LAB3W : The Web Laroratory", genre = "Soundtracks Reggae", url = "https://📻.🇫🇷.◕‿◕.st",
  mount="reggae",s)

# -------------------------------------------------------------------------------------
```

Start Web Radio 👍 

```
⛔🔜 streaming@srv-fr.h1.media:~ # liquidsoap radio-reggae.liq
[...]
```

Vous devez avoir vos 2 points "**/reggae**" "**/reggae.ogg**" montés sur IceCast et votre web radio fonctionnelle.

😉

---

Infos : 

![Screenshot 2026-04-19 at 03-17-03 Certificat pour radio.fr.◕‿◕.st](https://zw3b.tv/pub/screens/Screenshot%202026-04-19%20at%2003-17-03%20Certificat%20pour%20radio.fr.%e2%97%95%e2%80%bf%e2%97%95.st.png)

![Capture d'écran 2026-04-19 032732 radio.fr.◕‿◕.st](https://zw3b.tv/pub/screens/Capture%20d'%c3%a9cran%202026-04-19%20032732%20radio.fr.%e2%97%95%e2%80%bf%e2%97%95.st.png)