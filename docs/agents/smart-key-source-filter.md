# Smart Key source filter

Moved word for word from `AGENTS.md` on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole. These rules still apply. The short working rules are in [`AGENTS.md`](../../AGENTS.md); every moved section is listed in [the index](README.md).

## Smart Key source filter

Smart Key lives in src/key and data/effects/stagekit-smart-key.effect. Keep its effect isolated so
compilation failures cannot disable older filters. Register stagekit_smart_key through register_timed
before load_components. All input draws still use draw_filter_input afresh. Capture colour with both
linear-sRGB and framebuffer-sRGB enabled in a restoring scope, bind those textures with texture_srgb,
unpremultiply decoded linear RGB, then convert to non-linear RGB for chroma math. Scenes set linear
drawing per item, so a non-linear-only capture is insufficient. Dividing encoded RGB by alpha corrupts
translucent edges. Matte passes stay raw; worker thumbnails are converted to non-linear premultiplied
RGBA8. Final composition converts straight RGB to the caller's colour mode before premultiplying.
Preserve the incoming source alpha after matte edge controls.

ReadbackFence supplements gs_stagesurface with D3D11 event queries or zero-timeout GL sync checks.
Never map a pending staging copy, spin, wait for a GPU query, or move graphics calls onto the detector
worker. Every adapter must be destroyed inside a graphics context. Generation tags discard old samples
after mode, colour, crop, dimensions or explicit detection changes. The worker only owns copied RGBA.
Rate-limit sampling by elapsed ticks since submission, with an initial stagger. Never require an
exact tick modulo: sources that render intermittently can miss that residue forever, including
manual Auto-detect. The shared GPU fixture covers the button and its persisted Manual colour.

Light wrap takes an explicit background-only source/scene, with weak ownership and balanced showing/
active references. Filters do not own their parent's show_refs, so add_active_child alone does not keep
a background active. Reject self/parent/ancestor references and any background or descendant carrying
Smart Key; otherwise two wrap dependencies can keep each other's showing references alive. Retain the
rendering reentry guard.
Compute the wrap boundary from keyed coverage before multiplying source alpha, so a uniformly
translucent foreground is not treated as an edge. Never sample the in-flight scene render target.

Keep smart-key-math.hpp and the effect's normalized Rec.709/luma/spill equations in sync. The scalar
test runs without OBS; tests/smart-key-test.hpp runs the actual effect through both the native and
Windows frontend fixtures, including float surfaces, source alpha, two different same-frame draws,
automatic sampling and wrap. STAGEKIT_TEST_ONLY_SMART_KEY selects that shared fixture. The matte-provider
interface has no model dependency. Software-renderer validation is not a hardware timing claim.

*Even out uneven lighting* (`even_light`, off as it comes; View mode 3, Screen map, appended) judges
each pixel and its spill against a 32 by 18 map of the screen's own colour (`update_plate`: Gather,
four Fill passes, Follow), made once per OBS frame and afresh on a new generation, settings revision
or key colour. Off, `plate_on` is 0 and the output is exactly the shipped key. Bind a stand-in
texture of its own for `plate_image`, never the input: on OpenGL sRGB decoding is a state of the
texture, and binding the input raw there read the input undecoded in every pass (half the fixture
failed). Gather and the map's trust are measured against the key itself (`screen_like`: hue and
brightness-normalized strength), never the map, or the map creeps onto a pale subject.

*Tune from the screen* (`auto_tune`, on as it comes; beta267, the owner of a dark backlit subject on a
violet screen: "the quality by default isn't that great and not very automatic"). The detector worker
measures the screen in the thumbnail it already has (`tune_rgba` in smart-key-math.hpp: pixels near
the key in chroma and brightness, borders weighted) and sets similarity, smoothness, luma tolerance
and a soft luma ramp (`luma_soft`, separate from smoothness); the result follows with a 1.5 s time
constant and is saved as `tuned_*` (own settings). Switching it off, from anywhere, copies the tuned
values into the sliders in `update`. *Remove specks up to* (`clean`, 4 px; Clean pass, a ring of eight
taps), *Invert matte* (`invert_matte`, after gamma/contrast, before wrap), *Spill to remove*
(`spill_color_mode`/`spill_color`) and *Replace spill with* (`spill_replace`/`spill_replace_color`:
the removed amount added back along the colour's CbCr direction, `balance`, no Y′ change) are mirrored
in the scalar math. New defaults apply to saved filters on purpose (OBS saves no default values);
tests that need exact thresholds set `auto_tune` false and `clean` 0.

*Weak backdrops* (beta268; the owner keyed an olive painted wall with clutter: beta267 found it and
removed their face, hair and shirt with it). `key_reach` is a key colour's normalized-chroma
distance to grey and three skin tones; under `kWeakReach` (0.12; green 0.40, blue 0.30, violet 0.20,
olive 0.07) `tune_rgba` holds similarity + smoothness to three quarters of it and luma tolerance to
0.65 of the key's luma (`held_back`), so the subject stays solid and the wall's darkest corners
stay. The window's two status lines follow the filter live (`Status`, `TuneStatus`, refreshed at
most every 0.5 s on a change): weak, no single colour found (`no_screen_`), the key colour not in
the picture. After 10 s in Automatic without a colour the log gives the sample counts once. A
change of the input's size no longer discards samples in flight (only the screen map restarts).
A chroma key cannot cut a person from an ordinary room; the owner chose AI person segmentation
as the next step (2026-12-01).

*Key by: Person (AI)* (`by`, `KeyBy`, by number, append-only: 0 Screen colour, as it comes; 1 Person;
beta269). No onnxruntime or other runtime: `src/key/person-net.*` is a CPU engine for exactly the
operations of MediaPipe's selfie segmenter (Apache-2.0, 256 x 256, RGB 0..1 stretched to square),
read from `data/models/person-segmenter.skm`, which `scripts/make-person-model.py` writes from the
pinned .tflite (SHA-256 checked; activations fused, conv weights stored [tap][ic][oc], TF SAME
padding with the extra pixel after). Its notice is `data/models/LICENSE-person-segmenter.txt`; keep
both in the package. `person-net.cpp` is built at -O3 on GCC/Clang (its loops rely on vectorising;
MSVC's /O2 does it). `Segmenter` (`person-segmenter.*`) is the Detector's shape: one worker thread,
a one-job mailbox, submit and take only `try_lock`, nothing of OBS's but `os_fopen`, never the
graphics lock; masks are smoothed over time where they change little and taken at once where they
change much, and a new generation (a size change) forgets the history. On the graphics thread a
256 x 256 guide is drawn every frame (`Sample`, non-linear premultiplied RGBA8), read back through
`ReadbackFence` at `person_rate` (2..30 a second, elapsed-time gated, never a tick modulo), and the
mask is uploaded to a dynamic R8 texture. `data/effects/stagekit-person.effect` (a file of its own,
so a Direct3D refusal leaves the colour key working) upsamples it by joint bilateral weights
against that guide (`edge_detail`) into an R16F matte that goes through the usual Clean, Choke,
Feather and Final passes; spill is off in this mode. While no mask has come the source passes
through. Tested: `person_tests` in the scalar test (92 operations, against MediaPipe's own 64 x 64
mask within 0.03 mean, an empty olive room 0.0) and `check_person` in the shared GPU fixture (a
public-domain portrait, `tests/data/person.ppm`, more than 96% agreement outside the soft edge,
the `smart_key_person_probe` proc). Not run on Direct3D or Windows hardware yet.
