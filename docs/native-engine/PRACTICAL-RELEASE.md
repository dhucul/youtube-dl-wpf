# Practical native downloader release

Version 1.1.9 includes native engine 0.228.2 and packages the 15 fixes from the engineering audit.

## 1.1.9 reliability corrections

- Progressive downloads validate the response status before publishing media and require a strong validator before appending to partial files.
- Settings and history can recover from oversized primary stores. Both writers check the serialized size before replacing either copy. Literal credentials beginning with the storage prefix are encrypted on save.
- The queue coalesces numeric progress updates, reports provider cancellation as a failure and suppresses late failure notifications for removed jobs. Batch import checks the size of the file it opened.
- HLS handles the final legal sequence number, validates integer target durations, recognizes I-frame-only playlists and avoids unnecessary timestamp calculations and allocations.

The patched checkout passed 3,714 core engine checks, 210 application checks, 55 audit checks and 21 additional FFmpeg cases.

## 1.1.8 runtime-audit corrections (2026-10-27)

Saved settings and download history protect credentials, proxies, headers and history links with Windows DPAPI. A single value protected for another Windows account or machine previously made the whole file unreadable: history loaded empty and the next completed download replaced both `history.json` and its backup, while settings silently reset to defaults. Each protected value is now recovered on its own. A value that cannot be decrypted is cleared and reported at startup, and every other setting or history entry is kept. A file that cannot be read at all is copied aside as `*.unreadable-<timestamp>` before a later save replaces it.

Paused and canceled queued runs previously stayed in the 20,000-entry scheduler until a worker drained them. Because waiting workers can hold every slot, repeated Pause All / Start All on a large queue could fill the scheduler and mark items failed. Pending runs are now removed from the schedule as soon as they are paused or canceled, so the schedule never holds more than one run per queued item. Items removed while downloading still record their finished files in history, but no longer announce completion.

After stopping ffmpeg, ffprobe or a configured exec command, cleanup waits up to five seconds for the process and its output. If that wait expired, its timeout previously replaced the cancellation or the original error, so a pause during processing could report "The operation has timed out". The wait is now best effort at all eleven engine sites and the original outcome propagates.

Other corrections:

- Preview and queue thumbnails decode by width only and keep their aspect ratio instead of being stretched to 512×512.
- A partial file whose last byte was written before an interruption is revalidated by requesting only that byte with its validator, instead of failing the past-the-end range request and restarting the whole transfer.
- The audio track of a separately downloaded video/audio pair now reports progress.
- A job waiting for another download that uses the same download archive logs the wait instead of appearing stalled. Archive-backed jobs still run one at a time.
- A configured ffmpeg folder is used without waiting for an in-progress managed ffmpeg installation.
- Closing the application stops waiting for downloads after 30 seconds; interrupted transfers resume from their partial files.

All 3,714 core engine checks and 210 application checks pass with zero build warnings or errors. The seven added checks cover per-value secret recovery for settings and history, preservation of unreadable history, bounded scheduling across 25 pause/resume cycles, removed-item completion, thumbnail aspect ratio and final-byte resume revalidation.

## 1.1.6 quality defaults

New downloads use unrestricted Best video, any codec, no frame-rate cap, automatic containers and Best audio. Best video compares resolution, frame rate and full bitrate. Best audio retains the default language and prefers available lossless sources. Pairing no longer lowers audio quality to keep the video container: mixed codecs can use Matroska while copying both streams. Audio extraction copies the source codec, including unusual PCM layouts, without silently re-encoding.

The former shipped MP3/192K preset migrates once when saved settings load. Explicit custom conversion choices remain available and later saves preserve them. Existing queued jobs retain their chosen options.

## Facebook static DASH correction (2026-10-19)

The reported [Facebook watch link](https://www.facebook.com/watch/?ref=saved&v=1354646356450882) returns a static DASH player to the application's browser profile. The previous progressive-only gate rejected it before examining its complete media files. The provider now reads the clear, single-period indexed MP4 video/audio tracks, retains their declared codecs, heights, bitrates and common timeline, and lets the existing selector and muxer copy the chosen tracks. HD/SD progressive choices remain available, including when a DASH player only supplies those fallbacks. CDN origins, selected video/asset identities, durations and renewal timelines are checked. Live, HLS, protected and separately segmented Facebook players remain outside this correction.

The link exposes ten ready formats without warnings. Fresh best video/audio, audio-only, HD and SD downloads succeed; all seven resulting main/retained files pass strict full decoding. Independently fetched original tracks match the retained files byte for byte. The combined output preserves all 560 coded video packets and 404 coded AAC packets. Presented audio matches the source samples; MP4 remuxing signals the final AAC frame's 126 padding samples outside its declared duration. All 42 Facebook contract/media checks and 204 application checks pass. The intermittent issuer-disposal race found in the earlier broader run is addressed below.

## Playback session disposal correction (2026-10-19)

A semaphore waiter can acquire its permit while cancellation races the previous holder's exit. The renewable playback session previously accessed its resource tables immediately afterward, allowing an admitted operation to report `ObjectDisposedException` when disposal cleared the tables. Cancellation/disposal checks and resource reads or commits now share the session state lock. In-flight authorization, renewal and manifest observation cancel consistently, including the interval between marking disposal and completing shutdown callbacks. Fresh calls after disposal still fail immediately, and the gate remains alive until admitted operations drain.

The original waiting case failed eight times in a 100-run reproduction. After the correction, all 10,000 focused session checks pass (1,000 repetitions of ten cases), including queued authorization, renewal and manifest observation and rejection of fresh calls after disposal. All 3,633 core engine checks, 204 application checks and the 42 Facebook contract/media checks pass. The reported Facebook link also completes a fresh best video/audio download with the corrected session implementation.

## HTTP cleanup and Facebook selection correction (2026-10-19)

HTTP playback now captures the canonical resource address before transfer and restores that saved address during cleanup. Canceled renewal and failed transport no longer consult a disposed authorization, so cleanup preserves the original exception. Canonical and effective redirect addresses remain distinct. Responses that arrive after caller cancellation are disposed before cancellation propagates.

Facebook HD/SD files now supply actual MP4 width, height, video/audio sample-entry codecs, frame-rate timing and file size before selection. The native reader requests box headers and the movie metadata only, including movie headers after the payload. It bounds the movie header to 8 MiB, the top-level box inventory to 64, aggregate reads to 8 MiB plus 64 KiB and CDN redirects to five. It validates byte ranges and stable available entity/size facts, rejects protected or malformed headers, and retains existing format/asset checks during renewal. No media helper is required for discovery. Variable-rate video exposes the maximum rate declared by its sample timing table for frame-rate limits.

The original HTTP cancellation reproduction now reports cancellation with or without lease disposal. On the reported Facebook player, Smallest selects the offered 380x286 AV1 track instead of the larger SD file; H.264 selects the complete 724x544 file, and explicit SD with a 30-fps cap selects the complete 476x358 file. All three fresh downloads pass strict full decoding. H.264 and SD outputs match independently fetched source bytes; the Smallest output preserves all 560 coded video packets and 404 AAC packets. All 3,657 core engine checks, 204 application checks and 60 Facebook contract/media checks pass. The current checks include 6,000 HTTP-flow repetitions, 10,000 issuer-session repetitions, and 18 added Facebook header/selection/renewal cases.

## Discovery handoff and unavailable alternatives correction (2026-10-19)

A second disposal race occurred when already admitted provider discovery reached the initial playback binding after disposal acquired the state lock. Binding and renewal snapshots now check the admitted operation's cancellation and disposal state under that lock. Renewal uses a stable initial-metadata snapshot and checks active-format state while disposal is excluded. Fresh calls after disposal retain their immediate failure behavior. A 10,000-scenario reproduction previously reported 1,165 disposal exceptions among 50,000 admitted reads; the corrected reproduction reports none. The initial-read and renewal regressions also pass 20,000 repeated scenarios.

An unavailable progressive metadata URL no longer blocks valid offered Facebook alternatives. HTTP 403, 404 and 410 omit the affected HD/SD file with a warning, while usable SD or clear static DASH remains selectable. If every file is unavailable, the original HTTP failure propagates. Cancellation, malformed/protected metadata and identity changes remain failures. A selected file disappearing during renewal is still rejected; unused progressive alternatives can disappear without interrupting a selected DASH track.

All 3,668 core engine checks, 204 application checks and 69 Facebook contract/media checks pass, with zero build warnings/errors. The nine added Facebook cases cover unavailable alternatives, exact-format rejection, renewal, cancellation and malformed metadata. A fresh best download of the reported watch link offers ten formats without warnings; its main and retained files pass strict full decoding. Retained tracks match the independent source bytes and the merged output preserves all 560 video and 404 AAC packets.

## Renewal proposal recovery and issuer handoff correction (2026-10-19)

Facebook identity pins now describe only the initial selectable inventory. A rejected renewal cannot introduce a new DASH timeline or asset pin that poisons a later valid proposal. Newly offered DASH alternatives remain outside a lease created from progressive-only playback; their unused timelines do not constrain that selected progressive file. An initially selected DASH inventory retains its exact timeline checks. Regression cases cover rejected asset changes, rejected MP4 fact changes, later-arriving rendition facts and successive unused DASH proposals, followed by successful recovery.

Shared renewal now rejects duplicate proposed media/caption URLs before changing any mapping, including collisions involving unused resources. Rejected proposals leave the accepted generation, canonical URLs and recovery identities intact, and a later unambiguous proposal can commit. In-flight authorization and renewal also normalize a nested issuer's disposal exception to cancellation when the admitted outer operation has been canceled or disposed. Fresh calls and unrelated issuer failures retain their existing errors; unrelated failures do not damage accepted playback state.

All 3,682 core engine checks, 204 application checks and 75 Facebook contract/media checks pass. Five issuer-handoff cases pass 1,000 repetitions each, and seven Facebook renewal cases pass 100 repetitions each, including shared concurrent renewal and cancellation of queued waiters. The Release build has zero warnings/errors. A controlled HTTP 403 on the reported public Facebook link triggers one fresh issuer read, then completes both track transfers. Its main and retained files pass strict full decoding; retained bytes match the independent sources, and the merged output preserves all 560 coded video and 404 AAC packets. This is an injected refusal test, not evidence of a naturally occurring CDN expiry.

## Expiry and silent Facebook playback correction (2026-10-19)

A stale failure now checks the current resource's expiry before reusing its generation. If that resource has reached the same five-second renewal margin used by normal authorization, renewal refreshes it even though another request previously advanced the generation. Accepted aliases and recovery identities survive failed refreshes. Four expiry/contract cases pass ten repetitions each, covering near expiry, actual elapsed expiry, refresh failure and recovery, and a changed complete-media contract.

Facebook's bounded MP4 probe now reports whether audio is present instead of requiring an audio track. Complete silent progressive movies and static DASH inventories without offered audio can download as video without inventing a soundtrack. Audio-only requests for these sources fail before media transfer or archive completion. A missing DASH audio track does not declare silence when another offered complete movie contains audio. The native probe requests identity content coding so its MP4 byte offsets cannot refer to a compressed representation. Protected/malformed metadata remains rejected.

Renewal identity checks and hosting-format matching now preserve `IsCompleteMedia`, which determines whether a selected video needs an additional audio track. Adding or removing that requirement during renewal is rejected before mappings change. Regression cases cover silent progressive/DASH playback, stable renewal, audio appearing/disappearing, mixed offers, compressed ranges and audio-only refusal. Six generated-media cases verify exact source bytes, full video decoding, renewal and archive repeats for silent movies and DASH files.

All 3,696 core engine checks, 204 application checks and 91 Facebook contract/media checks pass; Release builds have zero warnings/errors. A fresh download of the reported public link recovers from one controlled injected HTTP 403. All three files pass strict full decoding; retained tracks match independent source bytes and the merged output preserves all 560 coded video and 404 AAC packets. Silent-media coverage is fixture/generated-media evidence; the reported public clip contains audio.

## Complete playback selection and interrupted transfers (2026-10-19)

Automatic video selection now ranks complete playback choices when no separate audio partner exists and a complete alternative satisfies the request's constraints. A Facebook player offering a higher-resolution video-only DASH file without DASH audio can therefore use its complete HD/SD movie instead of failing after selection. Best/Smallest ranking applies to those usable choices. Explicit format IDs/selectors, video-only and audio-only requests retain their intent; codec and height constraints are never relaxed. When separate audio is available, the higher-quality video/audio pairing remains preferred. Complete silent sources retain their declared silence.

Ten planning cases cover quality ordering, height/codec restrictions, explicit selection, media roles, available audio partners and silence. A generated mixed Facebook offer verifies source-byte preservation, full decoding and archive repeat using the complete movie. Four additional generated-media lifecycle cases interrupt a real MP4 after a validated 512-byte prefix. Stable validators resume that prefix after a media refusal and renewal; changed validators restart the file, and absent validators restart without issuing a resume range. Every successful output matches all source bytes and fully decodes. Cancellation does not retry, renew, record the archive or report completion. No further renewal defect reproduced in these interrupted-transfer cases.

All 3,706 core engine checks, 204 application checks and 106 Facebook contract/media checks pass, with zero Release build warnings/errors. Five existing issuer-handoff cases also pass 1,000 repetitions each. A fresh download of the reported public link completes after one controlled injected HTTP 403; its three files fully decode, retained tracks match independent source bytes, and the merged output preserves all 560 coded video and 404 AAC packets. The interrupted-prefix cases use generated fixture media; the public-link refusal is explicitly injected.

## 1.1.5 reliability fixes

Queue and preview fixes keep progress reports ordered, reject errors from canceled requests, validate speed limits with the native parser, and preserve total hours in long durations and ETAs. Process deadlines and cancellation cover output-pipe drainage and descendants whose parent has exited.

Completion and recovery now coordinate with overlapping publishers before validating shared output files. Resume receipts tolerate short Windows sharing/delete-pending conflicts, honor cancellation and preserve read-only files. Recovery-test workers have bounded cleanup and descendant ownership. Media-test tool output uses explicit UTF-8 decoding, including under hidden Windows launchers.

## Retained 1.1.4 end-to-end checks

The current batch verifies 19 complete downloads and one expected silent-audio refusal through the native app adapter with the normal metadata and chapter settings enabled. Every successful job also verifies archive and no-overwrite repeats, unchanged output hashes and no duplicate completion callbacks. Public non-explicit adult-site samples are used; the silent sample must stop without publishing an MP3 or an archive record.

| Site | Current workflows |
| --- | --- |
| YouTube | Lowest/best quality, explicit VP9/Opus, MP3, and complete 720p/1080p sources, approximately 635 seconds for the longer source. |
| Facebook | Public HD, SD and MP3 downloads through common video/reel/watch link shapes. |
| XVideos | Complete video and MP3; canonical video identity remains stable when signed delivery URLs change. |
| XNXX | Complete video and MP3 with the same stable archive/no-overwrite identity behavior. |
| xHamster | Lowest/best HLS video and an expected, clear no-audio result for the silent clip. |
| Pornhub | Complete video and three consecutive MP3 workflows after refreshing anonymous issuer context on link renewal. |

The fixes stay within the simple downloader scope. XVideos/XNXX archive IDs and output IDs now use recognized selected-video page IDs, independent of signed CDN addresses, language host, slug or tracking query. A redirect to a different selected video is rejected, and unrelated generic identities retain their existing behavior. Archived videos can be skipped before opening their page or CDN. Unknown/unsupported URL shapes keep ordinary generic handling.

HLS/DASH audio verification now checks for an actual audio stream before requesting a decoded audio map. A silent source reports that it has no audio track and publishes no fabricated/empty audio. Pornhub renewal can discard the rejected anonymous issuer context's routing cookies and begin fresh public navigation; selected-resource identity checks, concurrency control and retry limits remain in force. No saved account/profile is inspected.

All 62 reference/source/output files pass strict full decoding, and 52 independent coded-packet or decoded-audio comparisons pass. Publisher reference files from earlier independent fetches are reused after verifying their exact hashes; YouTube retained tracks are compared independently with the processed output. The final Pornhub repeat run recovered from 3 real CDN expiry responses. Earlier failed probes are retained. The final Pornhub context change was tested afterward with video and three MP3 jobs; the unaffected site's successful cases retain their prior candidate hashes. The end-to-end report records the tested binary for each workflow rather than presenting the entire batch as a single uninterrupted all-green run.

## YouTube quality fixes

The downloader preserves the observed browser's codec capabilities, playback cookie and outgoing contexts. Selected dimensions and playback clocks are applied without discarding unknown client fields. Server context removals remain removed until a new session is established. Captured state and proof tokens stay out of serialized reports.

Audio selection now respects the session's advertised codecs and channel layouts. Unsupported surround tracks no longer displace usable stereo. DRC, voice boost and language selection follow the chosen audio track, and voice-boost renditions retain distinct IDs through session binding/renewal. Opaque legacy tags remain preserved when their optional metadata cannot be decoded.

Preview analysis reads the web inventory without starting playback or switching to mobile-client format IDs. It labels deferred choices “Checked on download”; fresh playback permissions and links are acquired during downloading. Restricted and missing formats remain unavailable. The public mobile fallback retains its narrower WebM limitation; browser/permission failures and some mobile high-frame-rate formats can still be unavailable. Universal YouTube format support is not claimed.

The preceding 1.1.1 release verified six actual native app preview/download/archive workflows: best and lowest quality, explicit VP9/Opus, MP3, and automatic 720p and 1080p. Both high-resolution workflows save the complete approximately 634-second source at the requested height. Earlier failing probes remain recorded separately. Fresh short browser-profile locations were used after deeply nested test locations caused acquisition failures; the normal app profile location is already short.

## Common adult-site checks

| Site | Result |
| --- | --- |
| XVideos | Complete publisher-marked non-explicit sample, approximately 1,883 seconds; native preview, download, archive repeat, strict full decode and independent publisher-byte comparison pass. |
| XNXX | Complete publisher-marked non-explicit sample, approximately 667 seconds; the same checks pass. |
| xHamster | Native decoding of seven address versions and wrapped path segments. Complete publisher-listed SFW clip, approximately 22 seconds, passes best/lowest HLS download, archive/no-overwrite, full decode and independent publisher-byte comparison. The sample has no audio; no synthetic audio is added. Direct MP4 alternatives returned 403 and remain fallbacks. |
| Pornhub | Neutral sample from the publisher’s /sfw inventory, approximately 577 seconds, passes complete video and MP3 downloads, archive/no-overwrite checks, full decode and independent coded-audio/reference-MP3 comparisons. |

No sample media is included in the app package. These checks do not establish support for every adult site, login/age gates, paid media or DRM.

The common reader handles selected JW/Video.js/flashvars/html5player sources and xplayer H.264/HLS groups. The xplayer address decoder is C#, using bounded unsigned 32-bit operations and fixed independent vectors for seven versions/four edge seeds. It accepts full wrappers and the first wrapped path segment only, requires the publisher’s HTTPS CDN for decoded addresses, and never executes page scripts. Automatic xplayer selection follows the player’s HLS preference. Video sources do not invent an audio track; declared durations are verified before publication. Metadata-only JSON-LD can use its selected page player while retaining duration/title facts. Existing declared sources, unresolved main entities, restricted/live/clipped declarations and preview/protected players retain their boundaries. Invalid/unsupported encoded addresses never become relative-page media requests or advertising fallbacks. The two signed player pages request fresh HTML and omit an automatically invented self-referrer; explicit caller referrers and the media-delivery referrer remain intact.

## Verification and packaging

For the 1.1.6 quality changes, all 3,616 core native engine checks and all 204 application regression checks pass. A targeted native/media run passes 20 checks, including compressed-packet preservation for default AAC, Opus, FLAC and H.264/Opus output; 25 focused Best-selection and audio extraction checks also pass, including decoded-sample comparisons. The Release build has zero warnings and errors.

The preceding 1.1.5 full optional native engine/media run passed all 5,022 checks: 3,607 core checks and 1,415 generated-media checks, including the catalog and HDR cases. Its 200 application regression checks also passed. Seven added engine regressions cover publication overlap, receipt sharing/delete-pending conflicts, cancellation, read-only protection, worker drainage and console-independent UTF-8 decoding. The original intermittent cases also pass repeated focused runs. These generated and fixture-based checks do not expand the earlier live-site or real-account claims.

The preceding 0.224 two-site batch strictly decodes nine complete reference/source/output files and passes eleven independent comparisons across four successful workflows. Both xHamster qualities and the Pornhub video match independently fetched full publisher bytes and coded pictures. Pornhub’s kept high-resolution audio packets match the independently fetched rendition’s complete audio; MP3 packets and PCM match an independent 192-kbit conversion reference. MP3 conversion is not described as lossless. No preview or partial source counts as success.

The preceding 0.224 two-site results span separate runs, with earlier Pornhub 410/412 failures retained. Version 0.226 adds automatic renewal for these public Pornhub players: HTTP 401/403/410/412 can trigger a fresh read of the same public watch page, short cancellable backoff, and replay of the failed read. Renewal uses cache directives and a fresh page query; publisher redirects back to the canonical video remain supported. CDN hosts/signatures may change only within the publisher CDN. The video asset path, selected rendition, duration and adaptive segment identities must remain consistent.

Each resource permits at most six replays, with twelve issuer refreshes across the job. Ordinary 404 responses and unrelated provider statuses keep their existing behavior. An observed adaptive graph is validated before the renewed mappings commit; concurrent expired requests share one generation, and already completed media segments retain their checkpoint identity. Revoked access, changed videos/quality/timing, previews, protected sources and foreign redirects fail without publishing partial output.

The preceding 0.226 normal app-networking matrix verified complete public non-explicit video and MP3 downloads with archive/no-overwrite repeats. Five source/reference/output files pass strict full decoding and seven independent comparisons. The publisher reference from the preceding batch is reused only after verifying its exact preserved hash; coded video/audio and independently converted MP3 output match. A separate traced run recovered from 6 actual CDN expiry responses. Owned media tests cover master expiry, converted audio and expiry after a completed HLS prefix; contract tests cover child manifests, keys/maps, simultaneous failures, stale refreshed manifests, cancellation and the retry bounds. Additional public fault injection exhausted its bound when the real CDN continued rejecting links; that failure is retained. Availability of every issued CDN address is not guaranteed. Prior YouTube/site evidence remains preserved separately.

The self-contained Windows package is checked with a fresh isolated data folder and only Windows directories on PATH. Native readiness, empty history and the rendered main screen are verified. No yt-dlp or Python installation is needed. ffmpeg remains the media-processing tool, and YouTube browser acquisition uses Microsoft Edge WebView2. Existing settings/history remain in their normal locations. Earlier installer packages are preserved.

The earlier live-site batch audited pre-existing uncommitted files against its start-of-batch hashes and retained exact original snapshots. Its detailed evidence remains in the workspace's work/simple-e2e-batch folder. The 1.1.6 quality and packaging updates preserve existing work. Earlier verification remains historical evidence for its recorded release.
### Closure audit: Facebook playback and session renewal (2026-10-19)

Reviewed the complete queue, adapter, discovery, selection, authorization, transfer, verification, publication, archive and completion flow, then repeated the review after fixing the reproduced defects. Static DASH parsing and Facebook mapping now preserve declared width: width selectors work and selected-track renewal rejects a changed aspect ratio without poisoning the next valid generation. HTTP cancellation now remains cancellation when session disposal races synchronous authorization scope, canonicalization or redirect checks; unrelated disposal failures are preserved.

Validation: all 3,713 core engine checks, 204 app regression checks and 109 focused Facebook contract/media checks pass (the focused runner reports 116 including seven common smoke checks). Four new HTTP boundary cases also pass 1,000 repetitions each. Against the original public Facebook URL, forced video 401 and audio 403 responses cause two successful renewals, followed by a zero-request archive repeat and no repeated completion callbacks. All three saved files fully decode; retained tracks match the independent reference bytes and the merged output preserves all 560 video and 404 audio coded packets. The final review found no additional reproducible defect within this flow; future provider changes and account-only playback remain outside this verification.
