Let’s try to map the schema.org vocabulary to DAM metadata standards.

Standards listed in the table below:

* [schema.org](http://schema.org)
* Dublin Core [DCMI Metadata Terms](http://dublincore.org/documents/dcmi-terms/)
* [IPTC Photo Metadata](https://iptc.org/standards/photo-metadata/iptc-standard/) / [PDF](http://www.iptc.org/std/photometadata/specification/IPTC-PhotoMetadata)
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
| [schema:dateCreated](http://schema.org/dateCreated) | [dcterms:created](http://dublincore.org/documents/dcmi-terms/#terms-created) | photoshop:DateCreated (Date Created) | photoshop:DateCreated (2:55 Date Created, 2:60 Time Created)
| [schema:description](http://schema.org/description) | [dcterms:description](http://dublincore.org/documents/dcmi-terms/#terms-description), dc:description | dc:description (Description) | dc:description (2:120 Caption/Abstract)
| [schema:keywords](http://schema.org/keywords) | [dcterms:subject](http://dublincore.org/documents/dcmi-terms/#terms-subject), dc:subject | dc:subject (Keywords; see also Iptc4xmpCore:SubjectCode) | dc:subject (2:25 Keywords; see also Iptc4xmpIIM:IIM2-015 2:15 Category)
| [schema:name](http://schema.org/name) | [dcterms:title](http://dublincore.org/documents/dcmi-terms/#terms-title), dc:title | dc:title (Title; see also photoshop:headline) | dc:title (2:05 Object Name)