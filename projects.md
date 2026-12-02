---
layout: default
---
# Projects

<div class="project-grid">
  {% for project in site.projects %}
  <div class="project-card">
    <a href="{{ project.url | relative_url }}">
      <!-- Fallback image logic if a specific project doesn't have an image defined -->
      <img src="{{ project.image | default: '/assets/images/default-project.jpg' | relative_url }}" alt="{{ project.title }}">
      <span class="project-title">{{ project.title }}</span>
    </a>
  </div>
  {% endfor %}
</div>

<!-- Styling to handle the 2xN column layout -->
<style>
  .project-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr); /* 2 equal-width columns */
    gap: 30px;                             /* Space between cards */
    max-width: 800px;                      /* Restricts grid size to center it */
    margin: 40px auto;                     /* Centers the grid container in the main column */
  }

  .project-card a {
    display: flex;
    flex-direction: column;                /* Stack elements vertically */
    align-items: center;                   /* Centers image and text horizontally */
    text-align: center;                    /* Centers wrapped text strings */
    text-decoration: none;
    color: #0056b3;                        /* Matches standard hyperlink styling */
  }
  
  .project-card a:hover .project-title {
    text-decoration: underline;            /* Hover feedback for text */
  }

  .project-card img {
    width: 100%;                           /* Responsive width scaling */
    max-width: 350px;                      /* Max size boundary */
    height: 200px;                         /* Fixed height to keep uniform grid alignments */
    object-fit: cover;                     /* Crops images clean without stretching */
    border-radius: 6px;
    margin-bottom: 12px;
  }

  .project-title {
    font-weight: 500;
    line-height: 1.4;
  }

  /* Drop to 1 column layout on mobile screens */
  @media (max-width: 600px) {
    .project-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
