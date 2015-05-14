1. Log in to your xway, wether it is through http://home.xway and opening the terminal app or through `ssh root@home.xway`.
2. Type: 
```bash
npm -g install xy-dashboard
service dashboard stop
service dashboard start
```
Done!

It is expected to be a feature of following releases to do this automatically for you by just pressing a button or automatically with each new release.

### Common problems
* Folders in config.json are not created after installation, due to `.gitignore`. To fix this go to xy-dashboard folder (most probably in `/lib/node_modules/xy-dashboard` or `/usr/lib/node_modules/xy-dashboard` and run `mkdir sandbox; mkdir tmp`.

Written with <3 by Jesús Darío, co-founder of netBeast.