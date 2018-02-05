Each descriptor needs to specify a descriptor _version _(referring to the version of the corresponding schema) and a descriptor _type_.
The descriptor type allows MANO systems or other applications to understand immediately and unambiguously what kinds of files are included in a package.

The descriptor type depends on the organization and the file type. The following are examples for descriptor type prefixes for different organizations (as defined [here](https://github.com/sonata-nfv/tng-schema/wiki/PkgSpec_LATEST#list-of-pre-defined-tags)):

| Name                            | Prefix               |
|---------------------------------|----------------------|
| 5GTANGO specific files          | `eu.5gtango`         |
| SONATA-NFV specific files       | `eu.sonata`          |
| OSM specific files              | `etsi.osm`           |
| ONAP specific files             | `lf.onap`            |
| OpenBaton specific files        | `fokus.openbaton`    |

The suffix of the descriptor type depends on the file (VNFD, NSD, etc), similar to [this list](https://github.com/sonata-nfv/tng-schema/wiki/PkgSpec_LATEST#5gtango-specific-mime-types):

| Name                                   | Suffix                                 |
|----------------------------------------|----------------------------------------|
| NFV advanced package descriptor (NAPD) | `.napd`         |
| Network service package                | `.nsp`  |
| Network function package               | `.vnfp` |
| Test definition package                | `.tdp`  |
| Test result package                    | `.trp`  |
| Reference file                         | `.ref`          |
| Network service descriptor             | `.nsd`          |
| Virtual network function descriptor    | `.vnfd`         |
| Test descriptor                        | `.tstd`         |
| Network slice template                 | `.nst`  |

For example, a 5GTANGO network service descriptor has descriptor type `eu.5gtango.nsd`.

_Currently, these descriptor types are not enforced by the schema and any string is possible. In the future, they can be enforced by defining descriptor type options based on all possible permutations of organization prefix and type suffix._
