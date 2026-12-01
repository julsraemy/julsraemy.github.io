---
title: "IIIF in Switzerland: A Report Series"
excerpt: "A living panorama of IIIF-compatible platforms and engaged institutions in Switzerland, now in version 1.2 with 28 platforms, from libraries and archives to research infrastructures and museums."
toc: false
categories:
  - posts
tags:
  - IIIF
  - GLAM
  - Cultural Heritage
  - Digital Humanities
  - Switzerland
date: 2026-11-06 09:10:00 +0100
---

In 2019, the Towards IIIF-Compliance Knowledge in Switzerland (TICKS) project at HEG Genève issued a white paper on the deployment of IIIF in Swiss cultural heritage institutions. At the time, the question was whether IIIF had a place in Switzerland, and how institutions could implement the APIs and software to make their resources compatible. Seven years on, the focus is rather on where it is already in use and how.
 
*IIIF in Switzerland: A Landscape of Compatible Platforms and Engaged Institutions* surveys Swiss platforms that publish IIIF resources meeting explicit criteria. It also lists the members of the IIIF Consortium based in Switzerland, such as the Swiss National Data and Service Center for the Humanities (DaSCH) as well as the University of Bern.
 
## A living report
 
<div class="notice--info" markdown="1">
**Note:** like the report, this post is a living one. When a new version of the report is published, I update this post rather than writing a new one: its publication date stays the same, and the changes are added as new sections below.
</div>

The report is intended to be updated over time. Each new survey round will introduce a new major version, with minor versions adding platforms and corrections in between. This means that I don't know if I will update the report every year, but I expect that each survey round will introduce a new major version. The all-versions DOI always points to the latest one: [10.5281/zenodo.23242983](https://doi.org/10.5281/zenodo.23242983).
 
| Version | Date | Platforms | DOI |
|---|---|---|---|
| 1.2 | 1 December 2026 | 28 | [10.5281/zenodo.24721205](https://doi.org/10.5281/zenodo.24721205) |
| 1.1 | 5 November 2026 | 27 | [10.5281/zenodo.23318838](https://doi.org/10.5281/zenodo.23318838) |
| 1.0 | 10 October 2026 | 23 | [10.5281/zenodo.23242984](https://doi.org/10.5281/zenodo.23242984) |

## What's new in version 1.2
 
- Added: Bibliothèque de Genève, Manuscrits et archives privées.
- Books as Data now qualifies with the Presentation API 3.0 (more than 180,000 Manifests, working Content Search 1.0).
- e-rara and e-manuscripta: Content Search 1.0 declared but returning HTTP 404.
- e-newspaperarchives.ch: clearer reason for its demotion (Cloudflare challenge on all IIIF endpoints).
- Platform names in their original language where no English name exists; operators in English.

## What's new in version 1.1
 
- New platforms: Archives de la Ville de Genève, Bibliothèque de Genève (Iconography), e-periodica, the online portal of the Museum of Communication and the PTT Archives, and RISM Online.
- One platform demoted: e-newspaperarchives.ch, whose bot protection has been blocking external IIIF clients.
- A clearer table, with each IIIF API on its own line next to its note.
- A change log (Appendix A).
  
## Help me keep it up to date
 
The panorama is not exhaustive. If you know a Swiss platform that publishes IIIF resources, or spot something out of date, please get in touch. Before suggesting a platform, please check it against the three criteria set out in Section 3 of the report:
 
1. **Compatibility**: Manifests open in a IIIF client (viewer/player) that is not run by the institution itself, and validate against the version declared (warnings are acceptable). For platforms with images only, the Image API must work in an external deep zoom viewer.
2. **Public reach**: It is run by, or is closely associated with, a public service or research institution, such as a library, archive, university, research infrastructure, museum, or foundation, and makes its collections openly accessible.
3. **Swiss anchoring**: The service provider is based in Switzerland or the platform is primarily devoted to Swiss-related collections.
