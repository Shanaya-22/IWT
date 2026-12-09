Title: Student Profile Using CSS Selectors

Aim: To design a student profile webpage and understand different types of CSS selectors and the concept of specificity.

Theory:

CSS selectors are patterns used to identify HTML elements that need styling. They allow developers to apply different visual properties to specific elements or groups of elements. Different types of selectors provide flexibility when designing webpages.

An element selector targets HTML elements using their tag names. For example, a body selector applies styling to the body element. A class selector begins with a dot and selects elements that contain a particular class name. An ID selector begins with a hash symbol and selects an element having a specific ID.

An attribute selector targets elements based on the presence or value of a particular attribute. For example, input[type="text"] selects input elements whose type is text. A combined or descendant selector targets elements based on their relationship with other elements. For example, .profile p selects paragraph elements located inside an element having the profile class.

CSS specificity determines which style is applied when multiple CSS rules target the same element. In general, ID selectors have higher specificity than class selectors, and class selectors have higher specificity than element selectors. If two rules have the same specificity, the later rule generally takes priority.

The hover pseudo-class is used to change the appearance of an element when the pointer moves over it. Properties such as background-color, border-radius, padding, margin and text-align help create an organised profile card.

In this practical, different selectors are used to style the student's personal details, skills, contact field and submit button.
