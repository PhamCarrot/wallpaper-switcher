# Effects JPEG decoder boundary

This is a design note for the offline Effects image pipeline. It describes the
strict JPEG input boundary selected for that work; the strict path is not yet
connected to the application. Gallery decoding is separate and uses the
`image` crate.

## Decoder dependency

The selected decoder is `oxiarc-jpeg` 0.4.2 with default features disabled
(no arithmetic-coding or Rayon support), together with its required
`oxiarc-core` 0.4.2 transitive package. Both packages declare Apache-2.0.
Upstream sources and license files are linked from
[LICENSES/dependencies/INDEX.md](../../LICENSES/dependencies/INDEX.md). No
decoder source is copied or patched into this repository.

The strict decoder was selected after isolated probes found that the `image`
0.25.10/zune JPEG wrapper, `jpeg-decoder` 0.3.2, and `zenjpeg` 0.8.4 strict
mode each accepted files with shortened entropy data followed by a valid EOI
marker. `jpeg-decoder` and `zenjpeg` are not project dependencies.

## Input acceptance

The Effects JPEG path must:

- accept only single-frame, 8-bit baseline or progressive JPEG streams with
  one or three components;
- reject CMYK/YCCK, arithmetic, lossless, hierarchical, and MPO streams;
- reject invalid marker, scan, or EOI structure and inputs with excess scans;
- decode with `tolerate_truncated = false` at full scale, using the decoder's
  default YCbCr-to-RGB conversion and fancy upsampling;
- replicate grayscale samples across the RGB channels and use opaque alpha
  255;
- require the header dimensions, decoded dimensions, component count,
  precision, and color representation to agree.

## Resource limits

| Resource | Limit |
| --- | ---: |
| Encoded input size | 32 MiB |
| Width or height | 4,096 pixels |
| Total pixels | 4,194,304 |
| Scans | 100 |
| Components | 3 |
| Decoder output and internal 16-bit planes | 32 MiB budget |
| Coefficient buffer | 64 MiB |
| Normalized application RGBA output | 16 MiB |

The 32 MiB plane budget accommodates padding and valid maximum-pixel RGB
4:4:4 inputs. These limits bound individual buffers and one decode operation;
they are not a 64 MiB total-RSS guarantee. Existing PNG validation and the
`image` dependency remain unchanged. Cooperative cancellation checkpoints
must surround non-preemptible codec work.

## Metadata and relationship to gallery decoding

Gallery decoding uses `image::open(...).to_rgba8()`. Neither the gallery nor
the planned Effects path applies EXIF orientation or ICC color management.
The Effects path must preserve the encoded raster geometry and operate on the
encoded RGB values.

The strict decoder can round JPEG channels differently from the gallery
decoder, so whole-image pixel parity between the two paths is not guaranteed.
PNG export must strip JPEG metadata, preserve the decoded dimensions and
opaque alpha, and never apply the result as wallpaper.

The regression fixtures include a 24 × 8 grayscale image with EXIF orientation
6 and a Pillow/libjpeg 32 × 32 color 4:2:0 byte oracle.

## Corruption detection

A stream with shortened entropy data followed by a valid EOI marker must fail
before preview or export. This is not a JPEG integrity checksum: a mutated
stream that remains a valid JPEG cannot always be detected as corrupted.
