## Quick start on Linux
### 1 Download & Install
The fastest way to get going on Linux is to add this (unofficial) [repository](http://software.opensuse.org/download.html?project=home%3Ap_conrad%3Acoins&package=namecoin) to your package manager.  To run namecoin without the QT interface, run namecoind.

~~You can also download and unpack the binary directly.~~ Binaries will be unavailable until we finish [overhauling our web infrastructure](https://dot-bit.org/forum/viewtopic.php?f=2&t=1482).  Until then you can use the above packages or [[build namecoin from source]].
```Shell
wget -O /tmp/namecoin.tgz http://broken`getconf LONG_BIT`.tgz
tar xfz /tmp/namecoin.tgz -C ~/usr/local/bin/
```
### 2 Add Config
Fill in the configuration:

```Shell
mkdir -p ~/.namecoin \
&& echo "rpcuser=`whoami`" >> ~/.namecoin/namecoin.conf \
&& echo "rpcpassword=`openssl rand -hex 30`" >> ~/.namecoin/namecoin.conf \
&& echo "rpcport=8336" >> ~/.namecoin/namecoin.conf
```

### 3 Run Namecoin

`namecoind -daemon`

***
## Detailed Instructions Linux
### 1 Download

~~[Download](http://dot-bit.org) namecoin from the homepage and extract the archive~~  Binaries will be unavailable until we finish [overhauling our web infrastructure](https://dot-bit.org/forum/viewtopic.php?f=2&t=1482).  Until then you can use the above packages or [[build namecoin from source]].

### 2 Configuration
Start namecoind to create the config folder: 

<table>
<th>Executing Namecoind<th>
<tr><td>Windows</td><td>Open a command prompt, switch to the directory of the extracted file and type
namecoind</td>
</tr>
<tr>
<td>Linux</td><td>Open a terminal (Ctrl+Alt+T in many desktop environments) and type
`namecoind`, if you did not install using a package manager switch to the directory of the extracted file before typing `namecoind`.  If you do not have desktop environment type `namecoind -deamon`.</td>
</tr>
</table>

It will tell you where to create the "namecoin.conf" file:

```Shell
Warning: To use namecoind, you must set rpcpassword=<password>
in the configuration file: /home/user/.namecoin/namecoin.conf
If the file does not exist, create it with owner-readable-only file permissions.
```
<table>
<th>Configuration File Location</th>
<tr>
<td>Windows</td><td>%APPDATA%\namecoin</td>
</tr>
<tr>
<td>Linux</td><td>~/.namecoin</td>
</tr>
</table>

Populate a file "namecoin.conf" with at least these lines: 

```
rpcuser=your_user
rpcpassword=your_pass
rpcport=8336
```

Replace your_user and your_pass with any values of your choosing.

### 3 Usage
After creating the configuration file re/start namecoind. Namecoin runs in the background and will fetch the blockchain (which can take several hours).  
#### Tips:
* If you are running Namecoind as a daemon server process we recommend a minimum of 512MB of RAM.
* Forward port `8334` (note the **4**) to your machine to maximize your download speed.
* You can check on the progress of the download using the namecoin getinfo command and comparing the 'blocks' value to the [current total number of blocks.](http://explorer.dot-bit.org/stats/block_count.txt).
* If you want to run namecoind as a deamon by default (and skip the -deamon flag) add `daemon=1` to your namecoin.conf file: `echo "daemon=1" >> ~/.namecoin/namecoin.conf`

#### Important Commands

<table>
<th>Command</th><th>Description</th>
<tr>
<td>namecoind</td><td>Start Namecoin daemon</td>
</tr>
<tr>
<td>namecoind help</td><td>Show all available commands</td>
</tr>
<tr>
<td>namecoind getinfo</td><td> 	Show various information. blocks value should match the current block count ((152367))[http://explorer.dot-bit.org/stats/block_count.txt]</td>
</tr>
<tr>
<td>namecoind listreceivedbyaddress 0 true</td><td>List your Namecoin address on which you can receive Namecoins </td>
</tr>
<tr>
<td>namecoind getnewaddress</td><td>Create a new Namecoin address </td>
</tr>
<tr>
<td>namecoind name_new d/foobar</td><td>Reserve a domain name. See [this page](http://dot-bit.org/HowToRegisterAndConfigureBitDomains) for detailed instructions on how to register a domain.</td>
</tr>
</table>