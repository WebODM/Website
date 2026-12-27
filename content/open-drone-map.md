+++
title = "Open Drone Map: ODM and WebODM"
description = "What is Open Drone Map? Details, costs, how it relates to WebODM, the April 2026 split and where to download WebODM for free."
path = "open-drone-map"
+++

# Open Drone Map

**Open Drone Map** (officially spelled *OpenDroneMap*) is an open source project for turning drone images into maps, point clouds, elevation models and 3D models. Its best known tool is ODM, a command line program.

WebODM used to be part of Open Drone Map, but that is no longer the case. **WebODM now has its own organization and operates independently**. You can read the [announcement](/blog/announcement/) for details.

<div class="text-center my-4">
  <a href="/download/" class="btn btn-primary btn-lg">
    <i class="bi bi-download me-2"></i>Download WebODM (for free)
  </a>
</div>

## WebODM After the Split

Hans van der Kwast has published an excellent video about WebODM's new chapter:

<div class="ratio ratio-16x9 my-4">
  <iframe src="https://www.youtube.com/embed/oKb5efXUqlI" title="Open-Source Drone Mapping for Everyone: WebODM's New Chapter" loading="lazy" referrerpolicy="strict-origin-when-cross-origin" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen style="border-radius: 8px;"></iframe>
</div>

You won't be able to find this information on opendronemap's website.

## Open Drone Map vs WebODM Today

|                    | WebODM                                                                   | Open Drone Map                                             |
| ------------------ | ------------------------------------------------------------------------ | ---------------------------------------------------------- |
| Website            | [webodm.org](https://webodm.org)                                         | opendronemap.org                                           |
| Processing engine  | [ODX](/odx/), a fork led by former core ODM developers | [ODM](https://github.com/OpenDroneMap/ODM)                 |
| Software license   | AGPL-3.0                                                                 | AGPL-3.0                                                   |
| Desktop installers | [Free](/download/)                                                       | Paid                                                       |
| Source code        | [github.com/WebODM](https://github.com/WebODM)                           | [github.com/OpenDroneMap](https://github.com/OpenDroneMap) |

OpenDroneMap sells installers for software based on the WebODM code, under names such as "WebUI" and "OpenDroneMap Desktop". These are not WebODM and are not made by the WebODM team.

<figure class="my-4 text-center">
  <img src="/images/opendronemap-desktop.webp" width="1200" height="1210" loading="lazy" alt="Open Drone Map Desktop on the opendronemap.org installer page, which is not WebODM" style="border: 1px solid #e2e8f0; border-radius: 8px;">
  <figcaption class="mt-2 text-muted">While it may look like WebODM, the screenshot above is not WebODM. Don't get confused.</figcaption>
</figure>


<div class="faq-section mb-4">
<h2 class="faq-heading mb-4">FAQs</h2>
<div class="faq-list">
<details class="faq-item">
  <summary class="faq-question">
    <span>Is Open Drone Map free?</span>
    <svg class="faq-chevron" width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M5 7.5L10 12.5L15 7.5" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
  </summary>
  <div class="faq-answer">
    <p>The ODM source code is free and open source. OpenDroneMap charges for its desktop installers. WebODM's source code and installers are both free.</p>
  </div>
</details>
<details class="faq-item">
  <summary class="faq-question">
    <span>Does WebODM still use Open Drone Map?</span>
    <svg class="faq-chevron" width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M5 7.5L10 12.5L15 7.5" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
  </summary>
  <div class="faq-answer">
    <p>No. WebODM uses <a href="/odx/">ODX</a>, a fork of ODM led by former core developers of Open Drone Map. It is developed separately from ODM.</p>
  </div>
</details>
<details class="faq-item">
  <summary class="faq-question">
    <span>I use ODM or NodeODM. How do I switch?</span>
    <svg class="faq-chevron" width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M5 7.5L10 12.5L15 7.5" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
  </summary>
  <div class="faq-answer">
    <p>See the <a href="https://docs.webodm.org/tutorials/opendronemap-migration-guide/">migration guide</a>.</p>
  </div>
</details>
</div>
</div>

For a shorter summary, see [OpenDroneMap and WebODM](/opendronemap/).
