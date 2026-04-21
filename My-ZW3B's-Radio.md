Streaming is good for testing if the connection is stable - it sends "few" packets continuously.

So I set up a web service at home with a solid DNS configuration (TLS/SSL certificates).

An "[Icecast2](https://icecast.org/)" server to retrieve streaming feeds and broadcast them on the Internet (via the HTTP(s) protocol) - and - using the "`.liq`" language "[LiquidSoap](https://www.liquidsoap.info/)" for managing audio and video streams.

> _Icecast Server_ is a free software (under GPL license) of the type server for streaming audio and video.

> _Liquidsoap_ is a powerful tool for creating complex audio and video stream generators, generally intended for internet radio and web TV.

- My ZW3B's LAB3W : The Web Radio (at home) : [https://📻.🇫🇷.◕‿◕.st](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/) (in France, at my home).

The sound from the office is here 😉

Listen to the music (VLC, Winamp..)

- [https://📻.🇫🇷.◕‿◕.st/listen](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/listen)
- [https://📻.🇫🇷.◕‿◕.st/reggae](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/reggae)

Soundtracks Electro, Deep House, Groove, SoulFull, Funky, Reggae.

---

I made a playlist : [https://zw3b.tv/pub/📻.◕‿◕.st.pls](https://zw3b.tv/pub/%F0%9F%93%BB.%E2%97%95%E2%80%BF%E2%97%95.st.pls) of my web radios..

![Capture d'écran 2026-04-18 225329 radio.◕‿◕.st - Winamp](https://zw3b.tv/pub/screens/Capture%20d'%c3%a9cran%202026-04-18%20225329%20radio.%e2%97%95%e2%80%bf%e2%97%95.st%20-%20Winamp.png)

Launch with your favorite audio player [VLC](https://www.videolan.org), [Winamp](https://www.winamp.com) or your web browser..

---

### DNS configuration with IDNA for future services

IDNA (Internationalized Domain Names in Applications) : [https://en.wikipedia.org/wiki/Internationalized_domain_name](https://en.wikipedia.org/wiki/Internationalized_domain_name)

Here's the code to paste into the Punycoder form https://www.punycoder.com/ replace "◕‿◕.st" with your domain name to create your DNS aliases (and install the necessary services) and generate your SSL/TLS certificates :

Change your flag if you are not French or put it in the URL to try.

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

### Installation and configuration of services for the Web Radio

Install and configure "`icecast2`" and "`liquidsoap`"

🌐 [¿How to? 'Or' ¿What to do? ](https://howto.zw3b.fr/), [OS GNU/Linux](https://howto.zw3b.fr/linux/), [Servers](https://howto.zw3b.fr/linux/serveurs/), [🇫🇷 Icecast VLC Streaming audio video and LiquidSOAP Savonet](https://howto.zw3b.fr/linux/serveurs/icecast-vlc-streaming-audio-video-liquidsoap-savonet).

#### IceCast2 server

Go to http://localhost:8000 or to your server's address.

#### LiquidSoap language, shell

 * [LiquidSoap](https://www.liquidsoap.info/) / [Docs](https://www.liquidsoap.info/doc-dev/)

> [!NOTE]
> To be able to use "`jingle = single("say: My Radio !")`" in a "`.liq`" script :
> 
> - Install the **Text-to-Speech** `pico2wave` library "`libttspico-utils`".

My script program "`.liq`" reads and encodes my Reggae "mp3" files - Needs improvement 👍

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
  host = "localhost", port = 8000, password = "hackme",
  name = "ZW3B's Radio : The Web Radio - Reggae", description = "ZW3B's LAB3W : The Web Laroratory", genre = "Soundtracks Reggae", url = "https://📻.🇫🇷.◕‿◕.st",
  mount="reggae.ogg",s)

output.icecast(
  %mp3(bitrate=128),
  host = "localhost", port = 8000, password = "hackme",
  name = "ZW3B's Radio : The Web Radio - Reggae", description = "ZW3B's LAB3W : The Web Laroratory", genre = "Soundtracks Reggae", url = "https://📻.🇫🇷.◕‿◕.st",
  mount="reggae",s)

# -------------------------------------------------------------------------------------
```

Start Web Radio 👍 

```
⛔🔜 streaming@srv-fr.h1.media:~ # liquidsoap radio-reggae.liq
[...]
```

You must have your 2 points "**/reggae**" "**/reggae.ogg**" mounted on IceCast and your web radio functional.

[LiquidSoap](https://www.liquidsoap.info/) / [Docs](https://www.liquidsoap.info/doc-dev/) / [Interaction with the server](https://www.liquidsoap.info/doc-dev/server.html#interaction-with-the-server)

Pour interagir depuis mon poste Windows sur les radios "ambiante", j'utilise Winamp ou Mixxx pour activer le direct, changer la musique quand je suis là  ; mais je n'ai pas essayer sur la version LiquidSoap 2.4 de configurer les entrées et les authorizations d'utilsateurs.
> To interact from my Windows machine with "ambient" radios, I use Winamp or Mixxx to activate live, change the music when I am there; but I have not tried on LiquidSoap version 2.4 to configure the inputs and user authorizations.

CF : [🇫🇷 Icecast VLC Streaming audio video and LiquidSOAP Savonet](https://howto.zw3b.fr/linux/serveurs/icecast-vlc-streaming-audio-video-liquidsoap-savonet).

I'll let you try, like me, to create a video stream with overlays in "`.liq`" format, and/or to encode and output another type of streaming stream.

😉

---

Infos : 

![Screenshot 2026-04-19 at 03-17-03 Certificat pour radio.fr.◕‿◕.st](https://zw3b.tv/pub/screens/Screenshot%202026-04-19%20at%2003-17-03%20Certificat%20pour%20radio.fr.%e2%97%95%e2%80%bf%e2%97%95.st.png)

![Capture d'écran 2026-04-19 032732 radio.fr.◕‿◕.st](https://zw3b.tv/pub/screens/Capture%20d'%c3%a9cran%202026-04-19%20032732%20radio.fr.%e2%97%95%e2%80%bf%e2%97%95.st.png)

---

2026 © ZW3B’s LAB3W : The Web’s Laboratory ; Engineering of the Internet