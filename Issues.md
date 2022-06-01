The tooltip is hard to see on iOS / iPadOS
- it's not great on mobile full stop
- Could display the tooltip along the top/bottom of the viewport
- Could make it more like a menu, you tap once to get a link to click
- Could have a sort of animation that cycles through the tooltips

Here's a minimal solution:
- one of the icon-link's has an extra class, maybe "highlight"
- highlight .tooltiptext and .icon path get the extra rules of hover, but only if icon-links isn't hovered over (I should double check that this works as expected before doing anything else)
- https://www.scriptverse.academy/tutorials/js-add-remove-class.html https://developer.mozilla.org/en-US/docs/Web/API/Element/nextElementSibling https://www.w3schools.com/jsref/prop_element_firstelementchild.asp and https://javascript.info/settimeout-setinterval to cycle through
- make the tooltip more subtle (white-space: nowrap; width: 5px 10px; change background and border and arrow and text colors)
- remove the social-links-info
- for this to work I need to choose a softer grey for the highlight, a slower transition and I MUST find how to fade the tooltip in and out and to fade the icon out as well
It would be nice to set the highlight based on the mouseover at some point