Lets say you have an app using pow at http://mygreatapp.dev
To allow access publicly using localtunnel you can do the following.

1. Install localtunnel
  * ```npm install -g localtunnel```
2. Add localtunnel.me as a external domain for pow
  * ```echo "export POW_EXT_DOMAINS=localtunnel.me" > ~/.powconfig```
  * Kill the pow process ```killall pow```
3. Open a tunnel with a subdomain matching your pow subdomain
  * ```lt --port 80 --subdomain mygreatapp```
4. Visit https://mygreatapp.localtunnel.me