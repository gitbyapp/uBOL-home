# Popup filtering strength slider

This branch updates the Chromium popup with four labeled filtering modes, keyboard navigation, and pointer drag and snap. The header shows the extension name above the active hostname. Create a custom filter sits above Remove a custom filter. Optimal and Complete describe their filtering scope and behavior. Mode descriptions and error feedback appear in the popup. The existing host-permission and service-worker interfaces remain in use.

## Try the Chromium build

In Chrome, open chrome://extensions, enable Developer mode, and load the repository's chromium folder unpacked. Open a website, select the uBO Lite icon, and use Tab to reach the slider. Use the arrow keys, Home, and End to select a mode.

The [source patch](popup-strength-slider.patch) targets gorhill/uBlock at revision 54cb148b81c3e5300ea5aa412fe44ae9fb7162f2. [The upstream issue comment](https://github.com/uBlockOrigin/uBOL-home/issues/654#issuecomment-7360155397) links to the screenshots and review package. Manual Narrator, NVDA, and Safari VoiceOver testing remains open.
