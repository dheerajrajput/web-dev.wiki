In CSS, again, the answer is often, “it depends.” Rems are but one tool in your tool bag. An important part of mastering CSS is learning when to use which tool. My default is to use rems for font sizes, pixels for borders, and ems for most other measures, especially paddings, margins, and border radius (though I favor the use of percentages for container widths when necessary).

Because of the problems you’ve just encountered, the default box model isn’t what you’ll typically want to use. Instead, you’ll want your specified widths to include the padding and borders. CSS allows you to adjust the box model behavior with its box-sizing property.

By default, box-sizing is set to the value of content-box. This means that any height or width you specify only sets the size of the content box. You can assign a value of border-box to the box sizing instead. That way, the height and width properties set the combined size of the content, padding, and border, which is exactly what you want in this example.

To achieve the layout on the right, you’ll need to establish something called a block formatting context for the media body. A block formatting context (sometimes called a BFC) is a region of the page in which elements are laid out. A block formatting context itself is part of the surrounding document flow, but it isolates its contents from the outside context. This isolation does three things for the element that establishes the BFC:

https://lucybain.com/blog/2015/css-block-formatting-context/ 
https://medium.com/@ritz078/block-formatting-contexts-in-css-3a9555355019


 an adjacent sibling combinator, which is a method similar to the lobotomized owl from
