---
layout: default
permalink: /photography/
---
# Photography

<!-- Every image dropped into _photos/ shows up here automatically, highest number first -->
<div class="photo-grid">
  {% assign photos = site.static_files | where_exp: "file", "file.path contains '/_photos/'" | sort: "path" | reverse %}
  {% for photo in photos %}
  <img src="{{ photo.path | relative_url }}" alt="">
  {% endfor %}
</div>

<!-- Fullscreen viewer, click anywhere or press Esc to close -->
<dialog class="photo-view">
  <img alt="">
</dialog>

<script>
  const view = document.querySelector('.photo-view');
  const viewImg = view.querySelector('img');

  document.querySelectorAll('.photo-grid img').forEach(img => {
    // Each photo's aspect ratio sets how much of its row it takes up
    const fit = () => img.style.setProperty('--ratio', img.naturalWidth / img.naturalHeight);
    img.complete ? fit() : img.addEventListener('load', fit);

    img.addEventListener('click', () => {
      viewImg.src = img.src;
      view.showModal();
    });
  });

  view.addEventListener('click', () => view.close());
</script>

<!-- Justified rows: photos read left to right and fill each row without cropping -->
<style>
  .photo-grid {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-start;
    gap: 12px;
    margin: 40px 0;
  }

  .photo-grid img {
    --row-height: 250px;                   /* Target row height before stretching to fill */
    flex: var(--ratio, 1) 1 calc(var(--ratio, 1) * var(--row-height));
    aspect-ratio: var(--ratio, 1);         /* Same ratio scaling keeps a row the same height */
    min-width: 0;
    height: auto;
    margin: 0;
    cursor: zoom-in;
  }

  .photo-grid::after {
    content: '';
    flex-grow: 1000;                       /* Keeps the last row from stretching huge */
  }

  .photo-view {
    width: 100vw;
    height: 100vh;
    max-width: none;
    max-height: none;
    padding: 0;
    border: none;
    background: transparent;
    cursor: zoom-out;
  }

  .photo-view::backdrop {
    background: rgba(0, 0, 0, 0.9);
  }

  .photo-view img {
    width: 100%;
    height: 100%;
    object-fit: contain;                   /* Shows whole photo without cropping */
  }
</style>
