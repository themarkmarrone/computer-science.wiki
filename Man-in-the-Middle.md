# MITM (Man in the Middle) attack

## An idea
The MITM is an attack with an interceptor in between two communicating hosts.

## Types
* **Rogue Access Point**. Devices equipped with wireless cards will often try to auto-connect to the access point that is emitting the strongest signal. Attackers can set up their own wireless access point and trick nearby devices to join its domain.

* **ARP Spoofing**. See [ARP](https://github.com/themarkmarrone/computer-science/wiki/ARP.md) page.

* **mDNS Spoofing**. Multicast DNS is similar to DNS, but it’s done on a local area network (LAN) using a broadcast like ARP. This makes it a perfect target for spoofing attacks. Devices such as TVs, printers, and entertainment systems make use of this protocol since they are typically on trusted networks.

* **DNS Spoofin**g. Similar to the way ARP resolves IP addresses to MAC addresses on a LAN, DNS resolves domain names to IP addresses. When using a DNS spoofing attack, the attacker attempts to introduce corrupt DNS cache information to a host in an attempt to access another host using their domain name.

## Attack techniques
* **Sniffing**. Attackers use packet capture tools to inspect packets at a low level. Using specific wireless devices that are allowed to be put into monitoring or promiscuous mode can allow an attacker to see packets that are not intended for it to see, such as packets addressed to other hosts.

* **Packet Injection**. An attacker can also leverage their device’s monitoring mode to inject malicious packets into data communication streams. Packet injection usually involves first sniffing to determine how and when to craft and send packets.

* **Session Hijacking**. Most web applications use a login mechanism that generates a temporary session token to use for future requests to avoid requiring the user to type a password on every page. An attacker can sniff sensitive traffic to identify the session token for a user and use it to make requests as the user.

* **SSL Stripping**. The SSL Strip takes advantage of the way most users come to SSL websites. The majority of visitors connect to a website’s page that redirects through a 302 redirect, or they arrive on an SSL page via a link from a non-SSL site. If the victim wants, for instance, to buy a product and types the URL [www.buyme.com](http://www.buyme.com/) in the address bar, the browser connects to the attacker's machine and waits for a response from the server. In an SSL Strip, the attacker, in turn, forwards the victim’s request to the online shop’s server and receives the secure HTTPS payment page. For example https://www.buyme.com/. At this point, the attacker has complete control over the secure payment page. He downgrades it from HTTPS to HTTP and sends it back to the victim’s browser. The browser is now redirected to http://www.buyme.com/. From now onward, all the victim’s data will be transferred in plain text format, and the attacker will be able to intercept it.

## How to prevent
* **Strong WEP/WAP Encryption on Access Points**. The stronger the encryption implementation, the safer.

* **Strong Router Login Credentials**. It’s essential to make sure your default router login is changed.

* **Virtual Private Network**. Even if an attacker happens to get on a network that is shared, he will not be able to decipher the traffic in the VPN.

* **Force HTTPS**. Websites should only use HTTPS and not provide HTTP alternatives. Users can install browser plugins to enforce always using HTTPS on requests.

* **Public Key Pair Based Authentication**. Man-in-the-middle attacks typically involve spoofing something or another. Public key pair based authentication like RSA can be used in various layers of the stack to help ensure whether the things you are communicating with are actually the things you want to be communicating with.




























