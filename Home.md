# Documentation

* [JSON repo schema][schema]

  The repo configuration can be either written by hand or generated using a tool like [Nebula][nb]. Knossos' converter augments that data with checksums and a file list. The result is documented in the second section ("generated repo files"). The client processes the generated files.
* [mod.json schema][mod_schema]
* The [online converter's API](Converter API)
* The embedded browser's [JS API](JS API)
* [fso:// Links](fso: Links)

[schema]: https://github.com/ngld/knossos/tree/develop/converter/schema.txt
[nb]: https://github.com/Hellzed/hlp-nebula
[mod_schema]: https://github.com/ngld/knossos/blob/develop/converter/mod_json_schema.txt