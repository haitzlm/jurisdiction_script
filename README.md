<h1>Instructions</h1>
This script gets installed on the home page of UCBA and Clermont.
Use the "Script" element.
Put as close to closing body tag as possible.
Here's what it does:

Chat Widget Override (AEM)
Purpose

Some cross-jurisdictional pages must use Springshare (LibAnswers) chat instead of the default Ocelot (MaxAI) chat.

However, the Ocelot widget is loaded globally in the base AEM template, which is inherited by all pages.

Because of this inheritance, child templates cannot prevent Ocelot from loading.
They can only override or hide it after the page renders.

This script handles that override.

What This Script Does

The script:

Loads the Springshare chat widget

Finds any Ocelot (.MaxAI) elements

Hides them

Continues watching the page and hides them again if they appear later

Important Behavior

This is visual suppression only.

Behavior	Result
Ocelot downloads	Yes
Ocelot JavaScript runs	Yes
Network requests occur	Yes
Ocelot visible to users	No (hidden)

The widget is still loaded and executed — it is simply not displayed.

Why This Is Necessary

Template inheritance:

Base template (loads Ocelot globally)
   └── Section template
        └── Subsection template
             └── This page (needs Springshare instead)


Since Ocelot is injected at the base template level, lower templates:

cannot remove the script

cannot stop it from loading

cannot disable execution

They can only hide it after render.

Script Overview
Load Springshare
<script src="https://ucba.libanswers.com/load_chat.php?hash=..."></script>


Adds the LibAnswers chat widget.

Hide Ocelot Elements
function hideElements() {
  var chatTools = document.querySelectorAll(".MaxAI");
  chatTools.forEach(function(chatTool) {
    chatTool.style.display = "none";
  });
}


Targets Ocelot containers and hides them using display: none.

Handle Dynamically Injected Widgets
var observer = new MutationObserver(function() {
  hideElements();
});


Some chat widgets load asynchronously.

A MutationObserver watches the DOM and re-hides Ocelot if it is added later.

Summary

This script:

loads Springshare

hides/hooks any .MaxAI (Ocelot) elements

continuously suppresses them as the DOM changes

It ensures only Springshare is visible on these pages while the inherited Ocelot widget remains hidden.

If you'd like, I can also format this into a shorter “inline comment block” version to paste directly above the script in AEM for future maintainers
