Positioning:

static : Static positioning is the default positioning model for elements. They are displayed in the page where they rendered as part of normal HTML flow. Statically positioned elements don't obey left, top, right and bottom rules:

Relative positioning allows you to specify a specific offset (left, top etc) which is relative to the element's normal position in HTML flow. So if I have a textbox inside a div I could apply relative positioning on the textbox to have it display at specific place relative to where it would normally be placed within the div:


Absolute :  With position: absolute, an element ignores the normal document flow. However, instead of being positioned relative to the viewport (like with position: fixed), it’s positioned relative to the nearest positioned ancestor (a positioned ancestor is any element with a position value besides static, the default).

Fixed : Elements with position: fixed do not adhere to the normal render flow of the document. Instead, fixed elements are positioned relative to the viewport. You can use the top, right, bottom, and left properties to set the fixed element's final position.

Static : Static is the default position for HTML elements. Elements with position: static are positioned based on the normal flow of the page

Float vs clear
The float CSS property places an element on the left or right side of its container, allowing text and inline elements to wrap around it. The element is removed from the normal flow of the page, though still remaining a part of the flow (in contrast to [absolute positioning]


Inline vs Block vs Inline Block

Inline elements: Does not start on the new line, does not take height and width attributes
Block elements: Starts on new line and take height and width attributes
Inline block elements: Does not start on the new line and take height and width attributes.



