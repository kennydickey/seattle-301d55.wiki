Welcome to ken's seattle-301d55 wiki!

Breakdown of the five basic categories in SMACSS

Base Rules

Base rules define the default styling for how a certain element should look in all occurrences on the page. This is done by applying value to an element using element, descendant, or child selectors along with any pseudo-class.

Example:  a:hover { color: #03F; }

Layout rules

Layout rules are used to determine the layout of major components on the page. Generally this is done by placing a value on ID selectors, but can be done using class selectors when appropriate.

Example: #header, #article, #footer { width: 960px; margin: auto; }

Module Rules

Module rules determine the layout behavior of modules, which are the discrete components in our page that sit inside the main layout components. Modules should exist as standalone components and should be easily moved to different parts of the layout. Only class selectors should be used for these components which will aid us when creating multiples of them.

Example:  .module > h2 { padding: 5px; }

State Rules

State rules augment and override all other styles, so you will often see them on the same element as other selectors, and they will apply along with layout and modular styles. You can recognize them as JavaScript dependancies that denote the state of the program.

Example: <div id="header" class="is-collapsed">

Theme Rules

Theme rules are rules that define the look and feel of your site using colors and images.  These can override any of the previously mentioned types to create the desired effect, including arrangements.

Example:  .mod { border: 1px solid; }

 

*All code examples pulled from: http://smacss.com/book/