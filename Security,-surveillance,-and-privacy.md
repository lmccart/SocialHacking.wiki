What does it mean to be hacked? Can you hack yourself? Social engineering, phishing, cross-site scripting, trolling, authenticity.

## Intro
* [Ghost Writer](https://www.youtube.com/watch?feature=player_embedded&v=bLlj_GeKniA)
* [Hacking in 1903](http://www.newscientist.com/article/mg21228440.700-dotdashdiss-the-gentleman-hackers-1903-lulz.html#.UmGEjpTk-Ik)
* [Perception of privacy](http://www.f-secure.com/weblog/archives/Special_Eurobarometer_359_Page21.png)


## __Class links__


## Work

* Early Work
	* Vito Acconci
		* [Following Piece](http://www.metmuseum.org/collection/the-collection-online/search/283737)
		* [Seedbed](http://en.wikipedia.org/wiki/Seedbed_(performance_piece))
	* [Steve Mann](http://spectrum.ieee.org/geek-life/profiles/steve-mann-my-augmediated-life)
	* Jill Magid
		* [Evidence Locker](http://www.jillmagid.net/EvidenceLocker.php)
		* [System Azure](http://www.jillmagid.net/SystemAzure.php)
		* [Lincoln Ocean Victor Eddy](http://www.jillmagid.net/LOVE-web.php), [exhibition](http://www.lincoln-ocean-victor-eddy.net/Exhibition/) and [book](http://www.lincoln-ocean-victor-eddy.net/bookdemo/)
		* [Lobby 7](http://www.jillmagid.net/Lobby7.php)
		* [Surveillance Shoe | Legoland](http://www.jillmagid.net/SurveillanceShoe.php)
	* Sophie Calle
		* [Suite Venitienne](http://jacindarussellart.blogspot.com/2011/07/sophie-calles-suite-venitienne.html)
		* [Address Book](http://www.newyorker.com/books/page-turner/sophie-calles-the-address-book-an-excerpt)
		* [The Shadow](http://www.medienkunstnetz.de/works/the-shadow/)
		* [The Hotel](http://www.tate.org.uk/art/artworks/calle-the-hotel-room-47-p78300)
	* [Surveillance Camera Players](http://www.notbored.org/the-scp.html)
* Recent Work
	* [supervillainizer](http://www.anninaruest.com/a/supervillainizer/index.html)
	* [keytweeter](https://vimeo.com/9922212) inspired by [Thoughts on Total Openness of Information](http://plainfront.wordpress.com/2009/02/18/thoughts-on-total-openness-of-information/)
	* [Default To Public](http://www.defaulttopublic.net/)
	* ["$", A Document](http://manbartlett.tumblr.com/post/11325368476/a-document)
	* [two point four](http://www.recyclism.com/twopointfour.php)
	* [Newstweek](http://newstweek.com/overview) and [video](https://vimeo.com/32149926) and [Critical Engineering Manifesto](http://criticalengineering.org/)
	* [Men in Grey](http://meningrey.net/video/)
   * [When the dog stays at home alone](https://www.youtube.com/watch?v=LPXTpDeEIYw)
	* [thegreathatsby](http://themissinghat.livejournal.com/286.html)
        * [Angus Fairhurst](http://blog.frieze.com/angus_fairhurst_obituary/)
	* Ai Weiwei [surveillance camera blocker](http://www.designboom.com/art/ai-weiwei-surveillance-camera-blocker/) 
	* [Surveillance Chess](http://chess.bitnik.org/about.html)
	* [Stranger Visions](http://deweyhagborg.com/strangervisions/)
	* [Drone Shadows](http://shorttermmemoryloss.com/portfolio/project/drone-shadows/)
	* [Trevor Paglen](http://www.paglen.com/?l=work)
	* [Street Ghosts](http://www.paolocirio.net/work/street-ghosts/)
        * [TSA Communication] (http://www.evan-roth.com/photos/tsa_communication)
* Surveillance culture
	* [We Live In Public](http://en.wikipedia.org/wiki/We_Live_in_Public) and [trailer](http://www.youtube.com/watch?v=_XSTwfdFwIY)
	* [Quantified spouse movement](http://www.huffingtonpost.com/2013/01/28/quantified-spouse-movement_n_2567459.html)
	* [Cloze](https://www.cloze.com/)
	* [Raytheon social media](http://www.theguardian.com/world/2013/feb/10/software-tracks-social-media-defence?CMP=twt_gu)
	* DDOS from [Anonymous](http://mashable.com/2010/12/09/how-operation-payback-executes-its-attacks/) and as [protest](http://www.utsandiego.com/news/2010/apr/09/ucsd-prof-turns-meeting-protest-rally/)
	* [Ellen Page Is Naked In The Uncanny Valley](http://www.fastcodesign.com/3020630/ellen-page-is-naked-in-the-uncanny-valley?partner=rss&utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+fastcompany%2Fheadlines+%28Fast+Company%29)

## Intro to Computer Security / Hacking

* There’s a lot of information you can get from people without them realizing it. Some of it can be totally passive, like probe request frames: `sudo tcpdump -e -I -i en0 'type mgt subtype probe-req'` and databases like
http://wigle.net/ that keep track of SSID locations or [OUI lookup](https://www.wireshark.org/tools/oui-lookup.html) tools for looking up MAC addresses. Also check out [airport](https://gist.github.com/kylemcdonald/9601190) for wireless monitoring and [nshey](https://github.com/antiboredom/nsheyy_gui/releases) for sniffing.
* If someone visits a website that you have control over, there’s a lot more you can do. One tool that extracts some of this info available by default is made by the EFF https://panopticlick.eff.org/ Try clicking on “Show full results for fingerprinting”
* Another tool that show some of the same, and some different information (like which social networks you’re logged into, or what your battery life is) http://webkay.robinlinus.com/
* Your browser leaks some things automatically when it goes to a website, most of these pieces of info are used by the server to figure out what to send back http://headers.cloxy.net/request.php 
* Besides getting info, you can also trick people into doing things. Phishing is one of the classic examples https://getgophish.com/ 
* But sometimes it’s even more insidious or unexpected. Clickjacking will trick people into clicking one thing when they think they’re clicking on another thing. For example, getting people to click a like button: http://webkay.robinlinus.com/clickjacking/facebook.html
* Samy Kamkar has [a great tool that makes clickjacking easy](http://samy.pl/quickjack/), and posted [a video explaining how to do it](https://www.youtube.com/watch?v=bCkSVGhIEb4).
* Historical (less common) exploits:
  * Firesheep https://en.wikipedia.org/wiki/Firesheep
  * Shellshock https://en.wikipedia.org/wiki/Shellshock_(software_bug)
    * https://www.youtube.com/watch?v=aKShnpOXqn0 
  * Heartbleed https://en.wikipedia.org/wiki/Heartbleed 
    * https://xkcd.com/1354/ 
* Some of these are still active, but not super common. For example, Heartbleed: https://zmap.io/heartbleed/ e.g., wm-seo.ru which you can test with https://gist.github.com/eelsivart/10174134
* After an exploit is well understood, one of the first places it ends up is inside Metasploit, a toolkit used by penetration testers and hackers all around the world:
  * https://www.metasploit.com/ 
* Or in databases like https://www.exploit-db.com/ 
* A little later, some of the most influential ones get turned into web based tools like https://pentest-tools.com/network-vulnerability-scanning/openssl-heartbleed-scanner and you can bet they are keeping track of which sites are vulnerable.
* There's a good chance the Panama Papers were the result of a Wordpress vulnerability along the lines of something Metasploit could handle: https://www.wordfence.com/blog/2016/04/mossack-fonseca-breach-vulnerable-slider-revolution/ Which means the Panama Papers could have been collected and released a while ago, but no one took the initiative.
* Sometimes hacking just means keeping your eyes open. If you see a link that has some numbers at the end, what happens if you change them? Can you find other peoples’ numbers?
  * https://twitter.com/search?f=tweets&q=trip-dc2.uber.com 
  * http://www.bwtsw.com/share/189/95338/memories/email 
  * http://www.bwtsw.com/share/188/95280/memories/email 
  * https://www.google.com/#safe=off&q=%22http:%2F%2Fwww.bwtsw.com%2Fshare%2F%22 
* Or if there’s a server that you find interesting, what happens if you change the last digit on the IP address?
  * aec.at → 90.146.8.3
  * http://angryip.org/download/#mac  
  * http://90.146.8.239/view/index.shtml 
  * ssh 90.146.8.24 
* There are a lot of cameras out there:
  * http://kylemcdonald.net/traffic/ (just nyc)
  * http://www.seattle.gov/trafficcams/ (just seattle)
  * http://driesdepoorter.be/seattlecrimecams/ 
  * https://www.insecam.org/ 
* Poking at different numbers is the foundation of services like:
  * https://www.shodan.io/ 
* Types of hacking. Black hat vs white hat vs grey hat. Selling exploits.
* Social engineering - Social engineering is the art of manipulating people so they give up confidential information. 
  * Appeal to vanity, appeal to authority, appeal to greed, appeal to willingness to be helpful.
  * Usually easier to exploit your natural inclination to trust than it is to discover ways to hack your software.
  * Types
    * Pretexting - the act of creating and using an invented scenario (the pretext) to engage a targeted victim.
    * Baiting - leave a malware-infected physical device in a place likely to be found, promise a download, great deal, etc.
    * Phishing - a fraudulent email disguised as a legitimate email, often purporting to be from a trusted source. Asks for help, information verification, notify you that you've "won", scareware.
    * Quid pro quo - offer help at random in exchange for information "verified".
    * Tailgating - An attacker, seeking entry to a restricted area secured by unattended, electronic access control, e.g. by RFID card, simply walks in behind a person who has legitimate access.
* Places to learn more
	* Alex Radocea - [security, privacy, surveillance presentation notes](https://docs.google.com/file/d/0B9tyIRZ76JCdbGt5NERxOVE2TXc/edit)
	* [artsec bibliography](https://docs.google.com/document/d/1pIzAObj4aYdRBtgS0MTTW73suGmAUqUQk2_gYwyn2To/edit?usp=sharing) and the [artsec](http://groups.google.com/group/artsec/) mailing list
	* http://www.securitytube.net
	* http://opensecuritytraining.info/
	* https://hackeracademy.com/
	* http://www.irongeek.com/
* Research
	* [Firesheep](https://en.wikipedia.org/wiki/Firesheep)
	* [Immersion](https://immersion.media.mit.edu/)
	* [ghostery](https://www.ghostery.com/en/)
	* [Graphing when your Facebook friends are awake](https://defaultnamehere.tumblr.com/post/139351766005/graphing-when-your-facebook-friends-are-awake)

## Readings

* [With friends like these...](http://www.randomhouse.ca/hazlitt/feature/friends-these)
  * Unclaimed
* [Art, Activism, and CCTV](http://joannemcneil.com/index.php?/talks-and-such/cctv-art-and-activism/)
  * Unclaimed
* [To Infect and Protect](http://www.nakedcapitalism.com/2013/12/bareback-internet-ride-nsa.html) +[video](http://www.youtube.com/watch?v=b0w36GAyZIA)
  * Unclaimed
* [Social dark matter](http://www.ribbonfarm.com/2013/03/22/social-dark-matter-on-seeing-and-being-seen/)
  * Unclaimed
* [Steve Mann](http://spectrum.ieee.org/geek-life/profiles/steve-mann-my-augmediated-life)
  * Unclaimed
* [Living offline without being tracked](http://www.fastcompany.com/3019847/think-you-can-live-offline-without-being-tracked-heres-what-it-takes)
  * Osama Sehgol + Crystal Brusch
* [What’s in a name?](http://events.ccc.de/congress/2011/Fahrplan/events/4713.en.html) +[video](http://www.youtube.com/watch?v=pbxaA6B8tfc)
  * Melanie + Leon
* [Security vs privacy](https://www.schneier.com/crypto-gram-0802.html#1) and [Trading security for convenience](https://www.schneier.com/crypto-gram-1306.html#3)
  * Skylar + Joy
* [Privacy salience and social networking sites](https://www.schneier.com/crypto-gram-0908.html#2) and [Privacy and control](https://www.schneier.com/crypto-gram-1004.html#1)
  * Unclaimed
* [The flawed psychology of government mass surveillance](http://www.theguardian.com/science/head-quarters/2013/aug/26/nsa-gchq-psychology-government-mass-surveillance)
  * Unclaimed
* [You don’t want your privacy: Disney and the meat space data race](http://gigaom.com/2014/01/18/you-dont-want-your-privacy-disney-and-the-meat-space-data-race/)
  * Unclaimed
* [The Male Gazed](https://modelviewculture.com/pieces/the-male-gazed), Kate Losse
  * Yuan + Jen
* [When does surveillance art cross the line?](http://www.artnews.com/2014/09/09/privacy-and-surveillance-art/)
  * Jamal + Izzy
* [The Anxieties of Big Data](http://thenewinquiry.com/essays/the-anxieties-of-big-data/)
  * Zoe + Nicola + Rebecca

Retired readings:

* [Quantified self](http://www.huffingtonpost.com/2013/01/28/quantified-spouse-movement_n_2567459.html)