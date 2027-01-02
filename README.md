# Jewellery best sellers

The 20 best sellers and the 20 newest pieces from each of 155 Indian jewellery brands, with photos, prices and links to each product: 6,194 in all. JewelsMars has 60 best sellers.

- **[Newest pieces](https://rakshit028.github.io/jewellery-best-sellers/#newest)**: what each shop added last
- **[A little different](https://rakshit028.github.io/jewellery-best-sellers/#different)**: 59 brands with an idea or a look of their own
- **[Classic and everyday](https://rakshit028.github.io/jewellery-best-sellers/#classic)**: 68 brands
- **[Wholesale](https://rakshit028.github.io/jewellery-best-sellers/#wholesale)**: 28 sites that supply shops and resellers, busiest first, with their minimum orders and what sells most

**Open the site: https://rakshit028.github.io/jewellery-best-sellers/**

- Every list was read from the brand's own Shopify store: the best sellers on 31 December 2026, and JewelsMars, the newest pieces and all stock on 2 January 2027. Prices and stock don't update by themselves.
- The newest pieces are the 20 that a shop added last, in Shopify's own "Date, new to old" order, with the day each was added. Newer clothes, home pieces, kits and offers are left out. Name, price, stock and date of each one matched the product's own page data on the shop's site.
- Brands that couldn't be checked with Shopify aren't shown.
- Every piece says what it is: earrings, a ring, a bracelet and so on. The name of the product decides, or its photo where the name doesn't say. Marked pieces are grouped by type.
- Sold-out pieces say since when, as far as Shopify shows it.
- Tap the star to mark a piece, and write a note next to it. A number such as 3.2 is read as yuan and shown in rupees, at the day's market rate or one you type in.
- On the marked pieces, write how many to order. The page multiplies each quantity by the China price and adds up the whole order in yuan and rupees. Shipping, duty and GST are not included.
- Marks are live. Type a name and go live, and everyone who has the page open sees each star, note and quantity the moment you make it. Anyone can join in.
- The page has no server of its own. Each person's device signs one record with their name and marks and keeps it on a few free public servers ([Nostr](https://nostr.com) relays, kind 30078). The record is encrypted with a key that is in the page, so it is as public as the page itself. `marks.json` holds the marks from before this, and shows until their owner goes live.
- Photos load from the brands' own stores. Photos and names belong to the brands.

`index.html` is the page, `products.json` holds the lists, and `signatures.js` is [noble-secp256k1](https://github.com/paulmillr/noble-secp256k1) (MIT License).
