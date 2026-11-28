# zr-music-relay

A one-page YouTube player relay for a FiveM phone's Music app. YouTube rejects embeds from FiveM NUI pages
(error 153, the `cfx-nui-*` address is not a real website), so the phone loads this page in an iframe and controls
the player through `postMessage`. Only `https://cfx-nui-*` parent pages are accepted. No data is stored or sent anywhere.
