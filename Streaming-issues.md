# Troubleshooting streaming issues

## Inspect your stream
Validate your HLS manifest/stream using:
- [DASH-IF's DASH Validator](https://conformance.dashif.org/) (MPEG-DASH only)
- [THEOplayer inspectstream tool](http://inspectstream.theoplayer.com/) (HLS only)
- [Akamai legacy test site](https://players.akamai.com/legacy_site/)

## Test your stream
Test HLS or MPEG-DASH playback using:
- [DASH-IF's reference player](https://reference.dashif.org/dash.js/nightly/samples/dash-if-reference-player/index.html) (MPEG-DASH only)
  *([source](https://github.com/Dash-Industry-Forum/dash.js))*
- [THEOplayer](https://demo.theoplayer.com/test-your-stream-with-statistics)
  *([source](https://github.com/THEOplayer))*
- [Shaka Player](https://shaka-player-demo.appspot.com/demo/#panel=CUSTOM%20CONTENT)
  *([source](https://github.com/google/shaka-player))*
- [BitMovin Player](https://bitmovin.com/demos/stream-test)
- [Akamai's player](https://players.akamai.com/players/dashjs)
  *([source](https://github.com/Dash-Industry-Forum/dash.js))*
- [Flowplayer](https://flowplayer.com/developers/tools/stream-tester)
  *([source](https://github.com/flowplayer/flowplayer))*
- [JW Player](https://www.jwplayer.com/developers/stream-tester/)
  *([source](https://github.com/jwplayer/jwplayer))*


## Test other streams
Sometimes you would simply like to test how other streams perform on the same player:
- [Flussonic playback test streams](https://flussonic.com/doc/video-playback/dash-playback)
- [ITEC's DASH dataset](http://ftp.itec.aau.at/datasets/mmsys12/BigBuckBunny/)