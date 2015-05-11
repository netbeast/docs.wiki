<p class="graf--p">It should be pretty straight forward if you are familiar to <a href="https://docs.npmjs.com/" target="_blank"><strong class="markup--strong markup--p-strong">npm</strong></a> and <a href="https://nodejs.org/documentation/" target="_blank"><strong class="markup--strong markup--p-strong">nodejs</strong></a>, but it won’t be really hard to follow the steps if you are new to this world. In case you do not know what the xway is, you can take a look over <a class="markup--anchor markup--p-anchor" href="https://github.com/netbeast-co/xway/wiki/Build-your-own-xway" data-href="https://medium.com/@netbeast/build-your-own-xway-e626d68977a8">this tutorial</a> or at <a class="markup--anchor markup--p-anchor" href="http://netbeast.co." data-href="http://netbeast.co.">http://netbeast.co</a>. <strong class="markup--strong markup--p-strong">You will be amazed</strong>.</p>

<p class="graf--p">First you will need to install <strong class="markup--strong markup--p-strong">npm</strong> and <strong class="markup--strong markup--p-strong">nodejs</strong>, so I recommend you follow this <a class="markup--anchor markup--p-anchor" href="https://medium.com/@netbeast/write-asynchronous-code-like-a-boss-61aa3cb05d" data-href="https://medium.com/@netbeast/write-asynchronous-code-like-a-boss-61aa3cb05d">link</a>.</p>

<p class="graf--p" data-align="center">Now you are ready to go.</p>

<h4 class="graf--h4">Install xway package manager.</h4>

<p class="graf--p">Open a terminal and type:</p>

<pre class="graf--pre">npm install xway -g</pre>

<p class="graf--p"><em class="markup--em markup--p-em">It is still in development but it allows you to publish in a snap your apps as you would do in </em>npm<em class="markup--em markup--p-em"> for your packages.</em></p>

<h4 class="graf--h4">Create the base app</h4>

<p class="graf--p"><em class="markup--em markup--p-em">You may have to run this command as </em><strong class="markup--strong markup--p-strong"><em class="markup--em markup--p-em">sudo</em></strong><em class="markup--em markup--p-em">.</em></p>

<pre class="graf--pre">xway new myapp</pre>

<p class="graf--p">It will populate a basic application skeleton, a <strong class="markup--strong markup--p-strong">server.js</strong> with an <strong class="markup--strong markup--p-strong">index.html </strong>in your current directory. The only requirement is to accept the port where it will operate as an argument.</p>

<p class="graf--p">You can test your xway by running it doing:</p>

<pre class="graf--pre">cd myapp; node server.js --port 31416;</pre>

<h4 class="graf--h4">Package it up</h4>

<p class="graf--p">If you are at the parent directory run:</p>

<pre class="graf--pre">xway pkg myapp</pre>

<p class="graf--p">Or, if you already are in the myapp directory:</p>

<pre class="graf--pre">xway pkg .</pre>

<p class="graf--p">This command outputs a <em class="markup--em markup--p-em">myapp.tar.gz</em> file you can upload to the xway dashboard. You could also zip it manually and upload, it will also work fine.</p>

<p class="graf--p" data-align="center">And you are done! Congratulations! You've just built your first xway app :]</p>

<p class="graf--p">Now you can happily upload it to your device:</p>

<figure class="graf--figure">

<div class="aspectRatioPlaceholder is-locked">
<div class="aspect-ratio-fill"></div>
<img class="graf-image" src="https://d262ilb51hltx0.cloudfront.net/max/1600/1*8KinxySWZjh5MQE5wS1Dfw.png" alt="" data-image-id="1*8KinxySWZjh5MQE5wS1Dfw.png" data-width="750" data-height="250" data-action="zoom" data-action-value="1*8KinxySWZjh5MQE5wS1Dfw.png" />

</div>

<figcaption class="imageCaption">Go to your xway dashboard, at 10.0.0.1 or at http://xway.home</figcaption>

</figure><figure class="graf--figure">

<div class="aspectRatioPlaceholder is-locked">
<div class="aspect-ratio-fill"></div>
<img class="graf-image" src="https://d262ilb51hltx0.cloudfront.net/max/1600/1*20Tz9ny1fHIjCFrkrZzXfg.png" alt="" data-image-id="1*20Tz9ny1fHIjCFrkrZzXfg.png" data-width="1282" data-height="1232" data-action="zoom" data-action-value="1*20Tz9ny1fHIjCFrkrZzXfg.png" />

</div>

<figcaption class="imageCaption">Fill the form (the app description isn't required)</figcaption>

</figure>

<p class="graf--p">We will soon improve the tool so you can upload the application directly from command line, to your xway and to the app market.</p>

<figure class="graf--figure">

<div class="aspectRatioPlaceholder is-locked">
<div class="aspect-ratio-fill"></div>
<img class="graf-image" src="https://d262ilb51hltx0.cloudfront.net/max/1600/1*kmXYgORUKcflzUKgbkfC9Q.png" alt="" data-image-id="1*kmXYgORUKcflzUKgbkfC9Q.png" data-width="1424" data-height="864" data-action="zoom" data-action-value="1*kmXYgORUKcflzUKgbkfC9Q.png" />

</div>

<figcaption class="imageCaption">Choose the file</figcaption>

</figure><figure class="graf--figure">

<div class="aspectRatioPlaceholder is-locked">
<div class="aspect-ratio-fill"></div>
<img class="graf-image" src="https://d262ilb51hltx0.cloudfront.net/max/1600/1*A2O4YmX5T8TO6yHSHCJrVg.png" alt="" data-image-id="1*A2O4YmX5T8TO6yHSHCJrVg.png" data-width="2068" data-height="1114" data-action="zoom" data-action-value="1*A2O4YmX5T8TO6yHSHCJrVg.png" />

</div>

<figcaption class="imageCaption">Now you can see and access your app from the dashboard</figcaption>

</figure>

<p class="graf--p">Done! :]</p>

<p class="graf--p" data-align="center">[ #npm #javascript #node #js #applications #startup #tech #IoT]</p>

<h4 class="graf--h4" data-align="center">Thanks</h4>

<p class="graf--p" data-align="center">We are happy that you shared part of your time with us :]</p>

<p class="graf--p">As always, any questions you have, go ahead and ask us in this very post, <a class="markup--anchor markup--p-anchor" href="https://twitter.com/NetBeast_co" data-href="http://bit.ly/1JYmuqX">Twitter</a> or <a class="markup--anchor markup--p-anchor" href="https://www.facebook.com/pages/NetBeast/1586098188284666?fref=ts" rel="nofollow" data-href="https://www.facebook.com/pages/NetBeast/1586098188284666?fref=ts">Facebook</a>.</p>

<p class="graf--p">Sincerely, <a class="markup--anchor markup--p-anchor" href="https://twitter.com/_jesusdario" rel="nofollow" data-href="https://twitter.com/_jesusdario">Jesús Darío</a>.</p>
<p> Reviewed with ♥ by <a href="https://es.linkedin.com/pub/jon-senra-dearle/95/418/3bb" target="_blank">Jon Senra</a></p>