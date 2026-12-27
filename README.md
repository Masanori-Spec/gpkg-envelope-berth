# GpkgEnvelopeBerth 1.0

[配布ZIPをダウンロード](./GpkgEnvelopeBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: README.ja.md） · MIT · Offline command line

A GeoPackage feature can have an optional bounding rectangle in its binary
header besides its real WKB geometry. If a producer changes a geometry
without updating that envelope, a spatial query near the actual shape may
omit the feature. GpkgEnvelopeBerth repairs the existing 2D envelope from
unchanged WKB coordinates, for a limited unindexed vector GeoPackage.

Actual GDAL evidence（配布ZIP内: examples/overview.png）

It does not move, simplify or reproject geometry. The original eight-byte
header prefix (SRS and flags) and complete WKB are retained exactly.
Only incorrect existing envelope values are rewritten.

## Quick start

Python 3.11+ with stdlib sqlite3 supporting serialize/deserialize.
No additional dependency for the model CLI, account, network or fee.
Use a trusted, closed standalone GeoPackage snapshot; no WAL/journal sidecar
or concurrent GIS editor.

```sh
python gpkg_envelope.py audit examples/missed_polygon/source.gpkg
python gpkg_envelope.py repair examples/missed_polygon/source.gpkg my-copy.gpkg --expect-sha256 HASH_FROM_AUDIT --modified 2026-12-28T00:00:00.000Z
```

Copy the actual audited source hash. Supply an explicit advancing UTC
timestamp with milliseconds for each layer changed. Review layer names,
changed feature IDs, old/new envelope coordinates, WKB digests and extent
receipt. The output must be a new .gpkg; the input is never modified.
No changes means an exact byte copy. Exit 0 = completed; 2 = HOLD.

The CLI proves a narrow model invariant. Native synthetic GDAL evidence is
separate from the model; the CLI does not promise all GIS query
implementations. Open/review the output in your intended application.

## Exact envelope and informational contents extent

For 2D linear shapes, extrema along straight segments are attained at the
vertices; a collection's bounds are the union of member bounds. The source
coordinates are already binary64. Compare the finite coordinates to choose
min/max, without calculating new coordinates. GeoPackageBinary has its own
header endian flag, independent of the endian marker of each WKB geometry.
Existing envelope indicator 1 holds four binary64 values in the order
minx, maxx, miny, maxy (32 bytes). Replace only these values when numerically
different. Signed zeros are numerically equal; original WKB bit patterns
remain intact. No-envelope indicator 0 stays untouched.

The gpkg_contents min/max fields instead describe an informational layer
bounding box that may represent a default view, not necessarily a minimum
bound. Wider boxes that contain all geometry, and all-NULL bounds, remain
unchanged. Partial, reversed or under-containing bounds HOLD by default.
Explicit repair-underflow replaces such a finite box with the WKB layer
union. This may change the intended default view; it is our defined policy,
not a claim that a non-minimal original violates the standard. Nonfinite or
nonnumeric values, and invalid extents without nonempty geometry, are held
under either policy.

```sh
python gpkg_envelope.py audit examples/underflow/source.gpkg --extent-policy repair-underflow
python gpkg_envelope.py repair examples/underflow/source.gpkg fixed.gpkg --expect-sha256 HASH_FROM_AUDIT --modified 2026-12-28T00:00:00.000Z --extent-policy repair-underflow
```

An affected layer's last_change is set to the supplied timestamp. Other
metadata, schema SQL, feature IDs, attributes, SQLite storage classes and
unchanged cells are compared on reopening the serialized output. The SQL
transaction is on an in-memory copy, not the source. Physical SQLite pages,
free space and file header bytes are not promised unchanged after a repair.
This is not secure data erasure, a recovery tool, or generic GIS validation.

## Supported subset and HOLD

- Standard GeoPackage 1.2–1.4, max 32 MiB, 24 vector layers, 20,000 feature
  rows, 250,000 points. Ordinary registered feature tables, positive INTEGER
  rowid-alias IDs, ASCII identifiers, known simple attribute types and core
  metadata. No concurrent editing or WAL/rollback journal sidecar.
- 2D Point, LineString, Polygon, MultiPoint, MultiLineString, MultiPolygon
  and GeometryCollection with linear segments. Bounded counts/depth.
  NULL and top-level nonpoint empty geometries with correct flags/no
  envelope stay unchanged. NaN encodings of empty Point and empty nested
  members are held. Ring closure and minimum point counts checked; topology,
  self-intersection, winding and GIS shape validity are not certified.
- Existing SRS header ID agrees with the layer; extent computed in source
  coordinate units. No interpretation of geographic/geodesic curves,
  antimeridian wrapping, geographic projections or reprojection.
- No spatial index/RTree (including GDAL's usual default), extensions,
  nonempty metadata extension tables, tiles, explicit indexes, unregistered
  tables, views, generated/hidden columns, unknown triggers or schema.
  Only exact recognized stock GDAL constraints on empty tile tables and
  consistent feature-count insert/delete triggers are allowed. Never
  remove the index simply to use this tool.
- Trusted passive inputs only. Extension loading and trusted schema
  disabled; known table/trigger grammar, full SQLite integrity and
  foreign-key checks, bound SQL values. Not a scanner, signature
  validator or defense against malformed database-parser vulnerabilities.

## Official references and actual difference

- [OGC GeoPackage 1.3](https://www.geopackage.org/spec130/index.html)
  §2.1.3.1.1 defines the binary flags/envelope/endian; §1.1.3.1.2 the
  informative extents and last_change; §2.1.4 the geometry types.
  [OGC 1.3.1](https://www.geopackage.org/spec131/) covers RTree and triggers.
- [GDAL vector GeoPackage driver](https://gdal.org/en/stable/drivers/vector/gpkg.html)
  provides RECOMPUTE EXTENT. In our real GDAL-created nonindexed fixture,
  this command alone left the per-feature stale envelope and a query
  still returned zero hits. The targeted repair recovered FID 1.
- [GDAL vector C API](https://gdal.org/en/stable/api/vector_c_api.html)
  explains spatial filter and count behavior; approximate envelope filtering
  may occur. Separate the measured count-only discrepancy from the model.
- [Python sqlite3](https://docs.python.org/3.11/library/sqlite3.html)
  supplies in-memory serialization; [SQLite file format](https://sqlite.org/fileformat.html)
  distinguishes WAL and rollback formats; [SQLite PRAGMAs](https://sqlite.org/pragma.html)
  documents integrity checks and trusted schema.
- Portfolio GitHub/Library searches for GeoPackage/GPKG envelope/extent/RTree
  found no direct counterpart; limited screening, not worldwide novelty.

## Reproduce

All examples use invented abstract unit-plane coordinates and labels, no
actual map data or personal data. The model needs Python/SQLite only.
Native tests require existing GDAL/OGR shared library, ogrinfo, ogr2ogr,
gdal_rasterize and gdal_translate, Pillow and DejaVu Sans.

```sh
sh tests/verify_release.sh fresh-replay
```

See verification（配布ZIP内: docs/VERIFICATION.md）. Proof image includes a real
two-polygon query and separately the raster of a three-rectangle fixture.
QGIS, Windows/GUI, all input types and performance limits are unverified.
MIT and dependency notices in licenses.
