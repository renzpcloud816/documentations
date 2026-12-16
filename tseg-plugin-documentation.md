# TSEG Plugin — Feature Overview & Alternatives

> [!NOTE]
> **Global Dependency:** This plugin requires **Advanced Custom Fields (ACF) Pro** to register and display all admin options pages and page-level metaboxes.

## Quick-Reference Summary

| Feature | Shortcode / Output | Recommended Alternative |
| :--- | :--- | :--- |
| **Schema** | JSON-LD (`wp_footer`) | **Yoast SEO** + **HFCM** |
| **Phone Numbers** | `[phone-number]`, `[firm-name]` | *Custom Snippet (Required)* |
| **Social Scripts** | Header/Footer scripts & `og:image` | **HFCM** + **Yoast SEO** |
| **Table of Contents** | `[dynamic-toc]` | **Easy Table of Contents** |
| **Reviews Schema** | `Product` + `AggregateRating` JSON-LD | **Business Reviews Bundle** |
| **Related Translation** | `<link rel="alternate" hreflang="...">` | **WPML** *(Requires site restructuring)* |

## Feature Breakdown

### 1. Schema
- **What it does:** Adds JSON-LD structured data globally across the site or overrides it with page-specific schema (including parent-to-child cascading and auto-generated `WebPage` schema).
- **Alternative:** **Yoast SEO** (standard `WebPage` schema) + **HFCM** (custom global/page-specific JSON-LD scripts).

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

![Schema Settings Screenshot](screenshots/schema.png)

</details>

---

### 2. Phone Numbers
- **What it does:** Displays consistent primary, blog, or siloed location phone numbers across all sites so CallRail tracks reliably.
- **Alternative:** Custom PHP snippet.

**Shortcodes:**
```text
[phone-number]
[phone-number linked="true"]
[phone-number numeric="true"]
[firm-name]
```

> [!CAUTION]
> **Migration Risk:** Replace these shortcodes with a custom PHP snippet *before* disabling the plugin, otherwise raw shortcode text will appear on the frontend.

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

![Phone Numbers Settings Screenshot](screenshots/phone-numbers.png)

</details>

---

### 3. Social Scripts
- **What it does:** Injects header/footer tracking scripts and outputs social sharing images (`og:image` / `twitter:image`).
- **Alternative:** **HFCM** (header/footer scripts) + **Yoast SEO** (social sharing images).

> [!TIP]
> **Easiest Deprecation:** This is the least-used feature in the plugin and can be safely replaced right away using HFCM and Yoast SEO.

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

![Social Scripts Settings Screenshot](screenshots/social-scripts.png)

</details>

---

### 4. Table of Contents
- **What it does:** Scans `H2` and `H3` headings into a collapsible accordion with a floating Back-to-Top button and scroll-offset spacing.
- **Alternative:** **Easy Table of Contents**

**Shortcode:**
```text
[dynamic-toc]
```

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

![Table of Contents Settings Screenshot](screenshots/table-of-contents.png)

</details>

---

### 5. Reviews Schema
- **What it does:** Outputs `Product` JSON-LD schema containing `ratingValue` and `reviewCount` globally or by location silo.
- **Alternative:** **Business Reviews Bundle by RichPlugins**

> [!IMPORTANT]
> **SEO Guideline Note:** When migrating to Business Reviews Bundle, keep Rich Snippets schema disabled site-wide to comply with Google's structured data guidelines.

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

![Reviews Schema Settings Screenshot](screenshots/reviews-schema.png)

</details>

---

### 6. Related Translation
- **What it does:** Connects a page to its translated counterpart (e.g., English ↔ Spanish), outputs `<link rel="alternate" hreflang="...">` tags in `<head>`, and powers the header language switcher.
- **Alternative:** **WPML** *(requires site restructuring)*.

> [!WARNING]
> **Theme Dependency:** Check your active theme's `header.php` for `tseg_get_translation_link_data()` and update the header language switcher before disabling this module.

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

![Related Translation Metabox Screenshot](screenshots/related-translation.png)

</details>
