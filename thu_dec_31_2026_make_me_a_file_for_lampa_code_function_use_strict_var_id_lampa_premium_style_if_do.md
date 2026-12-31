# make me a file for Lampa
code:
(function () {
'use strict';

var id = 'lampa-premium-style';
if (do…

**User:** @bbbbnfhfbrvfv

## @bbbbnfhfbrvfv

make me a file for Lampa
code:
(function () {
'use strict';

var id = 'lampa-premium-style';
if (document.getElementById(id)) return;

var css = `
:root {
  --premium-accent: #a78bfa;
}
body {
  background: #090b12 !important;
}
.head, .menu, .settings, .selectbox {
  background: #111522 !important;
}
.card__view {
  border-radius: 12px;
  overflow: hidden;
  transition: transform .15s ease;
}
.card.focus .card__view {
  outline: 2px solid var(--premium-accent);
  outline-offset: 2px;
  box-shadow: 0 0 12px #a78bfa55;
}
.menu__item.focus,
.settings-param.focus {
  color: var(--premium-accent) !important;
}
.menu__item, .settings-param {
  border-radius: 10px;
}
`;

var style = document.createElement('style');
style.id = id;
style.textContent = css;
document.head.appendChild(style);
document.body.classList.add('lampa-premium');
})();

## Copilot

Created the Lampa style file: [lampa-premium-style.js](file:///root/lampa-premium-style.js).

## @bbbbnfhfbrvfv

make this for https://cub.red/plugins/

## Copilot

Updated the file as a Lampa-loadable plugin; it waits for the app to be ready before applying the style: [lampa-premium-style.js](file:///root/lampa-premium-style.js).

I couldn’t reach `cub.red` to verify its catalog submission format, so this is ready-to-load JavaScript, not published to the site.

## @bbbbnfhfbrvfv

give me link for this cite https://cub.red/plugins/

## Copilot

The plugin file is [here](file:///root/lampa-premium-style.js). The site is [cub.red/plugins](https://cub.red/plugins/); the file isn’t hosted there, so it doesn’t yet have a public URL.
