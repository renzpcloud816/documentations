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

<img width="161" height="222" alt="image" src="https://github.com/user-attachments/assets/aaf87f11-b168-49d5-a293-20ce6de6914a" />

### 1. Schema
- **What it does:** Adds JSON-LD structured data globally across the site or overrides it with page-specific schema (including parent-to-child cascading and auto-generated `WebPage` schema).
- **Alternative:** **Yoast SEO** (standard `WebPage` schema) + **HFCM** (custom global/page-specific JSON-LD scripts).

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

<img width="1918" height="1636" alt="image" src="https://github.com/user-attachments/assets/d6fd9c16-a668-46b9-b996-34d0c2ba052b" />
<img width="1388" height="753" alt="image" src="https://github.com/user-attachments/assets/fc64cc54-083b-47a6-baec-10d1391a1f39" />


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

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

![Phone Numbers Settings Screenshot](screenshots/phone-numbers.png)

</details>

---

### 3. Social Scripts
- **What it does:** Injects header/footer tracking scripts and outputs social sharing images (`og:image` / `twitter:image`).
- **Alternative:** **HFCM** (header/footer scripts) + **Yoast SEO** (social sharing images).

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

<img width="1918" height="695" alt="image" src="https://github.com/user-attachments/assets/3c14d679-c689-4da6-bcb7-cf46696ab0b2" />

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

<img width="1885" height="626" alt="image" src="https://github.com/user-attachments/assets/df70da86-8972-4544-9eb5-17dfbb4d1c1d" />

</details>

---

### 5. Reviews Schema
- **What it does:** Outputs `Product` JSON-LD schema containing `ratingValue` and `reviewCount` globally or by location silo.
- **Alternative:** **Business Reviews Bundle by RichPlugins**

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

<img width="1770" height="508" alt="image" src="https://github.com/user-attachments/assets/a8b1c413-4eaf-4d43-aac4-82ed1696beb6" />

</details>

---

### 6. Related Translation
- **What it does:** Connects a page to its translated counterpart (e.g., English ↔ Spanish), outputs `<link rel="alternate" hreflang="...">` tags in `<head>`, and powers the header language switcher.
- **Alternative:** **WPML** *(requires site restructuring)*.

<details>
<summary><strong>📸 <u>View Screenshots</u></strong></summary>
<br>

<img width="1764" height="438" alt="image" src="https://github.com/user-attachments/assets/1081a027-5463-4c97-b10b-1a6a134d6ca0" />


</details>
