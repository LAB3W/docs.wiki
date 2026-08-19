Pour repartir sur le sujet ; l'IPv6 et les services informatique.
> To get back to the topic ; IPv6 and IT services.

J'ai une boxe Internet sur mon réseau local ; l'adresse [IPv6 GUA](https://datatracker.ietf.org/doc/html/rfc3587) (Global Unicast Address) est la suivante : 
> I have an internet boxe on my local network. ; the [IPv6 GUA](https://datatracker.ietf.org/doc/html/rfc3587) (Global Unicast Address) is as follows :

BOX.🇫🇷.◕‿◕.ST

```
00ff::ffff/56
```

A Dedicated Linux Debian Proxmox Load-balancing Virtual Machine Services.

Elle se trouve dans le réseau "`ff00::/56`" suivant : 
> It is located in the following network "`ff00::/56`":

```
IPv6 GUA Network : 2a01:cb1d:6aa:ff00::/56
IPv6 GUA Network range : 2a01:cb1d:6aa:0000:0000:0000:0000:0000-2a01:cb1d:6aa:ffff:ffff:ffff:ffff:ffff
```

---

Cette boxe est la boxe du fournisseur d'accès.
> This box is the internet service provider's box.
 

- Envoie des annonces de voisinages réseaux sur tous les liens "`fe80::/64`" (les ports ethernet de la boxe Internet) appartenant au réseau interne "fe80::/10" du FAI -- avec un service RADvD pour la configuration de mon bloc `IPv6::/56` GUA.
> - Sends network neighbor advertisements on all "fe80::/64" links (the internet gateway's Ethernet ports) belonging to the ISP's internal "fe80::/10" network—using a RADvD service to configure my `IPv6::/56` GUA block.
- Configuration de réseaux IPv6::/64 ou délégation du bloc entier IPv6::/56 sur un des liens connectés à la Boxe Internet.
> - Configuration of IPv6 /64 networks or delegation of the entire IPv6 /56 block to one of the links connected to the internet gateway.

