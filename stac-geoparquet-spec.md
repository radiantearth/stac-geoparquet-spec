# STAC GeoParquet Specification

This document specifies how to map STAC
[Items](https://github.com/radiantearth/stac-spec/tree/v1.1.0/item-spec),
[Collections](https://github.com/radiantearth/stac-spec/blob/v1.1.0/collection-spec/collection-spec.md),
and
[Catalogs](https://github.com/radiantearth/stac-spec/blob/v1.1.0/catalog-spec/catalog-spec.md)
into [GeoParquet](https://geoparquet.org).

> [!NOTE]
>
> This specification was developed as part of the
> [stac-geoparquet](https://github.com/stac-utils/stac-geoparquet) Python
> library, but now is a general-purpose document provide guidance for anyone
> putting STAC data into GeoParquet.

### Use cases

- Provide a STAC GeoParquet of items to query the whole dataset instead of
  reading many GeoJSON files.
- Provide a STAC GeoParquet of collections and catalogs as a way to discover
  datasets without searching a STAC API or crawling a linked hierarchy of JSON
  files.
- Provide efficient access to specific fields of a STAC item, catalog, or
  collection, thanks to Parquet's columnar format.

> [!IMPORTANT]
>
> Items can only exist in a **stac-geoparquet** file with other Items, not
> Catalogs or Collections. Catalogs and Collections can co-exist in a single
> **stac-geoparquet** file.

### Types

We use [Arrow](https://arrow.apache.org/docs/format/index.html) types to define
STAC GeoParquet. While Arrow types are not the same as Parquet types, most
writer libraries will (and do) use Arrow to create STAC GeoParquet. Any
ambiguities due to using Arrow types to define a Parquet specification should be
called out in this document; if they are not, please open a
[Github issue](https://github.com/radiantearth/stac-geoparquet-spec/issues)
describing the problem.

Types are written using the following notation:

| Notation    | Arrow type                        | Parquet type                                |
| ----------- | --------------------------------- | ------------------------------------------- |
| `string`    | `Utf8`                            | `BYTE_ARRAY` with the `STRING` logical type |
| `binary`    | `Binary`                          | `BYTE_ARRAY`                                |
| `timestamp` | `Timestamp`                       | `INT64` with the `TIMESTAMP` logical type   |
| `list<T>`   | `List` of `T`                     | `LIST` logical type of `T`                  |
| `map<K, V>` | `Map` from `K` to `V`             | `MAP` logical type from `K` to `V`          |
| `struct`    | `Struct`                          | group                                       |
| `struct<T>` | `Struct` whose fields are all `T` | group whose fields are all `T`              |
| `JSON`      | [`arrow.json`][arrow-json]        | `BYTE_ARRAY` with the `JSON` logical type   |

Capitalized names (e.g. `Link`) refer to the structs defined in
[Common structures](#common-structures).

#### JSON

Some fields are too heterogeneous to map onto a fixed Parquet schema. These
fields are typed as `JSON` and must be stored as a UTF-8 string column
containing a serialized JSON value, annotated with the Parquet [`JSON` logical
type][parquet-json]. In Arrow, this is the canonical [`arrow.json` extension
type][arrow-json].

## Items

Each row in a Item Parquet dataset represents a single STAC Item. All the fields
in a STAC Item should be mapped to a column in GeoParquet, as long as they do
not conflict with top-level item fields. We embrace Parquet structures where
possible, mapping from JSON into nested structures. We do pull the properties to
the top level, so that it is easier to query and use them. The names of most of
the fields should be the same in STAC and in GeoParquet.

| Field              | GeoParquet Type            | Required | Details                                                                                                                                                                                                                                 |
| ------------------ | -------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type               | `string`                   | Optional | This is just needed for GeoJSON, so it is optional and not recommended to include in GeoParquet                                                                                                                                         |
| stac_extensions    | `list<string>`             | Required | This column is required, but can be empty if no STAC extensions were used                                                                                                                                                               |
| id                 | `string`                   | Required | Required, should be unique within each collection                                                                                                                                                                                       |
| geometry           | `binary` (WKB) or GeoArrow | Required | For GeoParquet 1.1 it can be WKB or single-geometry type encodings based on the GeoArrow specification, in [OGC:CRS84](https://github.com/opengeospatial/geoparquet/blob/main/format-specs/geoparquet.md#ogccrs84-details)              |
| bbox               | `struct`                   | Required | Can be a 4 or 6 value struct, depending on dimension of the data. It must conform to the ["Bounding Box Columns"](https://github.com/opengeospatial/geoparquet/blob/main/format-specs/geoparquet.md#bbox) definition of GeoParquet 1.1. |
| links              | `list<Link>`               | Required | See [Link Struct](#link-struct) for more info                                                                                                                                                                                           |
| assets             | `struct<Asset>`            | Required | See [Asset Struct](#asset-struct) for more info                                                                                                                                                                                         |
| collection         | `string`                   | Optional | The ID of the collection this Item is a part of. See notes below on 'Collection' and 'Collection JSON' in the Parquet metadata                                                                                                          |
| _property columns_ | _varies_                   | -        | Each property should use the relevant Parquet type, and be pulled out of the properties object to be a top-level Parquet field                                                                                                          |

- Must be valid GeoParquet, with proper metadata. Ideally the geometry types are
  defined and as narrow as possible.
- Strongly recommend storing items that are mostly homogeneous (i.e. have the
  same fields). Parquet is a columnar format; storing items with many different
  fields will lead to an expanded parquet Schema with lots of empty data. In
  practice, this means storing a single collection or only collections with very
  similar item properties in a single stac-geoparquet dataset.
- Any field in 'properties' of the STAC item should be moved up to be a
  top-level field in the GeoParquet.
- STAC GeoParquet does not support properties that are named such that they
  collide with a top-level key.
- Datetime columns should be stored as a [native timestamp][timestamp], not as a
  string.
- The Collection JSON objects should be provided as
  [STAC GeoParquet](#collections-and-catalogs) or, for a small number of
  collections, included in the Parquet metadata
  [directly](#stac-collection-objects).
- Any other properties that would be stored as GeoJSON in a STAC JSON Item (e.g.
  `proj:geometry`) should be stored as a binary column with WKB or GeoArrow
  geometry encoding. This simplifies the handling of collections with multiple
  geometry types.

## Collections and Catalogs

Each row in a catalog and collection Parquet dataset represents a single STAC
Collection or Catalog. Because Collections and Catalogs are often very
heterogeneous, only a subset of fields are promoted to top-level columns in the
GeoParquet; the remaining information is stored in a catchall `content` column.

| Field           | GeoParquet Type            | Catalog   | Collection                                                                                                                                                                                                                              | Description                                                                                                                                                                                                                                             |
| --------------- | -------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type            | `string`                   | "Catalog" | "Collection"                                                                                                                                                                                                                            | Type of the object                                                                                                                                                                                                                                      |
| stac_version    | `string`                   | required  | required                                                                                                                                                                                                                                | The STAC Version that the object implements                                                                                                                                                                                                             |
| stac_extensions | `list<string>`             | optional  | optional                                                                                                                                                                                                                                | A list of extensions that the object implements                                                                                                                                                                                                         |
| id              | `string`                   | required  | required                                                                                                                                                                                                                                | Provider identifier. The ID should be unique within the file (see below for more).                                                                                                                                                                      |
| title           | `string`                   | optional  | optional                                                                                                                                                                                                                                | A short descriptive one-line title for the value.                                                                                                                                                                                                       |
| description     | `string`                   | required  | required                                                                                                                                                                                                                                | Detailed multi-line description to fully explain the object. [CommonMark 0.29](https://commonmark.org/) syntax MAY be used for rich text representation.                                                                                                |
| links           | `list<Link>`               | required  | required                                                                                                                                                                                                                                | A list of references to other documents.                                                                                                                                                                                                                |
| keywords        | `list<string>`             | optional  | optional                                                                                                                                                                                                                                | List of keywords describing the object.                                                                                                                                                                                                                 |
| license         | `string`                   | optional  | required                                                                                                                                                                                                                                | License(s) of the data collection as SPDX License identifier, SPDX License expression, or `other` (see [the spec](https://github.com/radiantearth/stac-spec/blob/master/collection-spec/collection-spec.md#license)).                                   |
| providers       | `list<Provider>`           | optional  | optional                                                                                                                                                                                                                                | A list of providers, which may include all organizations capturing or processing the data or the hosting provider.                                                                                                                                      |
| geometry        | `binary` (WKB) or GeoArrow | null      | required                                                                                                                                                                                                                                | The spatial extent covered by the Collection; should be a Polygon version the first bounding box in the Collection's spatial extents.                                                                                                                   |
| bbox            | `struct`                   | Required  | Can be a 4 or 6 value struct, depending on dimension of the data. It must conform to the ["Bounding Box Columns"](https://github.com/opengeospatial/geoparquet/blob/main/format-specs/geoparquet.md#bbox) definition of GeoParquet 1.1. |
| start_datetime  | `timestamp`                | null      | optional                                                                                                                                                                                                                                | The start datetime of the Collection; should be the start of the first entry in the Collection's temporal extents.                                                                                                                                      |
| end_datetime    | `timestamp`                | null      | optional                                                                                                                                                                                                                                | The end datetime of the Collection; should be the end of the first entry in the Collection's temporal extents.                                                                                                                                          |
| summaries       | `map<string, JSON>`        | null      | strongly recommended                                                                                                                                                                                                                    | A map of property summaries, either a set of values, a range of values or a [JSON Schema](https://json-schema.org/).                                                                                                                                    |
| assets          | `struct<Asset>`            | optional  | optional                                                                                                                                                                                                                                | See [Asset Struct](#asset-struct) for more info                                                                                                                                                                                                         |
| item_assets     | `map<string, ItemAsset>`   | null      | optional                                                                                                                                                                                                                                | A dictionary of assets that can be found in member Items.                                                                                                                                                                                               |
| content         | `JSON`                     | required  | required                                                                                                                                                                                                                                | All other fields in the object. This should include the original spatial and temporal extents (in an `extent` object) from Collections; the first entries in these extents are duplicated into `geometry`, `bbox`, `start_datetime`, and `end_datetime` |

## Common structures

These structures are used in item, collection, and catalog STAC GeoParquet
files.

### Link Struct

The GeoParquet dataset can contain zero or more Link Structs. Each Link Struct
has 2 required fields and 2 optional ones:

| Field Name | Type     | Description                                                                                                                         |
| ---------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| href       | `string` | **REQUIRED.** The actual link in the format of an URL. Relative and absolute links are both allowed.                                |
| rel        | `string` | **REQUIRED.** Relationship between the current document and the linked document. See chapter "Relation types" for more information. |
| type       | `string` | [Media type][media-type] of the referenced entity.                                                                                  |
| title      | `string` | A human readable title to be used in rendered displays of the link.                                                                 |

See [Link Object][link] for more.

### Asset Struct

The `assets` attribute of a **stac-geoparquet** dataset is a
[struct](https://arrow.apache.org/blog/2022/10/08/arrow-parquet-encoding-part-2/)
of zero or more Asset Structs. Each Asset Struct can have the following fields:

| Field Name  | Type           | Description                                                                                                                                                                                  |
| ----------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| href        | `string`       | **REQUIRED.** URI to the asset object. Relative and absolute URI are both allowed.                                                                                                           |
| title       | `string`       | The displayed title for clients and users.                                                                                                                                                   |
| description | `string`       | A description of the Asset providing additional details, such as how it was processed or created. [CommonMark 0.29](http://commonmark.org/) syntax MAY be used for rich text representation. |
| type        | `string`       | [Media type][media-type] of the asset. See the [common media types][common-media-types] in the best practice doc for commonly used asset types.                                              |
| roles       | `list<string>` | The [semantic roles][asset-roles] of the asset, similar to the use of `rel` in links.                                                                                                        |

Each struct has each full asset key and object as a sub-struct, it's a direct
mapping from the JSON to Parquet

To take advantage of Parquet's columnar nature and compression, the assets
should be uniform so they can be represented by a simple schema, which in turn
means every item should probably come from the same STAC collection.

[Additional fields](https://github.com/radiantearth/stac-spec/blob/master/commons/assets.md#additional-fields)
_may_ be added to the assets, though this is recommended only in special cases.
See [Asset Object][asset] for more.

### Provider Struct

The `providers` column of a collection and catalog **stac-geoparquet** dataset
is a list of zero or more Provider Structs. Each Provider Struct can have the
following fields:

| Field Name  | Type           | Description                                                                                                                                                                 |
| ----------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name        | `string`       | **REQUIRED.** The name of the organization or the individual.                                                                                                               |
| description | `string`       | Multi-line description to add further provider information such as processing details for processors and producers, hosting details for hosts or basic contact information. |
| roles       | `list<string>` | Roles of the provider. Any of `licensor`, `producer`, `processor` or `host`.                                                                                                |
| url         | `string`       | Homepage on which the provider describes the dataset and publishes contact information.                                                                                     |

See [Provider Object][provider] for more.

### Item Asset Struct

The `item_assets` column of a collection and catalog **stac-geoparquet** dataset
is a map from asset key to Item Asset Struct. Item Asset Structs are like
[Asset Structs](#asset-struct), except that `href` is not allowed and at least
two fields must be provided:

| Field Name  | Type           | Description                                                                                                                                                                                  |
| ----------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| title       | `string`       | The displayed title for clients and users.                                                                                                                                                   |
| description | `string`       | A description of the Asset providing additional details, such as how it was processed or created. [CommonMark 0.29](http://commonmark.org/) syntax MAY be used for rich text representation. |
| type        | `string`       | [Media type][media-type] of the asset. See the [common media types][common-media-types] in the best practice doc for commonly used asset types.                                              |
| roles       | `list<string>` | The [semantic roles][asset-roles] of the asset, similar to the use of `rel` in links.                                                                                                        |

See [Item Asset Definition][item-asset] for more.

### Parquet Metadata

stac-geoparquet uses Parquet
[File Metadata](https://parquet.apache.org/docs/file-format/metadata/) to store
metadata about the dataset. All stac-geoparquet metadata is stored under the key
`stac-geoparquet` in the parquet file metadata.

See
[`example-metadata.json`](https://github.com/radiantearth/stac-geoparquet-spec/blob/main/example-metadata.json)
for an example.

A [jsonschema schema file][schema] is provided for tools to validate against.
Note that the json-schema for stac-geoparquet does _not_ validate the
`collection` object against the STAC json-schema. You'll need to validate that
separately.

| Field Name    | Type                    | Description                                                                                |
| ------------- | ----------------------- | ------------------------------------------------------------------------------------------ |
| `version`     | string                  | The stac-geoparquet metadata version. The stac-geoparquet version this dataset implements. |
| `collections` | Map<string, Collection> | A mapping from collection ID to STAC collection objects.                                   |
| `collection`  | STAC Collection object  | **deprecated**. Use `collections` instead.                                                 |

Note that this metadata is distinct from the file metadata required by
[geoparquet].

#### Geoparquet Version

The field `version` stores the version of the stac-geoparquet specification the
data complies with. Readers can use this field to understand what features and
fields are available.

Currently, the only allowed values are `"1.1.0"` and `"1.0.0"`.

Note: early versions of this specification didn't include a `version` field.
Readers aiming for maximum compatibility may attempt to read files without this
key present, despite it being required from 1.0.0 onwards.

#### STAC Collection Objects

To make a stac-geoparquet file a fully self-contained representation, you can
include [STAC Collection][Collection] JSON objects in the Parquet metadata under
the `collections` key. This should be a mapping from Collection ID to Collection
object. As usual, the ID used as the key of the mapping must match the ID in the
Collection object.

Because parquet is a columnar format and stores the union of all the fields from
all the items, we recommend only storing STAC collections with the same or
mostly the same fields in the same stac-geoparquet dataset. STAC collections
with very different schemas should likely be distributed in separate
stac-geoparquet datasets.

#### STAC Collection Object

Version 1.0.0 of this specification included a singular `collection` field that
stored a single STAC collection object. In version 1.1.0, this field is
deprecated in favor of `collections`.

## Referencing a STAC Geoparquet Collections in a STAC Collection JSON

A common use case of stac-geoparquet is to create a mirror of a STAC collection.
To refer to this mirror in the original collection, use an
[Asset Object](https://github.com/radiantearth/stac-spec/blob/master/collection-spec/collection-spec.md#asset-object)
at the collection level of the STAC JSON that includes the
`application/vnd.apache.parquet` Media type and `collection-mirror` Role type to
describe the function of the Geoparquet STAC Co For example:

| Field Name  | Type      | Value                            |
| ----------- | --------- | -------------------------------- |
| href        | string    | s3://example/uri/to/file.parquet |
| title       | string    | An example STAC GeoParquet.      |
| description | string    | Example description.             |
| type        | string    | `application/vnd.apache.parquet` |
| roles       | \[string] | [collection-mirror]\*            |

\*Note the IANA has not approved the new Media type
`application/vnd.apache.parquet` yet, it's been
[submitted for approval](https://issues.apache.org/jira/browse/PARQUET-1889).

The description should ideally include details about the spatial partitioning
method.

## Mapping to other geospatial data formats

The principles here can likely be used to map into other geospatial data formats
(GeoPackage, FlatGeobuf, etc), but we embrace Parquet's nested 'structs' for
some of the mappings, so other formats will need to do something different. The
obvious thing to do is to dump JSON into those fields, but that's outside the
scope of this document, and we recommend creating a general document for that.

[media-type]:
  https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md#asset-media-type
[asset]:
  https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md#asset-object
[asset-roles]:
  https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md#asset-roles
[link]:
  https://github.com/radiantearth/stac-spec/blob/master/item-spec/item-spec.md#link-object
[provider]:
  https://github.com/radiantearth/stac-spec/blob/v1.1.0/collection-spec/collection-spec.md#provider-object
[item-asset]:
  https://github.com/radiantearth/stac-spec/blob/v1.1.0/collection-spec/collection-spec.md#item-asset-definition
[common-media-types]:
  https://github.com/radiantearth/stac-spec/blob/master/best-practices.md#common-media-types-in-stac
[timestamp]:
  https://github.com/apache/parquet-format/blob/master/LogicalTypes.md#timestamp
[parquet-json]:
  https://github.com/apache/parquet-format/blob/master/LogicalTypes.md#json
[arrow-json]: https://arrow.apache.org/docs/format/CanonicalExtensions.html#json
[Collection]:
  https://github.com/radiantearth/stac-spec/blob/master/collection-spec/collection-spec.md#
[schema]:
  https://github.com/radiantearth/stac-geoparquet-spec/blob/main/json-schema/metadata.json
