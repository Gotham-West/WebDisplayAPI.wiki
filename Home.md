# How We Use WebDisplayAPI
***
Gotham West Studios uses [OnTime](https://github.com/cpvalente/ontime) to display countdowns to talent in our studio. Over the years, we've changed the ways this is displayed, but at the simplest form, a Raspberry Pi is connected to a talent monitor and/or teleprompter.

The Control Room manages what's displayed to the talent but a StreamDeck connected to a [different] Raspberry Pi running [Bitfocus Companion](https://github.com/bitfocus/companion). Buttons in Companion are programmed with the OnTime URLs.

### tl;dr
We are running two different Raspberry Pis. One runs Bitfocus Companion. Another runs OnTime and WebDisplayAPI (these _can_ be different RPis).

# Our Companion Configuration
***
If you'd like to copy our implementation, here's how we setup buttons in Companion:
* Create a new button.
* Set the "Press actions" to Internal > System: Run shell path (local)
* Add the following command to "Path (supports variables in path)":
`wget --no-check-certificate --quiet \   --method POST \   --timeout=0 \   --header 'Content-Type: application/json' \   --body-data '{     "url": "http://ontime.local:4001/timer" }' \    'http://ontime.local:5000/open-url'`

From the above, you'll see two different URLs that you may want to customize based on your needs.
`{     "url": "http://ontime.local:4001/timer" }`
This is the URL we're loading into a Chromium window. This can be any website or webpage you'd like. 
`'http://ontime.local:5000/open-url'`
This is the URL of WebDisplayAPI. 

# Alternative Companion Configuration
***
BitFocus Companion also offers a *Generic HTTP Requests Module* Connection ["Module"]. This option always works, and can also be easier to understand and cleaner.

* In the Connections tab, under "Add connection" choose "Generic: HTTP Requests".
* Label the "http configuration" to WebDisplayAPI (or your own preference).
* Set the Base URL to the API URL (For example: http://ontime.local:5000/open-url).
* Add a new button in the Buttons tab.
* In Press actions, select the connection you just added.
* Set "Body" to:
`{"url": "http://ontime.local:4001/timer"}`
[Replace the URL with the page you want to load]
* URI and header input can be left blank. Content Type should be "application/json". JSON Response Data Variable can be set to "None".