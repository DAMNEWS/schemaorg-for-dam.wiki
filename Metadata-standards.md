Let’s try to map the schema.org vocabulary to DAM metadata standards.

Standards listed in the table below:

* [schema.org](http://schema.org), prefix: `schema:` = `http://schema.org/`
* Dublin Core [DCMI Metadata Terms](http://dublincore.org/documents/dcmi-terms/), prefix: `dcterms:` = `http://purl.org/dc/terms/`
* [IPTC Photo Metadata](https://iptc.org/standards/photo-metadata/iptc-standard/), prefixes: `Iptc4xmpCore:` = `http://iptc.org/std/Iptc4xmpCore/1.0/xmlns/`, `dc:` = `http://purl.org/dc/elements/1.1/`, `photoshop:` = `http://ns.adobe.com/photoshop/1.0/`

| schema.org | Dublin Core | IPTC Photo Metadata
| --- | --- | ---
| [schema:name](http://schema.org/name) | [dcterms:title](http://dublincore.org/documents/dcmi-terms/#terms-title)  | dc:title