# Karamel

**Important:** For the extension to work, you must be logged into reddit.com (due to recent Reddit changes).

**Karamel** is an open-source extension that adds Reddit comments to any YouTube videos you watch.

[**Download for Chrome**](https://chrome.google.com/webstore/detail/halllmdjninjohpckldgkaolbhgkfnpe)
[**Download for Firefox**](https://addons.mozilla.org/en-US/firefox/addon/karamel/)

[Changelog](https://github.com/odensc/karamel/blob/master/CHANGELOG.md)

_Contributions welcome! If you have any questions related to development, a bug report, or feature request - feel free to create a new issue!_

## Dev Setup

Requires **node v8** currently as we use some older libraries.

```bash
npm install
# set BROWSER to chrome or firefox
BROWSER=chrome npm start
```

Then load the `dist` folder as an unpacked extension.

## Build

```bash
BROWSER=firefox npm run build
BROWSER=firefox ./package.sh
```
