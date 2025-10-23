# TODAY'S LESSON :HTML Iframes


## 🎯 Learning Objectives

 - By the end of this lesson, students will be able to:

- Explain what an <iframe> is and what it’s used for.

- Embed YouTube videos, Google Maps, and other external content using <iframe>.

- Use key attributes (src, title, width, height, sandbox, loading, allow).

- Make iframes responsive with CSS.

- Understand same-origin policy and iframe security.

- Decide when not to use an iframe.


### 🧠 What Is an <iframe>?

<iframe> stands for inline frame.
It is used to embed another webpage (external or internal) inside your current page.

Think of it as a “window” inside your site showing content from another web address.

## Let's Understand Iframe . What is it , How it works



An <iframe> is a window showing another webpage inside your page. Use it to embed trusted external content (videos, maps, widgets). Keep accessibility in mind by adding a title, improve performance with loading="lazy", and lock down untrusted content with sandbox. Don’t use iframes to compose your own site layout — modern component or server-side approaches are better.


Basic Syntax
<iframe src="https://www.example.com" width="600" height="400" title="Example website"></iframe>

. src — the URL of the page to embed.

. width / height — size of the iframe (in pixels or %).

. title — accessibility text (for screen readers).
This will show example.com inside your web page.


📺 Example 1: Embedding a YouTube Video
<h2>My Favorite Video</h2>
<iframe
  src="https://www.youtube.com/embed/dQw4w9WgXcQ"
  width="560"
  height="315"
  title="YouTube video player"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen>
</iframe>


✅ Notes:

allowfullscreen lets users watch in full-screen mode.

allow specifies permissions for the embedded content.

This is the official YouTube method of embedding.


🗺️ Example 2: Embedding Google Maps
<h2>Find Us on Google Maps</h2>
<iframe
  src="https://www.google.com/maps/embed?pb=!1m18!1m12!..."
  width="600"
  height="450"
  style="border:0;"
  allowfullscreen=""
  loading="lazy"
  referrerpolicy="no-referrer-when-downgrade"
  title="Google Map Location">
</iframe>


✅ loading="lazy" — loads the map only when visible on screen (improves performance).

⚙️ Important Attributes Explained
Attribute	Description
-  src	URL of the page or file to embed
- title	Accessibility label for screen readers
- width / height	Defines size of the iframe
- loading	lazy (load later) or eager (load immediately)
- allowfullscreen	Lets iframe go full-screen
- allow	Permissions (camera, autoplay, etc.)
- sandbox	Security restrictions for untrusted content
- srcdoc	Write mini HTML code directly inside iframe



🔐 Example: Using sandbox
<iframe
  src="https://example.com"
  sandbox="allow-scripts allow-same-origin"
  title="Sandboxed Example">
</iframe>


Restricts what the iframe can do (e.g., run scripts, submit forms).

Increases security — prevents malicious code from affecting your page.


🧱 Example: Using srcdoc

You can put small HTML code directly inside the iframe instead of linking another file.

<iframe
  srcdoc="<h3>Hello World!</h3><p>This is inside an iframe.</p>"
  width="300"
  height="100"
  title="srcdoc example">
</iframe>


This is useful for small demos or sandboxed previews.

⚠️ Same-Origin Policy (Important)

If the iframe content comes from another domain (e.g. YouTube, Google Maps),
your JavaScript cannot access it for security reasons.
(Browser blocks it — this is called the Same-Origin Policy.)

You can still embed it visually, but can’t read or modify its content.


## 🧠 When NOT to Use <iframe>
❌ Avoid Using For	Reason
Building site layout (header, footer, etc.)	Bad for SEO & styling
Loading your own pages	Hard to navigate and link
Embedding untrusted sources	Security risks
Creating dynamic apps	Better use React, Vue, or AJAX

- Use iframes only for trusted, external, visual embeds (videos, maps, dashboards, widgets).