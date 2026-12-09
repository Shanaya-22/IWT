Practical 21

Title: Responsive College Events Website

Aim: To create a responsive college events website using CSS Flexbox, responsive images and media queries.

Theory:

Responsive web design is an approach used to develop websites that automatically adjust their layout and content according to the screen size and device being used. It ensures that webpages remain readable and usable on desktops, tablets and mobile phones.

CSS Flexbox is used to arrange event cards inside a flexible container. The display: flex property creates a flex container, while justify-content controls the horizontal distribution of items. The flex-wrap property allows cards to move onto another line when there is insufficient space. The gap property creates spacing between the cards.

HTML provides different attributes that help images adapt to different devices. The srcset attribute allows the browser to select from multiple image sources according to the display requirements. The sizes attribute tells the browser how much space an image is expected to occupy at different screen widths.

The loading attribute can be set to lazy so that images are loaded only when they are needed as the user moves through the webpage. This can reduce unnecessary initial loading and improve page performance.

The decoding attribute can be set to async, allowing the browser to decode an image asynchronously rather than delaying other page rendering work.

Media queries are used to change the layout according to screen dimensions. They can adjust the number of cards in a row, image sizes, spacing and other layout properties for tablets and mobile devices.

These techniques help create a responsive college events website that displays event information and images effectively across different devices.
