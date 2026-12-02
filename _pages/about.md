---
layout: about
title: about
permalink: /
subtitle: Research Software Engineer · Aalto University

profile:
  align: right
  image: profile_pic.jpeg
  image_circular: false # crops the image to make it circular

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

### {Science, Data, Software}

Call me [Nguyen](https://www.youtube.com/shorts/qCDNJUHRlaM).
<button type="button" class="tts-btn" onclick="speakText('Nguyen')">🔊</button>

<script>
  function speakText(text) {
    if (!('speechSynthesis' in window)) {
      alert('Text-to-speech is not supported in this browser.');
      return;
    }

    window.speechSynthesis.cancel();

    const u = new SpeechSynthesisUtterance(text);
    u.lang = 'en-US';
    u.rate = 1.0;
    u.pitch = 1.0;

    window.speechSynthesis.speak(u);
  }
</script>

I am a [Research Software Engineer](https://ukrse.github.io/who.html) at [Aalto University](https://www.aalto.fi/), funded by the LUMI AI Factory and affiliated with the [ELLIS Institute Finland](https://www.ellisinstitute.fi/).

My expertise spans **machine learning, MLOps, and scientific computing**. In particular, I help researchers optimize machine learning training and computational performance, design automated and reproducible research workflows, and build portable, containerized computing environments for scalable research. 

I earned my PhD in Computer Science from Aalto University in 2026, under the supervision of [Dr. Talayeh Aledavood](https://talayeh.xyz/) at the [DigiTraces Lab](https://www.digitraceslab.com/). My [dissertation](https://aaltodoc.aalto.fi/items/d0cd3534-4e5f-4ea3-8fb9-e11e0fa6953f) studies how longitudinal data from smartphones and wearable devices can be used to characterize daily routines and analyze mental health.

Before moving into research, I worked as a **Senior iOS Developer** at [ParkMan](https://parkman.io), a Finnish parking management platform. There, I worked on product engineering and roadmap, mobile architecture, CI/CD, and large-scale modernization of the iOS codebase.

