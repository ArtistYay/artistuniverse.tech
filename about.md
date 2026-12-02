---
layout: page-no-sidebar
title: About Me
permalink: /about/
hide_title: true
---

<div class="about-intro">
  <!-- Each row: GIF in its own column on the left, paragraph on the right -->
  <div class="about-row">
    <img src="/assets/images/cloud.gif" alt="" class="icon-gif gif-lightbox">
    <p>
      I am a <strong>security engineer</strong> specializing in cloud and AI. I've been at it for four years now spanning from different industries like financial services, healthcare, media, and real estate.
    </p>
  </div>

  <div class="about-row">
    <img src="/assets/images/security.gif" alt="" class="icon-gif gif-lightbox">
    <p>
      Microsoft 365 and Azure security are my home turf. I get around AWS just fine, so I'm not lost when I leave home.
    </p>
  </div>

  <div class="about-row">
    <img src="/assets/images/open.gif" alt="" class="icon-gif gif-lightbox">
    <p>
      Currently open to <strong> full-time Cloud and AI Security Engineering roles</strong>. Fully remote, permanent roles where I build and ship defensive AI and cloud security automation in a cloud environment, on a team that values working systems over reports. No advisory, consulting, or MSSP work with decks as the deliverable. No GRC, audit, or SOC 2 as the main duty. No heavy on-call or first-responder incident response.
    </p>
  </div>
</div>

## Timeline

{% include timeline.html %}

<div class="gif-lightbox-overlay" id="gifLightbox">
  <img id="gifLightboxImg" src="" alt="">
</div>

<script>
(function() {
  var overlay = document.getElementById('gifLightbox');
  var overlayImg = document.getElementById('gifLightboxImg');

  document.querySelectorAll('.gif-lightbox').forEach(function(gif) {
    gif.addEventListener('click', function() {
      overlayImg.src = gif.src;
      overlay.classList.add('active');
    });
  });

  overlay.addEventListener('click', function() {
    overlay.classList.remove('active');
    overlayImg.src = '';
  });
})();
</script>

<!--
## Accolades

<div class="accolades-grid">
  <div class="accolade-item">
    <img src="https://via.placeholder.com/150/4a5568/ffffff?text=AWS+Builder" alt="AWS Community Builder">
  </div>
  <div class="accolade-item">
    <img src="https://via.placeholder.com/150/4a5568/ffffff?text=Top+5" alt="Top 5 Nominee">
  </div>
  <div class="accolade-item">
    <img src="https://via.placeholder.com/150/4a5568/ffffff?text=Alumni" alt="Alumni">
  </div>
  <div class="accolade-item">
    <img src="https://via.placeholder.com/150/4a5568/ffffff?text=Cloud+Native" alt="Cloud Native Security">
  </div>
  <div class="accolade-item">
    <img src="https://via.placeholder.com/150/4a5568/ffffff?text=Award" alt="Small Business Award">
  </div>
</div>
-->
