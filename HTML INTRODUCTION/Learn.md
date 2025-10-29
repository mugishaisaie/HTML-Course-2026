## HTML Foundations: Before the Structure
🌍 What is HTML?

HTML (HyperText Markup Language) is the standard language used to build web pages.
It gives structure to the content — telling the browser what each part of the page means, not how it looks (that’s CSS’s job).














## HTML STRUCTURE


*DOCTYPE*: This is used to tell browsers which version of HTML you're using.



*html Element*: This represents the top level element or the root of an HTML document. To specify the language for the document, you should use the lang attribute.


*head Element*: The head section contains important meta data which is behind-the-scenes information needed for browsers and search engines.



*meta Elements*: These elements represent your site's metadata. These element have details about things like character encoding, and how websites like Twitter should preview your page's link and more.



*title Element*: This element is used to set the text that appears in the browser tab or window.



*UTF-8 character encoding*: UTF-8, or UCS Transformation Format 8, is a standardized character encoding widely used on the web. Character encoding is the method computers use to store characters as data. The charset attribute is used inside of a meta element to set the character encoding to UTF-8.



##  1. HTML Elements

An HTML element is the complete piece of code that defines part of a webpage.

➡️ It usually starts with an opening tag, contains content, and ends with a closing tag.

Example:

<p>This is a paragraph.</p>


<p> → opening tag

</p> → closing tag

This is a paragraph. → content

The whole thing (<p>...</p>) is an HTML element

✅ Think of an element as a container for content.

##  HTML Tags

Tags are the keywords inside angle brackets that tell the browser what type of element it is.

Example:

<h1>Welcome</h1>


Here:

<h1> is the opening tag

</h1> is the closing tag

Together they create an h1 element

👉 Tags usually come in pairs, but some tags are self-closing (like <img />, <br />, or <input />).

⚙️ 3. HTML Attributes

Attributes give extra information about an element.
They are always written inside the opening tag.

Example:

<img src="photo.jpg" alt="Profile photo">


src and alt are attributes

"photo.jpg" and "Profile photo" are their values

✅ Attributes always follow this pattern:

name="value"


Common examples:

href → link destination (for <a>)

src → image source (for <img>)

alt → image description

class and id → used by CSS and JavaScript

##  4. Types of Elements
a. Block-level Elements

Start on a new line

Take full width

Examples: <div>, <p>, <h1>–<h6>, <section>, <article>

b. Inline Elements

Do not start on a new line

Only take as much width as needed

Examples: <span>, <a>, <strong>, <em>, <img>

🏗️ 5. The Concept of Nesting

Elements can be placed inside other elements — this is called nesting.

Example:

<p>This is a <strong>very important</strong> message.</p>


Here, the <strong> tag is nested inside the <p> tag.


<p><em>Text</p></em>

## HTML5 Semantic Elements

HTML5 introduced semantic tags — tags that describe their meaning to both the browser and developers.

Examples:

Tag	Meaning
<header>	Top section of a page or article
<nav>	Navigation links
<section>	Logical section of content
<article>	Independent piece of content
<aside>	Side information or ads
<footer>	Bottom of the page

✅ These make code more readable and improve SEO (search engine optimization).

## Comments

Comments help explain code.
They are ignored by the browser.

<!-- This is a comment -->
<p>Hello World!</p>


Use comments to document your code, especially when teaching or working in teams.

## Summary Table
Term	Description	Example
Element:	The full structure (tag + content + closing tag)	<p>Hello</p>
Tag	:The markup keyword inside < >	<p>
Attribute:	Extra information inside the opening tag	<img src="pic.jpg">
Nesting	Putting one element inside another	<p><em>Text</em></p>
Semantic tag	Element that describes its meaning	<article>, <footer>
💡 