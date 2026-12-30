<p align="center">
  <a href="https://amrk.pages.dev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/alexandria.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/alexandria-day.svg">
      <img src="assets/alexandria-day.svg" width="100%" alt="Amr Kamaleldin — Mobile and full-stack engineer in Alexandria, Egypt">
    </picture>
  </a>
</p>

<p align="center">
  <a href="#work">Selected work</a> &nbsp; ◇ &nbsp;
  <a href="#tools">Toolkit</a> &nbsp; ◇ &nbsp;
  <a href="#lab">Field notes</a> &nbsp; ◇ &nbsp;
  <a href="#port">Availability ↓</a>
</p>

<h3>Hi, I'm Amr.</h3>
<p>I'm a mobile and full-stack engineer based in Alexandria, Egypt. I build apps with Flutter, Swift and React Native, web interfaces with React and TypeScript, and APIs with .NET.</p>
<p>I like figuring out what happens after you tap <b>Save</b>. In <a href="https://github.com/Amr3006/Voyage">Voyage</a>, that means keeping an itinerary edit safe even if you close the app offline. In <a href="https://github.com/Amr3006/mindscrap">MindScrap</a>, it means finding a saved paper months later from a phrase you remember.</p>
<p><a href="https://amrk.pages.dev/"><b>Explore my portfolio ↗</b></a></p>

<a id="work"></a>
<h2>01 &nbsp; / &nbsp; Selected work</h2>

<a href="https://github.com/Amr3006/mindscrap"><img width="100%" src="assets/mindscrap1.webp" alt="MindScrap — a personal library of notes, images and links across mobile and desktop"></a>

<h3><a href="https://github.com/Amr3006/mindscrap">MindScrap ↗</a> &nbsp; <sub>PERSONAL KNOWLEDGE LIBRARY</sub></h3>

<p>MindScrap brings links, notes, code, images and PDFs into one searchable library. It tags each item and sorts it by topic as you save it.</p>

<code>React</code> <code>TypeScript</code> <code>Cloudflare Workers</code> <code>D1</code> <code>R2</code> <code>Gemini</code>

<details>
<summary><b>Follow a PDF from drop to search</b></summary>
<br>
<ol>
<li><b>Browser</b> · PDF.js reads the text on your device.</li>
<li><b>Worker</b> · The API verifies your Cloudflare Access login, stores the file in R2 and writes its metadata to D1.</li>
<li><b>Library</b> · Gemini titles, summarizes and files the paper by topic. A scheduled job retries failed analysis.</li>
</ol>
<p>Full-text search lets you skip the folder tree and find the paper by a phrase you remember.</p>
</details>

<br>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Amr3006/Mal_App"><img width="100%" src="assets/mal0.webp" alt="MAL Lite seasonal anime charts"></a>
<h3><a href="https://github.com/Amr3006/Mal_App">MAL Lite ↗</a></h3>
<p>Browse seasonal anime, keep a watchlist and post a reaction linked to the show. I built the API client, app state and community feed.</p>
<code>Flutter</code> <code>Cubit</code> <code>Dio</code>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Amr3006/Voyage"><img width="100%" src="assets/voyage.jpg" alt="Voyage group trip planner on desktop and mobile"></a>
<h3><a href="https://github.com/Amr3006/Voyage">Voyage ↗</a></h3>
<p>Plan a trip together, edit the itinerary offline and split expenses across currencies. I built the mobile app to save each edit locally and sync it once when the connection returns.</p>
<code>React Native</code> <code>SQLite</code> <code>PostgreSQL</code>
<p><a href="https://github.com/Amr3006/Voyage/blob/main/docs/portfolio/walkthrough.webm">Watch the 66-second demo ↗</a></p>
</td>
</tr>
</table>

<details>
<summary><b>More from mobile</b> &nbsp; / &nbsp; Swift, shopping and campus life</summary>
<ul>
<li><a href="https://github.com/Amr3006/VinyliOS"><b>Vinyl for iOS</b></a> · I work on an iOS port of the macOS record player, with widgets and Live Activities. This is a fork.</li>
<li><a href="https://github.com/Amr3006/Online_Shop_App"><b>Salla Go</b></a> · A Flutter storefront with category browsing, product pages and saved favorites.</li>
<li><a href="https://github.com/Amr3006/University_Events_App"><b>University Events</b></a> · An app for finding extracurricular events at E-JUST.</li>
</ul>
</details>

<a id="tools"></a>
<h2>02 &nbsp; / &nbsp; Toolkit</h2>

<p align="center">
<a href="https://amrk.pages.dev/#work"><picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/toolkit-light.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/toolkit.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/toolkit-light.webp">
  <img src="assets/toolkit-dark.webp" width="80%" alt="Explore selected work — Mobile (Flutter, Dart, Swift), Web (React, TypeScript) and Backend (C#, .NET, SQL Server)">
</picture></a>
</p>

<a id="lab"></a>
<h2>03 &nbsp; / &nbsp; Field notes</h2>

<p>I'm a fourth-year Computer Science Engineering student at <b>Egypt-Japan University of Science and Technology</b>. A few problems I've worked on outside my own apps:</p>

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
