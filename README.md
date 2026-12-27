# StrokePercentBerth

[配布ZIPをダウンロード](./StrokePercentBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Exact offline conversion of percentage stroke widths, dash lengths and dash offsets into numeric SVG user-unit lengths for a fixed identity viewport with a rational normalized diagonal. No approximation or geometry change.

## Compatibility problem

SVG defines percentage stroke-width, stroke-dasharray and stroke-dashoffset lengths against the normalized diagonal of the current viewport, not a single viewport side and not path length. A normal self-authored 70×170 SVG (normalized diagonal 130) with stroke-width="20%" should resolve to 26. Qt SVG 5.15.15 instead rendered a normal horizontal stroke with height 20 and 1,000 colored pixels (50×20). Independent numeric stroke width 26 rendered 1,300 pixels (50×26). This normal source observation was made once; it was not subsequently fed into native readers. The native release test is ordinary numeric candidates and independently authored numeric references only.

Distinct from SvgCssLengthBerth (CSS absolute unit factors), SvgViewportBerth (viewport mapping), and DashGap (dash-gap/seam work): this resolves a specific relative length basis, with arithmetic exactly representable. General SVG/CSS re-export can rewrite more data; this converter changes only individual percentage tokens and retains an exact inverse receipt.

## Use

Python 3.10+ standard library only; no installation, network, or service.

~~~
python3 stroke_percent_berth.py normalize examples/verification/case-01-source.svg ordinary.svg receipt.json --fixed-viewport
python3 stroke_percent_berth.py restore ordinary.svg receipt.json original.svg
~~~

The explicit fixed-viewport authority matters: changing viewport dimensions or responsive embedding after conversion changes the original percentage semantics. Keep the source/receipt. New paths only. HOLD returns 2. The original is not modified. Exclusive writes are not a two-file transaction; disregard incomplete outputs after I/O errors.

## Exact invariant

For positive integral screen/user-frame dimensions W,H with no viewBox or viewBox="0 0 W H", the normalized diagonal is D=sqrt((W²+H²)/2). The tool uses exact rational squares and integer square-root tests on the reduced numerator and denominator. For a percent token p%, value is p·D/100. Only if every targeted value has an exact terminating decimal of at most 12 fractional digits within bounded magnitude is it serialized. A non-square example (W,H,D)=(70,170,130) follows 70²+170²=2·130², derived from a Pythagorean triangle. If the diagonal is irrational, any percentage target HOLD, including zero (intentional profile); an otherwise valid all-numeric source can be a byte-identical no-op.

For dash arrays convert only percentage tokens, preserving number order, commas/spaces, odd count repetition, explicit zeros, nonnegative positive sum. Negative/positive offset is resolved as a signed length, not normalized or simplified. Accordingly the entire exact dash vector and offset are unchanged in resolved units. For nonzero total pattern period S, membership along the path is determined by the ordered pattern and phase modulo S. Odd arrays repeat twice; preserving values and offset preserves this model. No stroke flattening, dash tessellation, topology or style change.

The converter splices only individual percentage tokens, including exact decimal output; attributes and other XML bytes remain untouched. The receipt stores sparse old/new spans, candidate offsets, fixed viewport, normalized diagonal (or null if irrational and no percentages), profile and both hashes. Restoration verifies old hash and re-converts to confirm exact candidate/receipt. No full-source copy, no authenticity claim.

## HOLD profile

- UTF-8 XML1.0, unprefixed SVG elements in root default SVG namespace, single fixed integer width/height (unitless; 1–4096 each, area <=4M), no viewBox or exact identity viewBox; restricted default/none preserveAspectRatio forms. No DTD, entities/attribute escapes, PI/comments/CDATA; no nested viewports/groups, classes/stylesheets/inline styles/inheritance, dynamic content or external references.
- Direct rect/circle/ellipse/line elements only, explicit unitless decimal dimensions/co-ordinates, optional rect radii both explicit. Literal RGB/none paint, opacity, cap/join and unique ID only. No transform/path/pathLength/marker/filter/clip/mask/vector-effect/font/text/CSS variables/relative geometry lengths.
- Stroke-width and dash array lengths nonnegative; dash array none or 1–32 comma/space-separated unitless or % values, positive sum (all-zero array HOLD). Signed dashoffset; only unitless or percent tokens, no exponent/absolute-unit conversion, calc or unsupported lexical forms. Bounded decimal token sizes, exact outputs to 12 decimal places and length <=100,000, at most 4,000 elements and 20,000 patches. Complex or unsupported property/geometry syntax HOLD. Any irrational target or unrepresentable terminating value HOLD.
- Trusted authored ordinary static decorative geometry only, not generic SVG validation/security, responsive layout, printing/physical measurement, arbitrary renderer effects or unsupported input execution. No guarantee of all viewport configurations, stroke algorithms or pixel equivalence among rendering engines.

## Reproduce

docs/VALIDATION.md and example reports document independent arithmetic and actual rendering. All samples are original abstract static shapes. Normal numeric candidate/reference pairs passed within each installed engine; cross-engine antialiasing/color differences are not considered a failure of the coordinate invariant. The unsupported initial percentage source is not distributed for native replay.

~~~
sh tests/verify_release.sh /tmp/stroke-percent-replay
~~~

Core and oracle need only Python 3.10+. Native validation additionally requires system Python PyQt5/Qt SVG 5.15.15, installed Inkscape 1.4, Pillow. No downloads or installation from the tool. Exact report comparison is version-dependent.

## Primary sources

- W3C SVG 2 coordinates and normalized diagonal: https://www.w3.org/TR/SVG2/coords.html
- W3C SVG 2 painting stroke-width/dash geometry: https://www.w3.org/TR/SVG2/painting.html

MIT. XML span parser and inverse receipt adapted from SvgCssLengthBerth, with its original MIT notice retained.
