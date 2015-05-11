<section>
<div class="section-divider layoutSingleColumn">

<hr class="section-divider" />

</div>
<div class="section-content">
<div class="section-inner layoutSingleColumn" style="text-align: left;">
<h4 class="graf--h4">What is xway</h4>
<p class="graf--p">xway is a new kind of router where you can install apps. It is open and built entirely using web technologies and powered by Raspberry Pi. You can make apps and test them on your local machine, fast and cheap, and then deploy them to our marketplace.</p>

<h4 class="graf--h4">What is xway os?</h4>
<p class="graf--p">xway os is a ripped <a class="markup--anchor markup--p-anchor" href="http://www.raspbian.org/" data-href="http://www.raspbian.org/">raspbian</a> distribution with a user-friendly dashboard that you can use to install, buy (in development) and manage applications.</p>

<h3 class="graf--h3">How do I make my own xway from a Raspberry Pi?</h3>
<p class="graf--p">The very basic setup is just a single Raspberry Pi, but to enjoy most of the beta version's features you may need all these…</p>

<h4 class="graf--h4">Ingredients:</h4>
<figure class="graf--figure postField--insetLeftImage">
<div class="aspectRatioPlaceholder is-locked">
<div class="aspect-ratio-fill"></div>
<img class="graf-image" src="https://d262ilb51hltx0.cloudfront.net/max/1200/1*3MRcZjmfvqLZAflveAwT2w.jpeg" alt="" data-image-id="1*3MRcZjmfvqLZAflveAwT2w.jpeg" data-width="3168" data-height="4224" data-action="zoom" data-action-value="1*3MRcZjmfvqLZAflveAwT2w.jpeg" />

</div>
<figcaption class="imageCaption">2 WiFi Dongles, 1 SD/microSD card, 1 Raspberry Pi A/B/B+/2</figcaption></figure>
<p class="graf--p">xway os distro — get it <a class="markup--anchor markup--p-anchor" href="http://docs.netbeast.co/how-to-install-and-configure-xyos/" data-href="https://sourceforge.net/projects/xyos/files/latest/download">here</a>.</p>
<p class="graf--p">[micro] SD/microSD card to install it. We recommend minimum a 4Gb card.</p>
<p class="graf--p">One WiFi dongle. Make it two if you want to use xway as a network gateway.</p>
<p class="graf--p">The Raspiberry Pi (any of models A/B/B+ (for xway os for Rpi 1) and model 2 (for xway os for Rpi2)</p>

<h4 class="graf--h4">Burn xyos image to SD (from Linux or Mac OS)</h4>
<ul class="postList">
	<li class="graf--li">Format the card before install the distro. In Mac OS you can use Disk Utility and from Linux Gparted (you can find loads of other tools to do this).</li>
	<li class="graf--li">We encourage you to login as root. This will avoid you typing sudo before each command. Try executing “su root" and entering root as the password.</li>
</ul>
<ol class="postList">
	<li class="graf--li">Insert your SD card and run this command through the console:</li>
</ol>
<pre class="graf--pre">sudo df -h
# You will see your SD identifier. It should be something like
# "mmcbl*" or "sd*", in Linux. From a macbook I can read 
# "/dev/disks1" after formatting the SD with Disk Utility</pre>
<p class="graf--p">2. Unmount partitions before burning the xway-os.img you downloaded from SourceForge [<a class="markup--anchor markup--p-anchor" href="https://sourceforge.net/projects/xyos/files/latest/download" rel="nofollow" data-href="https://sourceforge.net/projects/xyos/files/latest/download">https://sourceforge.net/projects/xyos/files/latest/download</a>]. If you have more than one, unmount all of them.</p>

<pre class="graf--pre"># umount /dev/[partition identifier] identifier. In my case:
umount /dev/disk1s1</pre>
<p class="graf--p">3. Burn the image to the SD card.</p>

<pre class="graf--pre">sudo dd bs=4M if=xyos-v0.01.img of=/dev/disk1 # Without partition number</pre>
<p class="graf--p">4. Run:</p>

<pre class="graf--pre">sync</pre>
<h3 class="graf--h3">First boot</h3>
<figure class="graf--figure">
<div class="aspectRatioPlaceholder is-locked">
<div class="aspect-ratio-fill"></div>
<img class="graf-image" src="https://d262ilb51hltx0.cloudfront.net/max/1600/1*X-bfXl26wXNrAutH2Djj2A.jpeg" alt="" data-image-id="1*X-bfXl26wXNrAutH2Djj2A.jpeg" data-width="4224" data-height="3168" data-action="zoom" data-action-value="1*X-bfXl26wXNrAutH2Djj2A.jpeg" />

</div>
</figure>
<p class="graf--p" data-align="center">Welcome to xway :]</p>
<p class="graf--p">If you are using one WiFi dongle you will be able to connect to your brand new xway through its PAN or <em class="markup--em markup--p-em">Personal Area Network. </em>You should see “netbeast-xy” at your wireless connection panel. Go ahead, the password its “xwayxway”. You should be able to change it as we have prepared several scripts and an awesome app to make it easier, but we’ll take a look on that later. If you also have it connected through ethernet you got a beautiful out-of-the-box WiFi repeater.</p>

<figure class="graf--figure">
<div class="aspectRatioPlaceholder is-locked">
<div class="aspect-ratio-fill"></div>
<img class="graf-image" src="https://d262ilb51hltx0.cloudfront.net/max/1600/1*zSim7HpHPOZCL_EPBfhVgg.png" alt="" data-image-id="1*zSim7HpHPOZCL_EPBfhVgg.png" data-width="582" data-height="198" />

</div>
<figcaption class="imageCaption">netbeast-xy will spawn automatically out-of-the-box</figcaption></figure>
<p class="graf--p"><strong class="markup--strong markup--p-strong"></strong>Go show what you are doing to family, friends or reach us at twitter! <a class="markup--anchor markup--p-anchor" href="http://bit.ly/1JYmuqX" data-href="http://bit.ly/1JYmuqX">@netbeast_co</a>.</p>
<p class="graf--p">If you are not using any WiFi module but you have connected it through Ethernet you can find its ip with nmap:</p>

<pre class="graf--pre">nmap -p 22 --open -sV 192.168.0.0/24 
# Or your network ip, which may be normally 192.168.0.0/24,
# 192.168.1.0/24 or 172.16.0.0/26</pre>
<p class="graf--p">And, finally, in case you don’t have either an ethernet connection you can use xyos through its terminal connecting it a keyboard and a screen. You could also choose not to do any of this so you can have a geeky brick. Hurray!</p>

<h3 class="graf--h3">Eat the dessert first.</h3>
<p class="graf--p">If you are connected through “netbeast-xy” WiFi PAN you can open your favourite browser and type <a class="markup--anchor markup--p-anchor" href="http://home.xway" data-href="http://home.xway">http://home.xway</a> (you can fallback to it’s running ip in the <em class="markup--em markup--p-em">netbeast-xy</em> network: <a class="markup--anchor markup--p-anchor" href="http://10.0.0.1" data-href="http://10.0.0.1">http://10.0.0.1</a>, or the ip you found with nmap) and you should see a Dashboard like this one:</p>

</div>
<div class="section-inner sectionLayout--outsetColumn"><figure class="graf--figure postField--outsetCenterImage">
<div class="aspectRatioPlaceholder is-locked">
<div class="aspect-ratio-fill"></div>
<img class="graf-image" src="https://d262ilb51hltx0.cloudfront.net/max/2000/1*WXPY7-cAJvRmUisVNQi5mw.png" alt="" data-image-id="1*WXPY7-cAJvRmUisVNQi5mw.png" data-width="2560" data-height="1600" data-action="zoom" data-action-value="1*WXPY7-cAJvRmUisVNQi5mw.png" />

</div>
</figure></div>
<div class="section-inner layoutSingleColumn">
<p class="graf--p" data-align="center">Go play.</p>
<p class="graf--p" data-align="center">(We will explain how to write your first app in the next post)</p>

<h3 class="graf--h3">I want my command line back.</h3>
<p class="graf--p">We wanted to make xyos useful even without the dashboard. Lots of times we want a light OS to develop or host services in a Rpi, but we rather find a distro heavy or lacking certain packages. We ensure a medium size distribution full of the most popular dev tools: python, nodejs and others.</p>
<p class="graf--p">Connecting through ssh –or login with keyboard + screen– follows the same process as usual. We decided to keep the same username and password as with raspbian in order not to make you remember anything else. This user and pass is all over internet and makes us happy.</p>

<pre class="graf--pre">ssh pi@home.xway # Or the ip you found before with nmap
# username: pi
# password: raspberry</pre>

<p class="graf--p">You also may also feel tempted to overclock it. You may experience a slightly better performance but we strongly <strong class="markup--strong markup--p-strong">discourage it.</strong> It is not worth risking your Rpi processor for little to no improvement.</p>

</div>
</div>
</section><section>
<div class="section-divider layoutSingleColumn">

<hr class="section-divider" />

</div>
<div class="section-content">
<div class="section-inner layoutSingleColumn">
<p class="graf--p">We are currently at beta release. We have a lot of work before us, but it is our goal to create a quality dashboard to install and run applications so we are very pleased if you decide to share a bit of your time with us providing all the feedback you may have. Thank you for getting here and please, please. Contact us if you get an error <strong class="markup--strong markup--p-strong">anywhere</strong> and we’ll try to fix it. Or just make a suggestion, a comment or tweet so we can add a feature for future releases.</p>

<h3 class="graf--h3" data-align="center">Thanks.</h3>
<h4 class="graf--h4" data-align="center">Sincerely, the netBeast staff.</h4>
<div class="graf--mixtapeEmbed"><a class="markup--anchor markup--mixtapeEmbed-anchor" title="https://sourceforge.net/projects/xyos/" href="https://sourceforge.net/projects/xyos/" data-href="https://sourceforge.net/projects/xyos/"><strong class="markup--strong markup--mixtapeEmbed-strong">xyos</strong>
<em class="markup--em markup--mixtapeEmbed-em">Download xway os.</em>sourceforge.net</a></div>
<p class="graf--p">#startup #distro #beta #raspberry #raspbian #maker #iot #html5</p>
<p class="graf--p">PS: If you had any problems or you find a mistake anywhere in this tutorial, please reach us through <a class="markup--anchor markup--p-anchor" href="http://bit.ly/1JYmuqX" data-href="http://bit.ly/1JYmuqX">twitter</a>, <a class="markup--anchor markup--p-anchor" href="https://www.facebook.com/pages/NetBeast/1586098188284666?ref=ts&amp;fref=ts" data-href="https://www.facebook.com/pages/NetBeast/1586098188284666?ref=ts&amp;fref=ts">facebook</a>, <a class="markup--anchor markup--p-anchor" href="https://github.com/netbeast-co" data-href="https://github.com/netbeast-co">github</a> or this post.</p>
<p class="graf--p">Written with ❤ by Luis F. Pinto &amp; <a class="markup--anchor markup--p-anchor" href="https://twitter.com/_jesusdario" data-href="https://twitter.com/_jesusdario">Jesús D. Rivera</a>. </p>
<p>Also reviewed and edited with ❤ by <a class="markup--anchor markup--p-anchor" href="https://twitter.com/_jesusdario" data-href="https://es.linkedin.com/pub/jon-senra-dearle/95/418/3bb">Jon Senra.</p>

</div>
</div>
</section>