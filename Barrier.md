## Prerequisites

The following video on YouTube is useful: 
* Name: Barrier KVM is an open source software for sharing your mouse and keyboard with multiple machines.
* Url: https://www.youtube.com/watch?v=qpf2VbsGPfA

Make sure both computers are on the same Wi-fi network.

---

## Steps to setup Barrier on secondary computer (Windows)

#. Stop Barrier on the server machine.

#. Install Barrier app from GitHub: https://github.com/debauchee/barrier/releases

#. In the Setup Barrier wizard select the Client option.

#. Select _No_ when asked "Do you want to enable auto-config and install Bonjour?".

#. Make sure the _Client (user another computer's mouse and keyboard)_ checkbox is checked.

#. Enter the server's IP. e.g.: 192.168.1.38

#. Start Barrier on the server

#. Click Start on the client machine

#. You'll get a _Security question_ dialog window asking _Do you trust this fingerprint?_. In the dialog window a SHA256 _fingerprint_ will be shown (something like `C2:FB:38:8B:C1:B8:FE:E1:...`). This should be the same SHA256 fingerprint shown on Barrier on the Server machine. Click Yes.

#. On the server machine, click _Configure Server..._ then in the _Server Configuration_ window that appears drag a computer icon to the grid, then double click on the computer icon to open the _Screen Settings_ window. In the _Screen name_ box type the name of the client machine (you can see the client's computer name in Barrier's _Screen name_ below the _Client_ checkbox). Click OK to close the Screen Settings window. Click OK to save and close the Server Configuration window.

#. Click the Reload button on the server machine.

#. Click the Reload button on the client machine.

Ideally that's all that is needed. I followed those steps in a new Windows laptop and that worked.

---

## Barrier as a Host on a Windows machine (using Terminals with GitForWindows (GitBash) installed

If `~/AppData/Local/Barrier/SSL/Barrier.pem` does not exist then you'll need to create it 

```sh
fma ~/AppData/Local/Barrier $ cd ~/AppData/Local/Barrier/SSL/
fma ~/AppData/Local/Barrier/SSL $
fma ~/AppData/Local/Barrier/SSL $
fma ~/AppData/Local/Barrier/SSL $ openssl req -x509 -nodes -days 365 -subj //CN=Barrier -newkey rsa:2048 -keyout Barrier.pem -out Barrier.pem
fma ~/AppData/Local/Barrier/SSL $
fma ~/AppData/Local/Barrier/SSL $ mkdir Fingerprints
fma ~/AppData/Local/Barrier/SSL $ 
fma ~/AppData/Local/Barrier/SSL $ openssl x509 -fingerprint -sha1 -noout -in Barrier.pem > Fingerprints/Local.txt
fma ~/AppData/Local/Barrier/SSL $ 
fma ~/AppData/Local/Barrier/SSL $ 
```

You might get the following message when starting Barrier as a host

```
barriers.exe: no configuration available
```

Then save the configuration to `C:/Program Files/Barrier/bconfig.sgc`

Such .config file looks like the following:

```
section: screens
	LAPTOP-OJ87DD9J:
		halfDuplexCapsLock = false
		halfDuplexNumLock = false
		halfDuplexScrollLock = false
		xtestIsXineramaUnaware = false
		preserveFocus = false
		switchCorners = none 
		switchCornerSize = 0
	JAMESs-Air:
		halfDuplexCapsLock = false
		halfDuplexNumLock = false
		halfDuplexScrollLock = false
		xtestIsXineramaUnaware = false
		preserveFocus = false
		switchCorners = none 
		switchCornerSize = 0
	G986532-W10:
		halfDuplexCapsLock = false
		halfDuplexNumLock = false
		halfDuplexScrollLock = false
		xtestIsXineramaUnaware = false
		preserveFocus = false
		switchCorners = none 
		switchCornerSize = 0
end

section: aliases
end

section: links
	LAPTOP-OJ87DD9J:
		right = FERNANDOs-Air
	JAMEs-Air:
		right = F863665-W10
		left = LAPTOP-5IF4DCJ9
	G986532-W10:
		left = FERNANDOs-Air
end

section: options
	relativeMouseMoves = false
	screenSaverSync = true
	win32KeepForeground = false
	clipboardSharing = true
	switchCorners = none 
	switchCornerSize = 0
end
```