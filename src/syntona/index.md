---
layout: base.njk
eleventyNavigation:
  key: "/syntona/index.md"
  title: "Syntona"
  order: 4
extraHead: |
  <meta property="og:title" content="Syntona – Dataflow Music Performance and Composition" />
  <meta property="og:description" content="An app for web and MacOS with modules for algorithmic composition, synthesis, staff notation editing and more." />
  <meta property="og:image" content="https://softsynth.com/images/syntona_score_envseg.png" />
  <meta property="og:url" content="https://softsynth.com/syntona/" />
  <script>
    (function() {
      function updateSyntonaEnv() {
        var sw = (window.screen && window.screen.width) || 0;
        var sh = (window.screen && window.screen.height) || 0;
        var vw = window.innerWidth || 0;
        var vh = window.innerHeight || 0;
        var maxDim = Math.max(Math.max(sw, sh), Math.max(vw, vh));
        var minDim = Math.max(Math.min(sw, sh), Math.min(vw, vh));
        var isLarge = maxDim >= 1200 && minDim >= 700;

        var root = document.documentElement;
        root.classList.toggle('syntona-large-screen', isLarge);
        root.classList.toggle('syntona-small-screen', !isLarge);

        var isChrome = false;
        if (navigator.userAgentData && Array.isArray(navigator.userAgentData.brands)) {
          isChrome = navigator.userAgentData.brands.some(function(b) {
            return b.brand === 'Google Chrome';
          });
        } else {
          var ua = navigator.userAgent || '';
          isChrome = /Chrome\//.test(ua) && !/Edg\/|OPR\/|SamsungBrowser|Brave|Vivaldi/i.test(ua);
        }
        if (navigator.brave) {
          isChrome = false;
        }
        root.classList.toggle('syntona-non-chrome', !isChrome);
      }

      updateSyntonaEnv();
      window.addEventListener('resize', updateSyntonaEnv);
    })();
  </script>
---

# Syntona - for Music Performance and Composition

## What is Syntona?

Syntona is a flowgraph editor for music that runs on the web and on MacOS.
It has a rich collection of modules for composing, processing MIDI,
designing new sounds and polyphonic instruments,
algorithmic composition,
editing scores using staff notation, and multi-track recording.
It uses the KSyn modular synthesis library for creating sound.

## Run Syntona

Look in the Help menu in the app for examples and tutorials.

Note that this is a Beta release.
If you find a problem, please let us know ASAP on [Discourse](https://syntona.discourse.group/).

<div class="syntona-webapp-links">
<h3>Web App available online <a href="app/">HERE</a>.</h3>
<p>The web version will always be the latest.
If you need to, you can run the <a href="previous/">previous</a> version.</p>
<div class="syntona-chrome-note" role="note">
  <strong>Note:</strong> The Syntona web app works best in Google Chrome.
</div>
</div>

<div class="syntona-screen-warning" role="alert">
  <strong>Web App Unavailable on Small Screens</strong>
  <p>The Syntona web app requires a laptop or desktop screen and does not work on phones or small tablets. Please visit this page on a laptop or desktop computer (Google Chrome recommended) to run the web app.</p>
</div>

### Download Executable from [HERE](download/).

## Join the Syntona discussion on [Discourse](https://syntona.discourse.group/)

## Features

* Free for personal use. [Open source.](https://github.com/philburk/syntona-kc)
* Simple flowgraph interface.
* Jacks have names so you can understand patches more easily.
* Modular synthesizer provided by KSyn.
* Polyphonic instrument design. 
* MIDI input and output.
* Staff notation editor in a "score" module.
* Timeline module for multi-track recording.
* Support for algorithmic composition, scales, and sequencing blocks.
* Advanced synthesis techniques including:
  * Chebyshev waveshaping
  * Granular synthesis and effects
  * Tunable Karplus-Strong string model
  * Bowed string model for violin, etc.
  
![Syntona Score and Envelope](/images/syntona_score_envseg.png)

## Open Source

The source code is available on GitHub [HERE](https://github.com/philburk/syntona-kc).

Syntona is free for creative use under the [AGPL-3.0 license](https://github.com/philburk/syntona-kc?tab=AGPL-3.0-1-ov-file).

The web application may **not** be copied to another website.

## History of Syntona

Syntona is the result of a long evolution:
* 1992 - Wire in HMSL, presented at ICMC.
* 1997 - Wire written in Java using JSyn. Used at 3DO to design DSP algorithms for a video game console.
* 2000's - Wire repurposed for musical performance and sound design.
* 2013-2025 - Syntona written in Java, new architecture
* 2026 - Syntona rewritten in Kotlin+Compose and KSyn so it runs on the web.

## Old Versions

The older Java based versions of Syntona dating back to 2013 can be found in the [archive](oldjava.md).
