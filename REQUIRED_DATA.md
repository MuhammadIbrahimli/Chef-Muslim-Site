# Content and Assets Needed for the Chef Muslim Website

The site structure and interface are in place, but several restaurant details and menu items still use placeholders or empty data. This checklist describes what is needed to complete the public site.

## 1. Contact information

Provide the real values used in the Contact section and footer:

- **Restaurant address:** full street address, city, and country
- **Phone:** international format, for example `+994 12 123-45-67`
- **Email:** a working address for customer enquiries
- **Opening hours:** the actual schedule, including different hours by day if applicable

Current values are placeholders or examples. Verify them before publishing.

## 2. Social links

Replace placeholder links in the footer with the restaurant's actual profiles:

- Instagram profile URL
- Telegram channel or bot URL
- WhatsApp chat URL or contact number

## 3. Menu

The menu data is currently empty. Add items in `src/utils/menuData.js` to one of these categories:

- `appetizers`
- `main`
- `desserts`
- `sets`

Each item needs a unique ID, name, price, and category. A description is recommended. The dish finder can use optional tags and attributes such as `spicy`, `meat`, `fish`, `vegetarian`, and `light`.

Example:

```js
{
  id: "hummus",
  name: "Hummus with pita",
  description: "Classic hummus with olive oil and spices",
  price: "12 AZN",
  category: "appetizers",
  tags: ["vegetarian", "light"],
  vegetarian: true
}
```

Menu data can be supplied as a spreadsheet, CSV, text list, or JSON. At minimum, include the dish name, price, and category.

## 4. Images

Images are optional, but they make the site more complete:

- **About section:** restaurant interior, kitchen team, or prepared dishes; recommended minimum 800×600 px
- **Menu items:** dish photos; recommended minimum 400×300 px
- **Hero section:** restaurant or food image; recommended minimum 1920×1080 px

Use JPG or PNG. If dish photos are unavailable, the menu cards can retain their current gradient backgrounds.

## 5. Restaurant and assistant content

The About section already has basic translated copy. Provide updated text if the restaurant's story, philosophy, or positioning should be different.

The assistant's responses currently use Russian wording. If multilingual assistant replies are required, provide the approved response content for Azerbaijani and English as well.

## 6. Search metadata

The page title is currently set to a sample description. Provide the final browser/search title and a concise meta description of about 150–160 characters.

## Completion priorities

**Needed before launch:** verified address, phone, email, opening hours, real social links, and at least the main menu items.

**Recommended:** About and menu photography, plus a Hero image.

**Optional improvements:** expanded restaurant copy, SEO description, and reviewed assistant responses in all supported languages.

## Current implementation

The repository already includes the site layout, responsive styles, Russian/Azerbaijani/English interface translations, the dish finder, a contact form, and menu data helpers. Once the restaurant content is supplied, update `src/utils/menuData.js`, the contact and footer components, and the relevant translation entries.