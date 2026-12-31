<p align="center">
  <a href="https://amrk.pages.dev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/alexandria.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/alexandria-day.svg">
      <img src="assets/alexandria-day.svg" width="100%" alt="Amr Kamaleldin — Software engineer in Alexandria, Egypt">
    </picture>
  </a>
</p>

<p align="center">
  <a href="#work">Selected work</a> &nbsp; ◇ &nbsp;
  <a href="#tools">Toolkit</a> &nbsp; ◇ &nbsp;
  <a href="#lab">Field notes</a> &nbsp; ◇ &nbsp;
  <a href="#port">Availability ↓</a>
</p>

```text
       |\
      /| \      amr@alexandria:~$ whoami
     /_|__\     Amr Kamaleldin
   \_______/    Software engineer
 ~~~  ~~~  ~~~  Alexandria, Egypt

amr@alexandria:~$ cat about.txt
> I build mobile apps and web platforms.
> I like working on both sides of an API,
  from designing how it handles requests
  to building the screens that use it.
> I study Computer Science Engineering
  at E-JUST and work as a freelancer.

amr@alexandria:~$ ls ~/work
mobile/    web/    backend/
```

<p align="center"><a href="https://amrk.pages.dev/"><b>Explore my portfolio ↗</b></a></p>

<a id="work"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/heading-work-dark.svg">
    <img width="100%" src="assets/heading-work-light.svg" alt="01 — Selected work">
  </picture>
</h2>

<a href="https://github.com/Amr3006/Voyage"><img width="100%" src="assets/voyage.jpg" alt="Voyage group trip planner on desktop and mobile"></a>

<h3><a href="https://github.com/Amr3006/Voyage">Voyage ↗</a> &nbsp; <sub>GROUP TRAVEL PLANNER</sub></h3>

<p>Plan a trip together, edit the itinerary offline and split expenses across currencies. I built the mobile app to save each edit locally and sync it once when the connection returns.</p>

<code>Next.js</code> <code>React Native</code> <code>Expo</code> <code>SQLite</code> <code>PostgreSQL</code>

<p><a href="https://github.com/Amr3006/Voyage/blob/main/docs/portfolio/Case_Study.md">Read the case study ↗</a></p>

<table border="0" style="border: none;">
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Amr3006/mindscrap"><img width="100%" src="assets/mindscrap-hero.jpg" alt="Mindscrap on iPhone in light and dark modes"></a>
<h3><a href="https://github.com/Amr3006/mindscrap">Mindscrap ↗</a></h3>
<p>Save links, notes, code, images and PDFs from your browser or the iOS share sheet. Gemini summarizes each item in your language and files it by topic.</p>
<code>React</code> <code>TypeScript</code> <code>Gemini</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Amr3006/Mal_App"><img width="100%" src="assets/mal-hero.png" alt="MyAnimeList Companion showing anime rankings and a series detail screen"></a>
<h3><a href="https://github.com/Amr3006/Mal_App">MAL Lite ↗</a></h3>
<p>Browse seasonal anime, keep a watchlist and post a reaction linked to the show. I built the API client, app state and community feed.</p>
<code>Flutter</code> <code>Cubit</code> <code>Dio</code>
</td>
</tr>
</table>

<details>
<summary><b>How Mindscrap makes a PDF searchable</b></summary>
<ol>
<li>PDF.js extracts the text and creates a first-page thumbnail on your device.</li>
<li>A Cloudflare Worker verifies your login, stores the file in R2 and saves its metadata in D1.</li>
<li>Gemini adds a title, summary and tags. Full-text search also covers the original text, so you can find a paper by a phrase you remember.</li>
</ol>
</details>

<details>
<summary><b>More from mobile</b> &nbsp; / &nbsp; Swift, shopping and campus life</summary>
<ul>
<li><a href="https://github.com/Amr3006/VinyliOS"><b>Vinyl for iOS</b></a> · I work on an iOS port of the macOS record player, with widgets and Live Activities. This is a fork.</li>
<li><a href="https://github.com/Amr3006/Online_Shop_App"><b>Salla Go</b></a> · A Flutter storefront with category browsing, product pages and saved favorites.</li>
<li><a href="https://github.com/Amr3006/University_Events_App"><b>University Events</b></a> · An app for finding extracurricular events at E-JUST.</li>
</ul>
</details>

<a id="tools"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/heading-toolkit-dark.svg">
    <img width="100%" src="assets/heading-toolkit-light.svg" alt="02 — Toolkit">
  </picture>
</h2>

<p align="center">
<a href="https://amrk.pages.dev/#work"><picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/toolkit-light.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/toolkit.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/toolkit-light.webp">
  <img src="assets/toolkit-dark.webp" width="80%" alt="Explore selected work — Mobile (Flutter, Dart, Swift), Web (React, TypeScript, Next.js) and Backend (C#, .NET, SQL Server)">
</picture></a>
</p>

<a id="lab"></a>
<h2>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/heading-notes-dark.svg">
    <img width="100%" src="assets/heading-notes-light.svg" alt="03 — Field notes">
  </picture>
</h2>

<p>These questions came up in my freelance work and research at <b>Egypt-Japan University of Science and Technology</b> (E-JUST).</p>

<details>
<summary><b>How do you test a Bluetooth app without the device?</b> &nbsp; · &nbsp; Client work</summary>
<p>I built a Flutter app that communicates over Bluetooth Low Energy and a simulator that stands in for the physical device. I handled connection errors and documented both tools for handoff.</p>
</details>
<details>
<summary><b>Can one model see both the road and its lanes?</b> &nbsp; · &nbsp; Computer vision</summary>
<p>On <a href="https://github.com/ibrahimymhafez/yovo">YOVO</a>, our four-person team reimplemented TwinLiteNet and TwinLiteNet+ in PyTorch. I built the shared encoder, attention modules and separate decoders for drivable areas and lane markings. I checked the architecture and compared parameter counts across five model sizes.</p>
</details>
<details>
<summary><b>Can Wi-Fi pick up a breath?</b> &nbsp; · &nbsp; JAC-ECC 2026</summary>
<p>I co-authored <em>Wi-Fi CSI for Contactless Respiratory Sensing: A Task-Specific Study of Deep Models and Evaluation Limits</em>. We compared deep learning models for detecting breathing from changes in Wi-Fi signals. The first author presented our paper at JAC-ECC 2026.</p>
</details>

<a id="port"></a>
<hr>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/monogram-light.svg">
    <img width="32" src="assets/monogram.svg" alt="AK">
  </picture><br>
  <b>Alexandria, Egypt</b><br>
  Open to software engineering internships and junior roles.<br>
  <sub>REMOTE &nbsp; / &nbsp; ON SITE IN ALEXANDRIA</sub><br><br>
  <a href="https://amrk.pages.dev/"><b>amrk.pages.dev ↗</b></a>
</p>
