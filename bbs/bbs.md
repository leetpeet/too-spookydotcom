---
layout: page
permalink: /bbs/bbs.html
permalink_name: bbs
title: "too-spooky bbs"

---

# too-spooky community bbs access

use the web client to connect or your preferred bbs client

on macOS i'd recommend [MuffinTerm](https://muffinterm.app/)

windows and linux users [SyncTERM](https://syncterm.bbsdev.net/) is pretty good

connect via telnet on port 8888, via ssh on 8889

<div id="fTelnetContainer" class="fTelnetContainer"></div>
<script>document.write('<script src="//embed-v2.ftelnet.ca/js/ftelnet-loader.norip.xfer.js?v=' + (new Date()).getTime() + '"><\/script>');</script>
<script>
    var Options = new fTelnetOptions();
    Options.BareLFtoCRLF = false;
    Options.BitsPerSecond = 57600;
    Options.ConnectionType = 'telnet';
    Options.Emulation = 'ansi-bbs';
    Options.Enter = '\r';
    Options.Font = 'CP437';
    Options.ForceWss = false;
    Options.Hostname = 'too-spooky.com';
    Options.LocalEcho = false;
    Options.NegotiateLocalEcho = true;
    Options.Port = 8888;
    Options.ProxyHostname = 'p-us-east.ftelnet.ca';
    Options.ProxyPort = 80;
    Options.ProxyPortSecure = 443;
    Options.ScreenColumns = 80;
    Options.ScreenRows = 25;
    Options.SendLocation = true;
    var fTelnet = new fTelnetClient('fTelnetContainer', Options);
    fTelnet.Connect();
</script>



<br>


