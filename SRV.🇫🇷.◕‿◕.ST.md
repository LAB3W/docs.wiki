Pour repartir sur le sujet ; l'IPv6 et les services informatique.
> To get back to the topic ; IPv6 and IT services.

J'ai une machine sur mon réseau local ; l'adresse [IPv6 GUA](https://datatracker.ietf.org/doc/html/rfc3587) (Global Unicast Address) est la suivante : 
> I have a machine on my local network ; the [IPv6 GUA](https://datatracker.ietf.org/doc/html/rfc3587) (Global Unicast Address) is as follows :

[SRV.🇫🇷.◕‿◕.ST](https://srv.xn--j77hya.xn--hwgz2tba.st/) / [infos](https://srv.xn--j77hya.xn--hwgz2tba.st/infos/) /

```
XX:1AB3::1/70
```

A Dedicated Linux Debian Proxmox Load-balancing Virtual Machine Services.

Elle se trouve dans le réseau "`XX:1800::/70`" suivant : 
> It is located in the following network "`XX:1800::/70`":

```
IPv6 GUA Network : 2a01:cb1d:6aa:b400:1800::/70
IPv6 GUA Network range : 2a01:cb1d:6aa:b400:1800:0000:0000:0000-2a01:cb1d:6aa:b400:1bff:ffff:ffff:ffff
```

En sachant que mon routeur internet personnel ; un Linux est aussi dans le même réseau "`XX00::/64`" avec l'adresse IPv6 suivante : 
> Knowing that my personal internet router ; a Linux machine, is also on the same network "`XX00::/64`" with the following IPv6 address:

```
2a01:cb1d:6aa:b400::1/64
```

Selon les Recommandations des RFC sur le sujet quels services "réseaux" et aux quels endroits installeriez-vous tel ou tel services ?
> According to the RFC Recommendations on the subject, which "network" services and in which locations would you install the services an one place, rather than another ?

[IANA](https://www.iana.org) / [IPv6 Address Space](https://www.iana.org/assignments/ipv6-address-space/ipv6-address-space.xhtml) (Last Updated 2025-10-23), [IPv6 Global Unicast Address Space](https://www.iana.org/assignments/ipv6-unicast-address-assignments/ipv6-unicast-address-assignments.xhtml) (Last Updated 2025-10-10), [Internet Protocol Version 6 (IPv6) Parameters](https://www.iana.org/assignments/ipv6-parameters/ipv6-parameters.xhtml) (Last Updated 2025-12-24), [IPv6 Multicast Address Space](-) (Last Updated 2026-04-07), [Internet Control Message Protocol version 6 (ICMPv6) Parameters](https://www.iana.org/assignments/icmpv6-parameters/icmpv6-parameters.xhtml) (Last Updated 2026-04-17), [IPv6 Neighbor Discovery Option Formats](https://www.iana.org/assignments/icmpv6-parameters/icmpv6-parameters.xhtml#icmpv6-parameters-5).

J'ai installé 3 VMs (Virtuelle Machines), un Windows Serveur 2007 (qui plante ^^) et 2 Linux pour répartir des services tels que des "serveurs d'arrière plan" de type web et autres..
> I installed 3 VMs (Virtual Machines), a Windows Server 2007 (which crashes ^^) and 2 Linux machines to distribute services such as web "backends" and others.

---

> [!NOTE]
> Pour faire simple comme question : 
>
> - Qu'utilisez-vous comme appareil réseau couramment ?
> 
> - Comment feriez-vous votre réseau et quels outils (services) utilisez-vous ou souhaiteriez-vous avoir à "porter/disponibilité" ? 
> 
> - Faites-vous çà pour votre travail, votre plaisir ou pour l'Avenir (trouver un job) ?
> 
> - Souhaiteriez-vous avoir un drone ou un Humanoïde ; avez vous déjà un robot sur votre réseau piloter par votre voix, par votre ordinateur, utilisez-vous la domotique (gestion électricité / informatique) ? Pour quelles raisons et est-ce bénéfice pour votre Vie ? 
> 
> - Allez-vous toujours au Cinéma, au Théâtre, en Vacances, faites vous des pique-niques et des promenades, emmèneriez-vous votre Humanoïde, souhaiteriez-vous qu'il conduise votre voiture, qu'il ou elle amène vos enfants à l'école ?
> 
> Je vais me lancer sur le sujet à l'écris ; vu que je ne peut pas tout faire, je vais vous l'essaie me l'expliquer, comme souvent, je partagerais ce que je peut et cherche et trouve. En demandant sur des forums spécialisés et en lisant de la documentions.
> 
> Pour vous éclaircir ; je vais détailler mon réseau, la configuration pour cette machine.

> [!NOTE]
> To put it simply :
>
> - What network devices do you commonly use ?
>
> - How would you set up your network, and what tools (services) do you use or would you like to have "proximity/disponibility" ?
> 
> - Are you doing this for work, for pleasure, or for the future (finding a job) ?
> 
> - Would you like to have a drone or a Humanoid robot? Do you already have a robot on your network that can be controlled by your voice or computer ? Do you use home automation (electricity/IT management) ? Why, and is it beneficial to your life ?
> 
> - Do you still go to the Cinemas, Theaters, or on Holidays ? Do you have picnics and go for walks ? Would you take your Humanoid robot with you ? Would you like it to drive your car or take your children to school ?
> 
> I'm going to start writing about this. Since I can't do everything myself, I'll try to explain it to you. As usual, I'll share what I can, what I research, and what I find. I'll do this by asking on specialized forums and reading documentation.
> 
> To clarify things, I'll detail my network and the configuration for this machine.

---

Je détaille bientôt ; À plus.
> I'll give you more details soon ; see you later.

Déjà, il me faut de la musique à la maison disponible rapidement.
> First, I need music at home that's readily available.

#### My ZW3B's LAB3W :-: The Web Radio

* [My ZW3B's Radio : IceCast2 / LiquidSoap](https://github.com/LAB3W/docs/wiki/My-ZW3B's-Radio)
* [🎶](https://zw3b.tv/pub/%F0%9F%93%BB.%E2%97%95%E2%80%BF%E2%97%95.st.pls) Soundtracks Electro, Deep House, Groove, SoulFull, Funky, Reggae music.

  * [https://flows.zw3b.fr/radio](https://flows.zw3b.fr/radio) → ~~[https://📻.🇨🇦.◕‿◕.st/radio](https://xn--xu8h.xn--e77hd.xn--hwgz2tba.st/radio)~~
  * [https://📻.🇫🇷.◕‿◕.st/listen](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/listen.ogg)
  * [https://📻.🇫🇷.◕‿◕.st/reggae](http://xn--xu8h.xn--j77hya.xn--hwgz2tba.st/reggae.ogg)

Pour interagir depuis mon poste Windows sur les radios "ambiante", j'utilise Winamp ou Mixxx pour activer le direct, changer la musique quand je suis là  ; mais je n'ai pas essayer sur la version LiquidSoap 2.4 de configurer les entrées et les authorizations d'utilsateurs.
> To interact from my Windows machine with "ambient" radios, I use Winamp or Mixxx to activate live, change the music when I am there ; but I have not tried on LiquidSoap version 2.4 to configure the inputs and user authorizations.

@+

Romain.

---

Date : 20/04/2026