Title: Restaurant Food Menu Using Flexbox

Aim: To design a restaurant food menu using CSS Flexbox and create a responsive layout for different screen sizes.

Theory:

Flexbox, also known as the Flexible Box Layout, is a CSS layout model used to arrange elements inside a container. It makes it easier to align, distribute and organise items in rows or columns. It is particularly useful for creating menus, navigation bars, cards and responsive layouts.

The display: flex property converts an element into a flex container. Its direct child elements become flex items. The flex-direction property determines the direction in which items are arranged. The row value arranges items horizontally, while the column value arranges them vertically.

The flex-wrap property allows items to move onto another line when there is insufficient space in the container. The justify-content property controls the alignment of items along the main axis, while align-items controls their alignment along the cross axis. The gap property adds space between flex items.

The flex property can control how an item grows, shrinks and occupies available space. This helps food cards adjust their dimensions according to the available width.

In a restaurant menu, Flexbox is used to arrange food cards containing images, names, descriptions, prices and order buttons. The object-fit property helps images fit properly inside their containers without distorting their appearance.

A media query is used to change the layout on smaller screens. In this practical, when the screen width is 600 pixels or less, the food cards are arranged vertically instead of horizontally. This makes the menu suitable for mobile devices.
