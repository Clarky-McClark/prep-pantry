# Preppers Pantry

A free web app for keeping emergency food and water in date, rotating stock, and checking that a household has 10 days of supplies.

- Scan barcodes with the phone camera; product details come from Open Food Facts.
- Expiry dates are read automatically from GS1 QR / Data Matrix codes when present, otherwise picked in a 3-tap date screen.
- 10-day checks for water, calories, protein, Eatwell food groups, no-cook food, and cat and dog food.
- No accounts. Each household's data stays on its own device, with backup and restore.

Open the hosted link, then "Add to Home screen" to install.

Barcode reading fallback uses [@zxing/library](https://github.com/zxing-js/library) 0.21.3 (Apache-2.0), bundled as `zxing.min.js`.
