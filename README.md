# FrameRemux v0.1.0

FrameRemux changes the container of an explicitly selected local media file without reencoding. Unlike a transcoder or clip joiner, it wraps the same encoded video/audio packets into a compatible new MOV, MP4 or MKV file. It verifies the actual result and refuses unsafe changes; there is no reencoding fallback.

## Run

Python 3.10+ and FFmpeg/FFprobe on PATH. No Python runtime dependencies, accounts, cloud uploads or internet needed.

From the extracted source directory:

```
python -m frameremux --help
python -m frameremux "source.mov" --out "delivery.mp4" --report "remux_report.json"
python -m frameremux "clip.mkv" --out "clip.mov"
```

Or install:

```
python -m pip install .
frameremux --version
```

Select one existing local MOV, MP4 or MKV source. Output must be a **new** MOV, MP4 or MKV in an existing output directory. An optional report must be a new JSON file. Use this tool when the existing elementary streams already fit the requested container; it does not resize, change frame rate, mix audio, convert codecs, or concatenate files.

## Compatibility

The following lists are conservative *candidate* codecs. An item in the list is not a guarantee that every codec variant/container pair will pass. The actual muxer, metadata and independent packet/decoded checks determine the result.

| Output container | Video codec candidates | Audio codec candidates |
|---|---|---|
| MOV | H.264, HEVC, ProRes, AV1 | AAC, ALAC, MP3, supported PCM |
| MP4 | H.264, HEVC, AV1 | AAC, ALAC, MP3 |
| MKV | H.264, HEVC, VP8, VP9, AV1, FFV1, ProRes | AAC, FLAC, Opus, Vorbis, MP3, supported PCM |

PCM candidate list: signed integer 16/24/32-bit little/big-endian, float32/64 little-endian. Audio sample rates 8–192 kHz, 1–8 channels. PCM-to-MP4 is intentionally refused rather than assume player compatibility.

Ordinary video/audio streams are preserved in original order, including multiple video or audio streams and audio-only input. Subtitle, data/timecode, chapters, attached art, side data (rotation/HDR and other ancillary metadata), unsupported codecs, tracks with missing packet PTS, and incompatible codec/decoder configuration or dispositions are refused. No track is silently discarded. Embedded timecode is intentionally held until its target-container preservation can be certified.

Destination container timescales and codec packetization vary. For example 23.976 MOV timestamps often cannot be represented exactly in a 1 ms MKV time base. Many audio/MKV transitions and VFR clips may fail due to quantization, priming, discard/edit behavior or metadata. No guessed correction or CFR conversion is attempted. VFR is not automatically converted; the actual encoded/decoded timestamp checks must pass. Local synthetic VFR fixture with a previously discarded frame was correctly held when the remux exposed that frame.

## Verification

1. SHA-256 source file before remux. FFprobe enumerates every stream, its codec/configuration, known format metadata and disposition.
2. Inspect every encoded packet's byte size, SHA-256 payload hash, timestamp and keyframe flag. Independently decode video frames and hash raw frame pixels; inspect every video PTS and last video end. Independently decode each audio stream, verify continuous sample clock, total samples, start/end and canonical PCM hash.
3. FFmpeg uses only `-c copy` and explicit `-map 0` in a temporary sibling staging directory. Container brand is generated for the selected muxer rather than copied from the source. Meaningful metadata tags are re-applied explicitly and verified.
4. Read the actual remux: require same number/order/types, compatible stream signatures, exact per-stream ordered packet byte sizes/hashes and **absolute rational packet PTS**, keyframe flags, known DTS when both available, decoded frame count/PTS/end/pixel hashes, decoded audio sample count/rate/channels/start/end/PCM hash. Remuxed audio canonical validation is signed PCM32 for integer samples or PCM float64 for floating samples, in addition to exact encoded packet payload checks.
5. Require all meaningful source metadata tags and dispositions to match; reject unexpected meaningful tags. Container-derived technical tags are intentionally not copied (brand, minor version, compatible brands, encoder, vendor ID, default handler names, unspecified language, derived duration/statistics). The report includes actual old/new technical tags, codec tags, time bases, packet-duration field and DTS availability changes; these structural changes can occur without changing verified media timing/content. Changed observed DTS or any presented PTS is held. Absolute media start is not normalized.
6. Check source SHA-256 again, hash output, then publish via exclusive atomic same-filesystem hardlink only after all verification passes. The report contains ordered packet payload digests and decoded frame/audio evidence per stream; original encoded bytes are not modified.

No claim of whole-file byte identity: container headers differ on a real remux. The actual packet payloads, decoded content and timing are verified, not proprietary metadata not exposed by the tools, camera features, subjective quality, or application playback. If the input contains a known unsupported stream or metadata that cannot be verified, FrameRemux refuses. Keep original files.

## Safety and limitations

- Local trusted inputs only. FFmpeg/FFprobe are restricted to local file/pipe protocols and supported demuxers, with timeouts.
- Output filesystem must support atomic exclusive hardlinks (e.g. NTFS/ext4). Unsupported output filesystems fail safely rather than risking overwrites. Normal failures clean up temporary stage; hard interruption/power loss may leave an unapproved temporary folder.
- Long clips may require significant decoding time and memory for packet/frame verification. Originals and output volume should be stable during work; hash checks detect observed changes, not an adversarial concurrent filesystem or a snapshot guarantee.
- These checks do not certify actual NLE/player import, arbitrary vendor metadata, or every codec variant. Review playback before delivery.

Result PASS = 0; HOLD = 2, no final output. If remux passed but report failed to publish, exit 1 with verified output retained and report printed to stdout. Invalid command syntax also uses exit 2.

## Tests

```
python -m unittest discover -s tests -v
```

25 local synthetic tests: real MOV↔MP4 H.264/AAC and HEVC candidate, video-only compatible MOV↔MKV, ProRes/PCM MOV rewrap, multiple video/audio tracks, audio-only, exact 23.976 MOV→MP4, unsafe fractional MKV and VFR refusal, metadata/disposition integrity, separate audio content hashes, packet/pixel mismatch detection, subtitle/timecode and unsupported PCM MP4 refusal, source stability, protection against existing output/report and failed staging. Test audio uses mathematical tones only. FFmpeg 7.1.6/Python 3.12 on Linux verified. HEVC fixture skips only if the synthetic encoder is unavailable. Windows/Linux CI supplied, not run on hosted runners; actual production media/NLE/player not certified.

## License

No public reuse license is included.
