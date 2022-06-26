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

### Getting start

Add jGetFreeProxyList.jar library to your Java progect and import it in code.

Firstly, you need to set handlers and create a instance of jGetFreeProxyList:


`some code`

`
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
`

In second, you have to run processes:

`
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
`

Of course, in GUI application it have to run in different thread. See [[How it use in GUI application]](https://sourceforge.net/p/jgetfreeproxylist/wiki/How%20it%20use%20in%20GUI%20application/) or testGUI source code in jGetFreeProxyList archive for more details.

### How to setting up

Simple example to setting up jGetFreeProxyList:

`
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
`







