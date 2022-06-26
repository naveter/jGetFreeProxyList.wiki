In this chapter we will talk about javax.swing.JFrame application.

Firstly, you have to create jGetFreeProxyList instance and set up handlers:

<pre>
// Initialize jGetFreeProxyList object
final private jGetFreeProxyList jGetFreeProxyList = new jGetFreeProxyList(
    new jGetFreeProxyListListener(){
        public void process(int getProxyPerc, int testProxyPerc){

        }

        public void done(ArrayList<ProxyItem> testedProxies, WorkErrors errors){

        }
    }
);
</pre>

Now, you must define handlers for actions that run work of jGetFreeProxyList. Imagine, button "Run jGetFreeProxyList" when is performed has next handler:

<pre>
private void jButtonStartActionPerformed(java.awt.event.ActionEvent evt) {

    // Block Start button

    // Set up your own settings.

    // Do it asynchronously
    SwingWorker worker = new SwingWorker<Integer, Integer>() {

        @Override
        protected Integer doInBackground() throws Exception {

            try {
                jGetFreeProxyList.run();
            }
            catch(Exception e) {
                // Have to call to stop other processes
                jGetFreeProxyList.shutdown();

                // Print error in stdout
            }

            return 42;
        }

    };
    worker.execute();

}     
</pre>

And button "Stop jGetFreeProxyList" can has next handler:

<pre>
private void jButtonStopActionPerformed(java.awt.event.ActionEvent evt) {                           
    // Some actions to prepare interface

    // Do it asynchronously
    SwingWorker worker = new SwingWorker<Integer, Integer>() {
        @Override
        protected Integer doInBackground() throws Exception {
            jGetFreeProxyList.stop();

            // We dont know exactly when all work threads will stop.
            // Make suggestion it equal TimeOut * 3 sec.
            Thread.sleep(Settings.URLConnectionTimeOut * 3 * 1000);

            // Do something else

            return 42;
        }

    };
    worker.execute();

}     
</pre>

That approach you can see in testGUI source code in jGetFreeProxyList archive.