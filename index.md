---
layout: default
---

<nav id="language-filters">
  <button data-lang="all" class="active">All</button>

{% assign languages = site.posts | group_by: "lang" | sort: "name" %}
{% for language in languages %}
  {% unless language.name == empty %}
    <button data-lang="{{ language.name }}">
      {{ language.name | upcase }}
    </button>
  {% endunless %}
{% endfor %}
</nav>


<ul class="post-list">
  {% for post in site.posts %}
    <li data-lang="{{ post.lang }}">
      <span class="post-meta">
        {{ post.date | date: "%Y-%m-%d" }}
      </span>
      <h3>
        <a href="{{ post.url | relative_url }}">
          {{ post.title }}
        </a>
      </h3>
    </li>
  {% endfor %}
</ul>

<style>
  #language-filters {
    display: flex;
    gap: 8px;
    margin-bottom: 24px;
    flex-wrap: wrap;
  }

  #language-filters button {
    padding: 4px 12px;
    border: 1px solid #aaa;
    border-radius: 4px;
    background: transparent;
    color: inherit;
    cursor: pointer;
    font: inherit;
  }

  #language-filters button.active {
    background: #333;
    color: white;
    border-color: #333;
  }
</style>

<script>
  const buttons = document.querySelectorAll('#language-filters button');
  const posts = document.querySelectorAll('.post-list li');

  buttons.forEach(button => {
    button.addEventListener('click', () => {
      const lang = button.dataset.lang;

      buttons.forEach(b => b.classList.toggle('active', b === button));

      posts.forEach(post => {
        post.hidden = lang !== 'all' && post.dataset.lang !== lang;
      });
    });
  });
</script>
