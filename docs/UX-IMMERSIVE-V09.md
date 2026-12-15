# Immersive Winter Journey — V0.9
Status: local preview, not production release. Based on exact V0.8 ZIP.
 
## Implemented
- Preserved both original author portraits, typography and theme controls. Gentle hero reveal and photo drift; atmosphere link to Stories; active section navigation and button feedback.
- Four-stage graphics retained with individual animation; one card disclosure, mobile scene adjacent to selected stage (no forced scroll). Existing expanded descriptions retained.
- Cinematic photo interlude (editorial text, not an Alexander quotation; generic travel photo explicitly labeled), optional reflection choices (no data submission or storage).
- Interactive venue photo tour (five views), compact swipeable nature gallery, separate grouped photo viewer (5 venue / 7 nature).
- Three planned hikes with distinct original schematic SVG illustrations and optional descriptions, no incorrect photo/location assignments.
- One video player with three story selections, explicit playback only, old clip stopped and unloaded on selection, playback pauses outside viewport. No automatic music or scroll hijacking.
- Final invitation and preliminary dates retained; no production booking or automatic registration added.
 
## QA
Chromium set_content with split HTML and real local image bytes encoded as data URLs, reduced-motion enabled, real pointer clicks at 320/390/1440 px: PASS all targeted assertions (stage open/collapse/next, mobile adjacency, five venue choices, grouped photo viewers, nature scrolling, stories selection and absent video src before play, reflection, theme, booking dialog, motion control). 23 image elements including thumbnails/repeated photos decoded per viewport; no horizontal overflow or page JS errors. Separate browser playback test uses actual MP4 bytes as data URLs through the same play button: all 3 clips advance beyond 0.1s; no full-duration or real-device playback certification. ZIP CRC, 17 WebP decodes, 30 local resource references and all standalone base64 fields pass.
 
390 px page height 9,739 CSS px vs previous reported V0.8 11,627 (~16.2% reduction, not 20–30% target); 320 px 10,462, desktop 10,629. Split package 17.62 MB including 3 original MP4; HTML 95 KB, 17 WebP total 2.94 MB. Standalone preview 24.93 MB because all media embedded. Actual initial network transfer and hosted mobile/desktop testing unmeasured; video files deferred until explicit click in split package. No production changes. Asset permission, verified winter route photos, dates/tariffs/inclusions, messenger handoff and release domain remain open.
ZIP SHA256 9728cd88d03610c808c790ae17387b84bcad44a06cb9ef463f15eaedccd1003f.
Code and media package local only; report committed to public preview branch.