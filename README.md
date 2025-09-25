Descendant Selectors and Classes in CSS
Description

You can style elements that are inside a specific class by using a descendant selector.

A descendant selector is written with a space between the parent and child selectors.

Example
<div class="block">
    <h2>Title</h2>
    <p>text</p>
</div>
<div class="block">
    <h2>Title</h2>
    <p>text</p>
</div>

.block h2 {
    color: red; /* All h2 elements inside .block */
}
.block p {
    color: green; /* All p elements inside .block */
}


.block h2 selects all <h2> elements inside elements with class block.

.block p selects all <p> elements inside elements with class block.

This allows you to apply styles only to elements nested inside a specific class, not globally.

Task

Given the following HTML code:

<p class="eee">
    text <i>italic</i>
</p>
<p class="eee">
    text <i>italic</i>
</p>
<div class="eee">
    text <i>italic</i>
</div>
<div class="eee">
    text <i>italic</i>
</div>


Apply a style that changes the color of all <i> tags inside elements with the class eee.
