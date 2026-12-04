# Chapel Live

An English-only, presenter-controlled slide viewer published with GitHub Pages from `main`.

## Uploading photos

In **Upload slides**, choose JPEG, iPhone HEIC/HEIF, PNG or WebP photos. iPhone HEIC photos are accepted and converted automatically to JPEG on the device before uploading—no manual export is needed. A **Converting** message appears while processing. Keep the page open; if conversion fails, use **Upload selected slides** to retry or select another photo.

The browser first tries native image decoding. When HEIC/HEIF decoding is unavailable, it loads the pinned `heic2any@0.0.4` decoder from jsDelivr. An internet connection is required to load this fallback. Photos are processed locally, not sent to a conversion service. Converted photos are resized to a maximum 1920-pixel long side and encoded as JPEG at quality 0.82; transparent areas become white. Existing JPEG uploads remain unchanged. For multi-image HEIC containers, the first decoded image is used. Some HEIC variants may not decode; try another photo or export that photo as JPEG if retrying fails.

JPEG is the only uploaded slide format. Limits remain **100 slides**, **100 MB per deck**, and **25 MB per selected slide** (under 10 MB recommended). Limits are checked both before conversion and on the resulting upload bytes. The selected order is preserved.

## Existing presentation and publishing flow

The presenter PIN flow, MQTT synchronization, GitHub REST upload key flow, `slides.json` manifest publishing, saved-deck reset, upload progress and single-page layout remain in place. The PIN is only a casual gate; never share the upload key with the audience. No decoder receives the key. The page includes `noindex,nofollow`. GitHub Pages normally republishes changes within about 1–3 minutes.

## YouTube video slides

On the presenter screen open **Edit deck**, paste a YouTube video URL, optionally enter its title, and choose **Add video**. Standard watch, youtu.be, Shorts, live and embed video links are accepted; playlists without a video ID are not. Use Up, Down and Delete to arrange images and videos together. These changes are a draft: **Save deck** publishes them with the existing upload key; **Discard draft** leaves the published deck alone. Wait for GitHub Pages to finish deploying before presenting. Uploading photos still replaces the deck, so upload photos first and then insert videos.

The manifest stores video entries as `{"type":"video","youtubeId":"M7lc1UVf-VE","title":"YouTube API demo"}`. Video slides count toward the 100-slide limit but upload no media bytes. The 100 MB photo limit and HEIC conversion are unchanged. Editing the order preserves referenced current image files.

The presenter sees the same embedded YouTube player and has **Play**, **Pause** and **Restart** controls. Playback state and restart/seek positions travel on the existing MQTT state channel; a late joiner receives the current position. This is best-effort synchronization, not frame-accurate playback: network delays, buffering and ads can make screens differ. Use one presenter and keep it foregrounded.

Audience members may need to tap **Tap to enable video** once to allow video and sound. The app keeps the player across slide changes, but Safari or another browser can ask again after backgrounding or changing its autoplay policy. If a browser blocks playback again, the prompt returns. Internet access to YouTube and the public MQTT brokers is required. YouTube ads may appear, owners may remove videos, and some owners disallow embedding; those slides show a friendly message. The upload key is never sent to YouTube. No captions or speed controls are added.

### Safe temporary testing

Use a unique room query plus `test=1` on both presenter and audience URLs, for example `?room=chapel-test-unique-name&test=1`. This opt-in mode only works outside the normal room. **Save deck** then applies a temporary in-memory deck and sends it only to that test room; it does not write slides.json or upload files. Both tabs must retain test=1 (the normal join QR deliberately does not carry it). Close the tabs when done; no repository test files need cleanup. Do not use Upload slides or Reset while testing: those existing actions still publish real decks. The PIN remains a casual gate, and rooms use a public broker, not private authentication.

### iPhone check

Open an audience link in Safari, tap to enable video, then verify sound, Play/Pause/Restart, image-to-video transitions and a second video. Check portrait and landscape, then background and reopen Safari and use Resync if needed. Test the actual chapel clips beforehand, including any ads or embedding restrictions.

## Full screen on iPhone and other browsers

**Full screen** immediately hides Chapel Live's header, footer and presenter panel. Use the small **×** in the top-right safe area to exit, or Escape on a keyboard. Supported browsers also enter native full screen. If the native request is unavailable or denied, the immersive app layout stays active without an alert. Safari's own address bar cannot be hidden by a webpage.

On iPhone/iPad Safari, a small dismissible Add to Home Screen tip is shown at most once per browser storage. It is never a modal. When launched from the Home Screen (standalone mode), the tip is suppressed; Apple web-app metadata and safe-area insets keep content and the exit control clear of the notch and home indicator. The page remains a single index.html; no service worker or offline video caching is added.

## Presenter swipe navigation

Swipe left for the next slide and right for the previous slide, in normal or immersive presenter view. On video slides, swipe within the narrow chevron-marked areas along either screen edge; the YouTube player itself keeps its own touch controls. The exit corner and buttons are excluded. A swipe must travel at least 50 pixels, be predominantly horizontal, and finish within 1.2 seconds, so small taps and vertical scrolling do not navigate. Mouse drags work in the same slide areas. Left/right arrow keys and the existing buttons continue to work. Audience gestures never change the shared slide.

Live viewer counts are best-effort on free public MQTT brokers: audience tabs heartbeat every 10 seconds, expire after 40 seconds, and may be delayed by mobile sleep or network loss.
