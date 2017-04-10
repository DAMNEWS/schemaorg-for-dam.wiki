Let’s try to map the schema.org vocabulary to DAM metadata standards.

Standards listed in the table below:

* [schema.org](http://schema.org)
* Dublin Core [DCMI Metadata Terms](http://dublincore.org/documents/dcmi-terms/) / [PDF](http://www.iptc.org/std/photometadata/specification/IPTC-PhotoMetadata)
* [IPTC Photo Metadata](https://iptc.org/standards/photo-metadata/iptc-standard/)
* IPTC [Information Interchange Model IIM](https://iptc.org/standards/iim/) / [PDF](http://www.iptc.org/std/IIM/4.1/specification/IPTC-IIM-Schema4XMP-1.0-spec_1.pdf)

Namespace prefixes used in the table below:

* `dc:` = `http://purl.org/dc/elements/1.1/` (Dublin Core Metadata Element Set)
* `dcterms:` = `http://purl.org/dc/terms/` (Dublin Core DCMI Metadata Terms)
* `Iptc4xmpCore:` = `http://iptc.org/std/Iptc4xmpCore/1.0/xmlns/` (IPTC Photo Metadata)
* `Iptc4xmpIIM:` = `http://iptc.org/std/Iptc4xmpIIM/1.0/xmlns/` (IPTC IIM)
* `photoshop:` = `http://ns.adobe.com/photoshop/1.0/` (Adobe XMP)
* `schema:` = `http://schema.org/` (schema.org)

| schema.org | Dublin Core | IPTC Photo Metadata | IIM
| --- | --- | --- | ---
| [schema:description](http://schema.org/description) | [dcterms:description](http://dublincore.org/documents/dcmi-terms/#terms-description), dc:description | dc:description (Description) | dc:description (2:120 Caption/Abstract)
| [schema:name](http://schema.org/name) | [dcterms:title](http://dublincore.org/documents/dcmi-terms/#terms-title), dc:title | dc:title (Title; see also photoshop:headline) | dc:title (2:05 Object Name)