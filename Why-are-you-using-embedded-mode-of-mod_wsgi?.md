http://blog.dscpl.com.au/2012/10/why-are-you-using-embedded-mode-of.html

<div class="post hentry uncustomized-post-template" itemprop="blogPost" itemscope="itemscope" itemtype="http://schema.org/BlogPosting">
<meta content="2363643920942057324" itemprop="blogId">
<meta content="6192669448750283967" itemprop="postId">
<a name="6192669448750283967"></a>
<h3 class="post-title entry-title" itemprop="name">
Why are you using embedded mode of mod_wsgi?
</h3>
<div class="post-header">
<div class="post-header-line-1"></div>
</div>
<div class="post-body entry-content" id="post-body-6192669448750283967" itemprop="description articleBody">
If you are using <a href="http://www.modwsgi.org/">Apache/mod_wsgi</a> and when you set it up all you cared about was getting something working, but didn't care much for understanding how things worked and how you should set it up, chances are you are running your WSGI application in embedded mode of mod_wsgi. If you don't understand how to setup Apache, using embedded mode is nearly always a bad idea. Much more so if the Apache installation you are using is the default installation offered up by many Linux distributions, because in that case you are likely running the Apache prefork MPM, a choice which only compounds the problems you can experience.<br>
<br>
The preferred mode of running a WSGI application under mod_wsgi if you have no idea of how to setup and tune Apache to match your specific web application, is daemon mode. Even if you reckon you do know how to setup Apache it is still safer to use daemon mode.<br>
<br>
<h4>
If daemon mode is a better option, why isn't it the default?</h4>
<br>
This unfortunate situation whereby embedded mode is the default came about because in the very first incarnation of mod_wsgi it was designed to mimic what mod_python did. As a result, it only supported the concept of embedded mode. This is where the WSGI application runs within the actual Apache child processes, the same processes which are also handling serving of static file requests.<br>
<br>
Although daemon mode, which is more akin to how FASTCGI works with the WSGI application running in separate dedicated processes, was added later, embedded mode was already the default and it was hard to change at that point. Daemon mode also needed additional configuration whereas with embedded mode, things would at least run out of the box. Under Windows only embedded mode is supported, so having daemon mode be the default on UNIX systems but embedded mode the default on Windows was also seen as confusing.<br>
<br>
<h4>
Why is running in embedded mode so bad?</h4>
<br>
The problems with embedded mode aren't so much due to the fact that the WSGI application is running in the actual Apache child processes, but that management of the processes is done by Apache and as such is subject to the general MPM settings of Apache. For the typical default Apache configuration the MPM settings are set up for serving of static files. The settings are not necessarily going to work very well for a dynamic web application with a large memory footprint that performs better when kept persistent in memory, as is the case for the majority of Python web applications.<br>
<br>
PHP gets away with running okay within the Apache child processes because of how PHP was designed to work. Specifically in PHP, any application code is effectively reloaded on each request and so it has been optimised in various ways to perform adequately under that scenario. Python being a general purpose programming language adapted to run web applications has a much larger startup cost for both the interpreter and for loading up a web application. Certain aspects of how the Python interpreter is implemented and loading of Python modules managed, also means it is not possible to use some of the techniques that PHP uses around preloading of the interpreter and code modules prior to forking of the Apache child processes. Python in Apache can simply therefore never match PHPs efficiency in this respect.<br>
<br>
The big problem therefore is simply the default configuration. If the MPM settings are properly setup and tuned for your specific Python web application running under embedded mode, then embedded mode will perform better than daemon mode. Use the default settings or don't configure it properly and you risk setting yourself up for a world of hurt.<br>
<br>
<h4>
How should embedded mode be configured?</h4>
<div>
<br></div>
How best to configure the MPM settings of Apache when running a WSGI application in embedded mode is not the point of this post. I will deal with that another time. The point of this post is to help you identify when you are running embedded mode and show you how to setup daemon mode in its basic configuration instead. You can at least then shift away from using embedded mode if you didn't even realise you were using it and avoid causing problems for yourself.<br>
<br>
<h4>
Determining if embedded mode is being used.</h4>
<br>
To determine if your WSGI application is running in embedded mode, replace its WSGI script with the test WSGI script as follows:<br>
<br>
<br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">import sys</span><br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">def application(environ, start_response):</span><br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; status = '200 OK'</span><br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; name =&nbsp;</span><span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">repr(environ['mod_wsgi.process_group'])</span><br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; output = 'mod_wsgi.process_group = %s' % name&nbsp;</span><br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; response_headers = [('Content-type', 'text/plain'),</span><br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ('Content-Length', str(len(output)))]</span><br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; start_response(status, response_headers)</span><br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; return [output]</span><br>
<br>
<br>
<br>
If the configuration is such that the WSGI application is running in embedded mode, then you will see:<br>
<br>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">mod_wsgi.process_group = ''</span><br>
<br>
<span class="Apple-style-span" style="font-family: Times, 'Times New Roman', serif;"><br></span>
<span class="Apple-style-span" style="font-family: Times, 'Times New Roman', serif;">That is, the process group definition will be an empty string.</span><br>
<span class="Apple-style-span" style="font-family: Times, 'Times New Roman', serif;"><br></span>
<span class="Apple-style-span" style="font-family: Times, 'Times New Roman', serif;">If instead you are already running in the preferred daemon mode, you would see a non empty string giving the name of the daemon process group</span>.<br>
<br>
<h4>
Identifying which Apache MPM you are using.</h4>
<div>
<br></div>
<div>
Even if your WSGI application is running in daemon mode, if the only thing you are using Apache for is to host the WSGI application and serve static files, then it is also recommended that you use worker MPM rather than prefork MPM as worker MPM will cut down on memory use by the Apache child processes.</div>
<div>
<br></div>
<div>
To determine if you are using prefork MPM or worker MPM, you could try and work it out by looking at what operating system packages are installed, but the definitive way of doing it, is to run the Apache binary with the '<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">-V</span>' option.</div>
<div>
<br></div>
<div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">$ /usr/sbin/httpd -V</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Server version: Apache/2.2.14 (Unix)</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Server built: &nbsp; Feb 10 2010 22:22:39</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Server's Module Magic Number: 20051115:23</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Server loaded: &nbsp;APR 1.3.8, APR-Util 1.3.9</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Compiled using: APR 1.3.8, APR-Util 1.3.9</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Architecture: &nbsp; 64-bit</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Server MPM: &nbsp; &nbsp; Prefork</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; threaded: &nbsp; &nbsp; no</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; forked: &nbsp; &nbsp; yes (variable process count)</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Server compiled with....</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D APACHE_MPM_DIR="server/mpm/prefork"</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D APR_HAS_SENDFILE</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D APR_HAS_MMAP</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D APR_HAVE_IPV6 (IPv4-mapped addresses enabled)</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D APR_USE_FLOCK_SERIALIZE</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D APR_USE_PTHREAD_SERIALIZE</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D SINGLE_LISTEN_UNSERIALIZED_ACCEPT</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D APR_HAS_OTHER_CHILD</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D AP_HAVE_RELIABLE_PIPED_LOGS</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D DYNAMIC_MODULE_LIMIT=128</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D HTTPD_ROOT="/usr"</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D SUEXEC_BIN="/usr/bin/suexec"</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D DEFAULT_PIDLOG="/private/var/run/httpd.pid"</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D DEFAULT_SCOREBOARD="logs/apache_runtime_status"</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D DEFAULT_LOCKFILE="/private/var/run/accept.lock"</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D DEFAULT_ERRORLOG="logs/error_log"</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D AP_TYPES_CONFIG_FILE="/private/etc/apache2/mime.types"</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp;-D SERVER_CONFIG_FILE="/private/etc/apache2/httpd.conf"</span></div>
</div>
<div>
<br></div>
<div>
The '<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">Server MPM</span>' field will tell you which MPM your Apache has been compiled for.</div>
<div>
<br></div>
<div>
If for some reason you can't work out which is the Apache binary, because your Linux distribution calls it something other than '<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">httpd</span>', or they have modified it so it will not run unless some magic environment variables are set, then you can also guess what is running by using the following WSGI script.</div>
<div>
<br></div>
<div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">import sys</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">def application(environ, start_response):</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; status = '200 OK'</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; output = 'wsgi.multithread = %s' % repr(environ['wsgi.multithread'])</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; response_headers = [('Content-type', 'text/plain'),</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ('Content-Length', str(len(output)))]</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; start_response(status, response_headers)</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; return [output]</span></div>
</div>
<div>
<br></div>
<div>
If you get the output:</div>
<div>
<br></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">wsgi.multithread = True</span></div>
<div>
<br></div>
<div>
you are likely running worker MPM and otherwise are running prefork MPM.</div>
<div>
<br></div>
<h4>
Running a WSGI application in daemon mode.</h4>
<div>
<div>
<br></div>
<div>
To force a WSGI application to run in daemon mode, the <span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">WSGIDaemonProcess</span> and <span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">WSGIProcessGroup</span> directives would need to be defined. For example, to setup a daemon process group containing two multithreaded processes one could use:</div>
<div>
<br></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">WSGIDaemonProcess example.com processes=2 threads=15</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">WSGIProcessGroup example.com</span></div>
<div>
<br></div>
<div>
The <span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">WSGIDaemonProcess</span> directive specifies the details of the daemon process group. The <span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">WSGIProcessGroup</span> indicates that any WSGI application specified within the same context is to be delegated to run in that daemon process group.</div>
<div>
<br></div>
<div>
A complete virtual host configuration for this type of setup would therefore be something like:</div>
<div>
<br></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&lt;VirtualHost *:80&gt;</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; ServerName www.example.com</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; ServerAlias example.com</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; ServerAdmin webmaster@example.com</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; DocumentRoot /usr/local/www/documents</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; Alias /robots.txt /usr/local/www/documents/robots.txt</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; Alias /favicon.ico /usr/local/www/documents/favicon.ico</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; Alias /media/ /usr/local/www/documents/media/</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; &lt;Directory /usr/local/www/documents&gt;</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; Order allow,deny</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; Allow from all</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; &lt;/Directory&gt;</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; WSGIDaemonProcess example.com processes=2 threads=15 display-name=%{GROUP}</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; WSGIProcessGroup example.com</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; WSGIScriptAlias / /usr/local/www/wsgi-scripts/myapp.wsgi</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; &lt;Directory /usr/local/www/wsgi-scripts&gt;</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; Order allow,deny</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; Allow from all</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&nbsp; &nbsp; &lt;/Directory&gt;</span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;"><br></span></div>
<div>
<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">&lt;/VirtualHost&gt;</span></div>
<div>
<br></div>
<div>
After appropriate changes have been made Apache will need to be restarted. For this example, the URL '<span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">http://www.example.com/</span>' would then be used to access the the WSGI application.</div>
<div>
<br></div>
<div>
Note that you obviously should substitute the paths and hostname with values appropriate for your system.</div>
</div>
<div>
<br></div>
<div>
After making the changes, use the test WSGI script described before to verify the WSGI application is in fact running in daemon mode. It is a common mistake to see people use <span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">WSGIDaemonProcess</span> but then not use <span class="Apple-style-span" style="font-family: 'Courier New', Courier, monospace;">WSGIProcessGroup</span> or other configuration mechanisms to ensure that the WSGI application is in fact delegated to the daemon process group, so double check you got the configuration correct.</div>
<div>
<br></div>
<div>
<br></div>
<h4>
Immediate benefits of using daemon mode.</h4>
<div>
<br></div>
<div>
When you use daemon mode, the number of processes and threads is static. This is one of the immediate benefits of using daemon mode. Specifically, that process management is more predictable. One of the big problems with using embedded mode is that Apache can decide to create additional processes or kill off existing ones. For a web application with large startup costs this is not a good idea as you could suddenly see increased CPU usage due to more processes being started right at the time you don't need it such as when a throughput spike occurs. This can actually cause performance to degrade in the short term rather than improve.</div>
<div>
<br></div>
<div>
If using embedded mode and you need to update the code for your Python web application, you have no choice but to restart the whole of Apache. If using daemon mode, you can avoid restarting the whole of Apache and can instead simply touch the WSGI script file to update its modification date. This will have the side effect of causing the daemon processes to restart on the next request. This is also convenient when using Apache/mod_wsgi as a development environment to ensure parity with your production environment.</div>
<div>
<br></div>
<h4>
Additional reference documentation.</h4>
<div>
<br></div>
<div>
The information above gives a quick heads up on how to check whether you are running in embedded mode and how instead to get your WSGI application running in daemon mode. For additional information also read:</div>
<div>
<ul>
<li><a href="http://code.google.com/p/modwsgi/wiki/QuickConfigurationGuide">Quick Configuration Guide</a></li>
<li><a href="http://code.google.com/p/modwsgi/wiki/CheckingYourInstallation">Checking Your Installation</a></li>
<li><a href="http://code.google.com/p/modwsgi/wiki/ProcessesAndThreading">Processes And Threading</a></li>
<li><a href="http://code.google.com/p/modwsgi/wiki/ReloadingSourceCode">Reloading Source Code</a></li>
</ul>
</div>
<div>
Related blog posts which would be worthwhile reading are:</div>
<div>
<ul>
<li><a href="http://blog.dscpl.com.au/2009/11/save-on-memory-with-modwsgi-30.html">Save on memory with mod_wsgi 3.0.</a></li>
</ul>
<div>
The most up to date version of mod_wsgi 3.4. This was only released recently and the majority of distributions will not as yet have it as a packaged binary. You should at least aim to use mod_wsgi 3.3. If you are on a Linux distribution which is still only supplying mod_wsgi 2.8 or older, you really should think about upgrading to a more modern operating system distribution as 2.8 was released almost 3 years ago.</div>
</div>
<div>
<br></div>
<div>
<br></div>
<br>
<br>
<br>
<br>
<div style="clear: both;"></div>
</div>
<div class="post-footer">
<div class="post-footer-line post-footer-line-1">
<span class="post-author vcard">
Posted by
<span class="fn" itemprop="author" itemscope="itemscope" itemtype="http://schema.org/Person">
<meta content="https://www.blogger.com/profile/13609779138164842374" itemprop="url">
<a class="g-profile" href="https://www.blogger.com/profile/13609779138164842374" rel="author" title="author profile" data-gapiscan="true" data-onload="true" data-gapiattached="true">
<span itemprop="name">Unknown</span>
</a>
</span>
</span>
<span class="post-timestamp">
at
<meta content="http://blog.dscpl.com.au/2012/10/why-are-you-using-embedded-mode-of.html" itemprop="url">
<a class="timestamp-link" href="http://blog.dscpl.com.au/2012/10/why-are-you-using-embedded-mode-of.html" rel="bookmark" title="permanent link"><abbr class="published" itemprop="datePublished" title="2012-10-13T21:46:00+11:00">9:46 PM</abbr></a>
</span>
<span class="post-comment-link">
</span>
<span class="post-icons">
<span class="item-action">
<a href="https://www.blogger.com/email-post.g?blogID=2363643920942057324&amp;postID=6192669448750283967" title="Email Post">
<img alt="" class="icon-action" height="13" src="https://resources.blogblog.com/img/icon18_email.gif" width="18">
</a>
</span>
</span>
<div class="post-share-buttons goog-inline-block">
<a class="goog-inline-block share-button sb-email" href="https://www.blogger.com/share-post.g?blogID=2363643920942057324&amp;postID=6192669448750283967&amp;target=email" target="_blank" title="Email This"><span class="share-button-link-text">Email This</span></a><a class="goog-inline-block share-button sb-blog" href="https://www.blogger.com/share-post.g?blogID=2363643920942057324&amp;postID=6192669448750283967&amp;target=blog" onclick="window.open(this.href, &quot;_blank&quot;, &quot;height=270,width=475&quot;); return false;" target="_blank" title="BlogThis!"><span class="share-button-link-text">BlogThis!</span></a><a class="goog-inline-block share-button sb-twitter" href="https://www.blogger.com/share-post.g?blogID=2363643920942057324&amp;postID=6192669448750283967&amp;target=twitter" target="_blank" title="Share to Twitter"><span class="share-button-link-text">Share to Twitter</span></a><a class="goog-inline-block share-button sb-facebook" href="https://www.blogger.com/share-post.g?blogID=2363643920942057324&amp;postID=6192669448750283967&amp;target=facebook" onclick="window.open(this.href, &quot;_blank&quot;, &quot;height=430,width=640&quot;); return false;" target="_blank" title="Share to Facebook"><span class="share-button-link-text">Share to Facebook</span></a><a class="goog-inline-block share-button sb-pinterest" href="https://www.blogger.com/share-post.g?blogID=2363643920942057324&amp;postID=6192669448750283967&amp;target=pinterest" target="_blank" title="Share to Pinterest"><span class="share-button-link-text">Share to Pinterest</span></a>
</div>
</div>
<div class="post-footer-line post-footer-line-2">
<span class="post-labels">
Labels:
<a href="http://blog.dscpl.com.au/search/label/apache" rel="tag">apache</a>,
<a href="http://blog.dscpl.com.au/search/label/mod_wsgi" rel="tag">mod_wsgi</a>,
<a href="http://blog.dscpl.com.au/search/label/python" rel="tag">python</a>
</span>
</div>
<div class="post-footer-line post-footer-line-3">
<span class="post-location">
</span>
</div>
</div>
</div>