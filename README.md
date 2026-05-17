This is a patched version of the [old nmap script](https://svn.nmap.org/nmap-exp/calderon/scripts/http-tomcat-brute.nse), that makes it compatible with modern nmap versions (tested on nmap v7.95).

## Usage: 
place the scripts in your nmap scripts directory (default):
- `/usr/share/nmap/scripts` on Linux, 
- `C:\Program Files (x86)\Nmap\scripts` on Windows.
After that enter `nmap --script-updatedb` (with sudo rights on Linux or Administrator rights on Windows); now you should be able to use the script.

### [old nmap script](https://svn.nmap.org/nmap-exp/calderon/scripts/http-tomcat-brute.nse)
```
---
-- @usage
-- ./nmap --script http-tomcat-brute --script-args 'http-tomcat-brute.hostname=192.168.1.105,http-tomcat-brute.threads=8' 192.168.1.105
--
-- @output
-- PORT   STATE SERVICE REASON
-- 8180/tcp open  unknown syn-ack
-- | http-tomcat-brute: 
-- |   Accounts
-- |     tomcat:tomcat => Login correct
-- |   Statistics
-- |_    Perfomed 15 guesses in 1 seconds, average tps: 15
--
--
-- @args http-tomcat-brute.uri Uri pointing to protected admin section. Default: /manager/html
-- @args http-tomcat-brute.hostname Sets hostname header.
-- @args http-tomcat-brute.threads Sets number of concurrent threads. Default: 3
--
-- Other useful arguments when using this script are:
-- * http.useragent = String - User Agent used in HTTP requests
-- * brute.firstonly = Boolean - Stop attack when the first credentials are found
-- * brute.mode = user/creds/pass - Username password iterator
-- * passdb = String - Path to password list 
-- * userdb = String - Path to user list 
--
author = "Paulino Calderon"

license = "Same as Nmap--See http://nmap.org/book/man-legal.html"
```
