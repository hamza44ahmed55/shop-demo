# shop-demo

A one-page website for a phone repair shop in Aswan, in Arabic and right to left.

This is a design demo. The shop name, the prices and the phone number are fictional, the buttons open a dialog that says so, and the page belongs to no real business.

Live: https://hamza44ahmed55.github.io/shop-demo/

![The page on a phone](screenshot.png)

## What is in it

`index.html` holds the whole page: the hero, the services, the prices, how the work is done, the location link, a call bar fixed to the bottom on phones, and the demo dialog. The styles and the script are inside the same file. No build step, no dependencies, and it makes no network requests, so it opens from a file.

## What I would change for a real shop

- A real phone number and a WhatsApp link instead of the demo dialog, because most customers here message rather than call.
- Real photos of the shop and of finished repairs, not illustrations.
- Prices from the owner with the date they were set, since repair prices move.
- The real working hours, including Friday prayer.
- A short form that sends the request straight to WhatsApp, so the customer does not have to type the message.
