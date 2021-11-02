* [Install the extension in development mode](https://github.com/NiceOpenSource/posttolemmy/wiki/Install-in-development-on-Mozilla-Firefox)
* The sources are immediatly editables and development mode reloads the extension after each modification, no need to click the 'Reload' button in 'about:debugging'
* To build the .zip/.xpi file use the web-ext npm package.
```bash
npm i -g web-ext
```
* Code your contributions then :
```bash
web-ext build
```
