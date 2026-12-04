# Chapel Live

A bilingual English/Spanish, presenter-controlled slide viewer published with GitHub Pages from `main`.

## Uploading photos

In **Upload slides**, choose JPEG, iPhone HEIC/HEIF, PNG or WebP photos. iPhone HEIC photos are accepted and converted automatically to JPEG on the device before uploading—no manual export is needed. A **Converting / Convirtiendo** message appears while processing. Keep the page open; if conversion fails, use **Upload selected slides** to retry or select another photo.

The browser first tries native image decoding. When HEIC/HEIF decoding is unavailable, it loads the pinned `heic2any@0.0.4` decoder from jsDelivr. An internet connection is required to load this fallback. Photos are processed locally, not sent to a conversion service. Converted photos are resized to a maximum 1920-pixel long side and encoded as JPEG at quality 0.82; transparent areas become white. Existing JPEG uploads remain unchanged. For multi-image HEIC containers, the first decoded image is used. Some HEIC variants may not decode; try another photo or export that photo as JPEG if retrying fails.

JPEG is the only uploaded slide format. Limits remain **100 slides**, **100 MB per deck**, and **25 MB per selected slide** (under 10 MB recommended). Limits are checked both before conversion and on the resulting upload bytes. The selected order is preserved.

## Existing presentation and publishing flow

The presenter PIN flow, MQTT synchronization, GitHub REST upload key flow, `slides.json` manifest publishing, saved-deck reset, upload progress and single-page layout remain in place. The PIN is only a casual gate; never share the upload key with the audience. No decoder receives the key. The page includes `noindex,nofollow`. GitHub Pages normally republishes changes within about 1–3 minutes.
