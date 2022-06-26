**jGetFreeProxyList** - library to get a list of tested free proxies to java code.

For example, your app have to send a lot of HTTP queries for some hosts, but you dont want do it with one IP address to refuse yours ban by IP. You import jGetFreeProxyList into your app, run it in other thread, set up settings and set handlers. Afterwards jGetFreeProxyList receives list of free proxies from sites you set up in settings, make test for every IP and give you list of tested proxies into yours java code. Amount of threads and timeouts can be set up too.

**WHATS NEW IN v.1.1:**

* added feature to set up RegExp pattern to parse page with proxies;
* now, it is possible to stop running process;
* handlers for exceptions became more reliable and deeper;
* errors collection became more detalized;
* development regime is avaliable now.

**How it works**

1. You set up list of HTTP-pages where publish free proxies;
1. You set up how make html-parsing of this pages;
1. jGetFreeProxyList get this pages, parse it and build list of unchecked proxies;
1. jGetFreeProxyList checks every proxy through popular sites you set up;
1. jGetFreeProxyList return in your app list of checked proxies.

[[How it works in library]](https://sourceforge.net/p/jgetfreeproxylist/wiki/How%20it%20works%20in%20library/)
[[How it use in GUI application]](https://sourceforge.net/p/jgetfreeproxylist/wiki/How%20it%20use%20in%20GUI%20application/)

### Getting start

Add jGetFreeProxyList.jar library to your Java progect and import it in code.

Firstly, you need to set handlers and create a instance of jGetFreeProxyList:

<pre>
// Create instance with listener
jGetFreeProxyList jGetFreeProxyList = new jGetFreeProxyList(

    // Set handlers
    new jGetFreeProxyListListener(){

        // Method will cal every second and give a consumer percentage of work
        public void process(int getProxyPerc, int testProxyPerc){

              // There you can set a progress bar value or other information things.
              // getProxyPerc - percentage of ask urls with proxies
              // testProxyPerc - percentage of test proxies

        }

        // It will called when all work is done. 
        public void done(ArrayList<ProxyItem> testedProxies, WorkErrors errors){

               // testedProxies - list of well-work proxies 
              // errors - structure of errors. null if it was no errors, 
              // but it will almost never happens, because it consists by all responses 
              // of servers when proxy was refused.

        }
    }
);
</pre>

In second, you have to run processes:

<pre>
try {

    // There you can adjust settings, see manual.
    // By default jGetFreeProxyList has common settings for correct work.
    // But is better to use your own.

    // Start work
    jGetFreeProxyList.run();
}
catch(Exception e) {

    // Have to call to stop other processes
    jGetFreeProxyList.shutdown();

    System.out.println(e.getMessage());
}
</pre>

Of course, in GUI application it have to run in different thread. See [[How it use in GUI application]] or testGUI source code in jGetFreeProxyList archive for more details.

### How to setting up

Simple example to setting up jGetFreeProxyList:

<pre>
// Set up sites to test each proxy. 
Settings.TestByUrls.clear();
Settings.TestByUrls.add(new URL("http://google.com"));
Settings.TestByUrls.add(new URL("http://www.amazon.com/"));
Settings.TestByUrls.add(new URL("http://www.facebook.com/"));

// Set up where get proxies list. Take care: by default, IP has to be in format ip:port. 
Settings.GetProxyUrls.clear();
Settings.GetProxyUrls.add(new InfoUrl(new URL("http://samair.ru/proxy/")));
Settings.GetProxyUrls.add(new InfoUrl(new URL("http://proxydb.net/")));

// For more details see documentation for Settings.
</pre>

All settings is static, that means you can not run two different instances of jGetFreeProxyList with different settings. But you can run many different instances to check the same settings. It can be useful for reach more assurance.

You can set up [RegExp](https://en.wikipedia.org/wiki/Regular_expression) pattern to parse page and get list of proxies. For example, some page has next html with proxy IP and port:

![](https://sourceforge.net/p/jgetfreeproxylist/wiki/Home/attachment/htmlExample.JPG)

Now, you can add this page to jGetFreeProxyList settings:

<pre>
InfoUrl iu = new InfoUrl(new URL("https://www.us-proxy.org/"));
String p = "<td>([0-9]{1,3}\\.[0-9]{1,3}\\.[0-9]{1,3}\\.[0-9]{1,3})</td>\\s*<td>([0-9]+)</td>";
iu.setPatternString(p);

// When will test new Url and RegExp for parse it, you must check whether it work right
// ArrayList<ProxyItem> testList = iu.test();

Settings.GetProxyUrls.add(iu);
</pre>

Note, when you add new URL-page and RegExp pattern for parse it, is highly recommend on development stage to check once with InfoUrl.test() method to know whether this pattern work right or not. In the future this check is not need.

Be aware, if returned ArrayList is empty, that means yours RegExp setted by setPatternString(String PatternString) is wrong and you must try other RegExp.

Each public class and methods in this library well-documented. See full documentation in [library archive](https://sourceforge.net/projects/jgetfreeproxylist/files/)

### Test GUI

For test purposes you can run testGUI app. It is GUI-app uses jGetFreeProxyList library and can show you that all work well.

![](https://sourceforge.net/p/jgetfreeproxylist/wiki/Home/attachment/testGUI.JPG)

### Git content

Git-repository contain two progects: jGetFreeProxyList and testGUI.
For your information you can see how possible to use jGetFreeProxyList in:

<pre>
trunk/jGetFreeProxyList/src/jGetFreeProxyList/jGetFreeProxyList.java main()
trunk/testGUI/src/testgui/MainForm.java jButtonStartActionPerformed()
</pre>





