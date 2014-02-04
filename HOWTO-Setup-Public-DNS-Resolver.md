I lied to you, this page isn't about setting up a public DNS resolver.

We really do want to build an open resolver network that offers .bit domain name resolution!  However, open resolves are the primary [force powering DDoS attacks](http://blog.cloudflare.com/deep-inside-a-dns-amplification-ddos-attack) and that makes it difficult to run an open resolver. Here is what EasyDNS [said about why they shut down their open resolvers](http://blog.easydns.org/2013/06/27/dnsresolvers-open-resolvers-will-be-shut-down/):

"...we now exist in online environment where nobody should be running open public resolvers unless they are  devoting ample resources toward making sure they aren't part of the DNS amplification problem.  The moment it interferes with our core business (like it just did) is the time to jettison it."

It is really important that we start providing .bit resolution to legacy devices.  If you have the skill set  or the money (EasyDNS quoted us $1,000/month) then please jump on IRC and the developer mailing list.

**Technical detail**

There are certain known domains that will provide a large response to a DIG request. This is where the problem with DNS amplification kicks in. These domains are used when using DNS amplification with a spoofed source address, to flood a specific target with a large amount of data. If you are responding to requests for these domains by being an open resolver then you are able to participate in these attacks.  

There's also the issue of bandwidth and server resources. It's one thing resolving the .bit namespace for a number of users, but a significantly bigger problem being their primary DNS. If a custom server were to resolve .bit domains for end users without additional software being installed, the server would also need to resolve _all_ other domains, including .bit domains.

The primary problem with trying to resolve only .bit domains using a public server is that the DNS server has to be the user's primary DNS. If a user has 8.8.8.8 set as their primary DNS and a .bit resolver as a secondary, their system will trust the "no such domain" response from the primary and not then attempt lookup from the secondary.

The user can circumvent this problem by using dnsmasq (Linux) or Acrylic DNS Proxy (Windows) to redirect .bit requests to the public server, but there's no way to do this natively on the operating system and this therefore requires a more difficult install process and a more technical user. 

It may be possible to mitigate the DNS amplification problem by only responding to DNS request over TCP, but this issue remains a problem and we would love to hear any solutions you might have.