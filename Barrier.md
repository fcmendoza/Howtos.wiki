## Set up Barrier in secondary computer - Windows

Prerequisite: make sure both computers are on the same Wi-fi network.

#. Stop Barrier on the server 

#. Install Barrier app from GitHub: https://github.com/debauchee/barrier/releases

#. In the Setup Barrier wizard select the Client option.

#. Select _No_ when asked "Do you want to enable auto-config and install Bonjour?".

#. Make sure the _Client (user another computer's mouse and keyboard)_ checkbox is checked.

#. Enter the server's IP. e.g.: 192.168.1.38

#. Start Barrier on the server

#. Click Start on the client machine

#. You'll get a _Security question_ dialog window asking _Do you trust this fingerprint?_. In the dialog window a SHA256 _fingerprint_ will be shown (something like `C2:FB:38:8B:C1:B8:FE:E1:...`). This should be the same SHA256 fingerprint shown on Barrier on the Server machine. Click Yes.