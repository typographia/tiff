# Torcular changes to vendor/tiff

Upstream: image-rs/tiff 0.11.3, MIT.

- `src/decoder/image.rs`: restore RGB palette (PhotometricInterpretation 3)
  decoding.  0.11 rejects the interpretation in `colortype()` and again in
  the readout validator, so `ColorType::Palette` was unreachable even though
  the variant remains public.  Palette files now report
  `ColorType::Palette(bits)` and read back one index per pixel; callers
  expand the `ColorMap` (Torcular does this in
  `torcular-content/src/xfa_image_decode.rs`).  Sub-byte palette rows stay
  bit-packed, matching the crate's Gray(1) behaviour.
- `src/decoder/image.rs`: TransparencyMask (PhotometricInterpretation 4) with
  one 1-bit Uint sample reports `ColorType::Gray(1)` so callers can read the
  packed mask bits; other mask shapes stay unsupported.  Torcular turns the
  bits into an alpha plane in `xfa_image_decode.rs`.
- `src/decoder/image.rs`: CIELab (PhotometricInterpretation 8) now reports
  `ColorType::Lab(bits)` for three Uint samples and `Lab` is accepted by the
  readout validator, so the caller can expand L*/a*/b*.  a*/b* stay raw
  signed samples; the crate has no mixed-sample colour type.  Torcular
  converts photometric 8 (CIELab) and 9 (ICCLab); the latter applies the
  ICC PCS 128/32768 offset in the caller.
- `src/decoder/image.rs`: ITULAB (PhotometricInterpretation 10) also maps
  to `ColorType::Lab(bits)` for three Uint samples.  The caller applies the
  Decode tag (433) and the T.42 default range; it unpacks the 12-bit rows
  itself because the crate's readout only handles byte-aligned depths.
- `Cargo.toml`: the published normalized manifest; used with
  `default-features = false, features = ["deflate", "fax", "jpeg", "lzw"]`.
  JPEG compression is enabled (zune-jpeg 0.5, pure Rust) because pdfium's
  libtiff path decodes JPEG-in-TIFF; the decoder is only linked by the
  opt-in `image-tiff` feature.
- `Cargo.lock` was not copied.
