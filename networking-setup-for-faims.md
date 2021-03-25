# Networking setup for FAIMS

**TL;DR: need to work out how far we can push phones, otherwise require
MacOS and Linux/Unix laptops.**

In order to communicate (and hence sync) between devices, we need some
kind of network infrastructure in the field (where it is assumed there
is no phone network). The options that seem to be available (based on
the client hardware being phones, tablets and laptops) are running some
kind of WiFi network, or using Bluetooth. Bluetooth is problematic for
three reasons:

1.  Not every laptop has bluetooth, and attempting to get a web browser
    to control bluetooth would likely eat up a large amount of time.

2.  Pairing between phones would likely require additional apps to be
    installed, and would require users to set up a pair between
    **every** device.

3.  The bandwidth of bluetooth is quite low (optimal rates appear to be
    quoted around a few Mb/s)

hence WiFi seems like a logical choice.

For the WiFi setup, for something reliable, we likely need some device
to provide a "real" network i.e. something on the network is providing
IP addresses, and ideally some level of DNS (multicast DNS should be
fine). If we **don't** have a "real" network, then:

-   we're likely using
    [Link-Local Addresses](https://en.wikipedia.org/wiki/Link-local_address),
    which are not reliable to the same level as a system providing DHCP/etc.

-   we may also be using
    [IEEE 802.11](https://en.wikipedia.org/wiki/IEEE_802.11) Ad Hoc (rather
    Infrastructure) mode, which is also less robust, especially with many
    clients (it's worth noting that even with a system running Linux, if the
    hardware (e.g. in a laptop) does not support running in Infrastructure mode,
    creating a "real" network is still non-trivial).

While not requiring a "real" network would be ideal (and we should try
to flag and document where we are assuming a "real" network), it is
likely that the usability and reliability of the system would be
sufficiently bad that the best thing to do would be to set one up.

Providing a "real" network
============================

There are three possible ways of providing a "real" network, each with
their own issues:

-   Dedicated hardware (e.g. raspberry pi)

-   Laptop

-   Phone/tablet

Using a laptop
--------------

We can bin laptops into three groups: those running Windows, MacOS and
Unix (with the Unix group covering Linux, the BSDs and other open source
and/or hobbiest groups).

Windows is the most problematic: first, if it is a university/employer
provided machine, then it likely has been locked down, preventing the
installation of software (and given Windows effectively lacks a DCHP
server, users need to download software to get one running), and
possibly even restricting how much the networking can be configured;
second, hardware is significantly more variable than MacOS, and hence a
higher likelihood that the laptop can only run an Ad Hoc network;
finally, users are mostly likely to lack technical knowledge to debug
any issues with either the DHCP server or WiFi related issues.

MacOS comes with a DCHP server, and the consistency of hardware makes it
possible to flag a list of "known broken" system where the hardware
fails to provide a "real" network. The issues around user knowledge of
networking still apply, and university/employer provided machines being
locked down still have the potential to cause problems.

Unix users likely have some networking knowledge, and given a Unix
machine is the least likely to be locked down (and the fact that many
routers run linux), means having a Unix laptop as the central device
instead becomes an issue around the number of users who run such
systems.

Using a phone/tablet
--------------------

Phones/tablets could be used as the central device via the "hotspot"
functionality. We would need to test devices (range, battery usage,
reliability) and give users guidance, but it's plausible that a phone
could be a reasonable option.

On James' current phone (Samsung J5), the WiFi hotspot seems to be
running dnsmasq 2.51 (or at least that's what nmap said it was...),
which is quite old. There are posts online about messing with this
instance of dnsmasq, however this doesn't seem to be a wise path to
take.

On Brent's iPhone, the WiFi hotspot allocated my laptop 172.20.10.12,
not sure what DHCP/DNS system it is running though.

Using dedicated hardware
------------------------

This is naturally the most reliable option (e.g. providing a image to
copy to an SD card with networking, plus we can add extra features),
however there's the additional cost involved, which apparently has been
an issue with earlier versions of FAIMS. Finding out as much detail
about those issues as possible would be ideal.
