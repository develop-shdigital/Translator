=== SHD Translator – Automatic AI Multilingual ===
Contributors: shdigital
Tags: translation, multilingual, elementor, language switcher, ai
Requires at least: 5.8
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.3.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Translate your whole WordPress / Elementor website automatically. Works without an API key, uses AI (Claude, DeepL, OpenAI) for top quality, and includes an Elementor language switcher.

== Description ==

Activate, choose your languages, drop the Language Switcher widget into your Elementor header. Pages, menus, popups, forms, WooCommerce and SEO tags are translated automatically. Each language gets its own URL (/de/, /fr/, /it/).

* Works out of the box with the free Google engine. No account, no key.
* Claude AI, DeepL, OpenAI-compatible APIs (incl. local Ollama), LibreTranslate and MyMemory supported, with automatic fallback.
* Every text is translated once and stored: later page views are fast and free.
* Full sentences with links and bold text are translated as one unit.
* Visual editor on the page, searchable translations list, export/import.
* Elementor widget with complete style controls, shortcode, menu item, floating switcher.
* SEO: hreflang, html lang, canonical, og:locale, translated titles, meta descriptions and alt texts.
* Your own SEO title and meta description per language for every page, post, product, category and the blog home.
* Content loaded by JavaScript (popups, AJAX, form messages) is translated too.
* Swiss German spelling (ss instead of ß), RTL languages, 79 languages.

= Free engine =

The default engine uses Google's free, unofficial web endpoint. It needs no key, but it has no guarantee and Google may throttle busy servers. The plugin then pauses and finishes in the background; you can also translate waiting texts from your own browser (Tools). For business-critical sites, use Claude or DeepL.

== Installation ==

1. Upload the plugin ZIP under Plugins → Add New → Upload Plugin and activate it.
2. Translator → Languages & Settings: check your languages and save.
3. Add the "Language Switcher" widget to your Elementor header (or use [shd_language_switcher]).
4. Optional: Tools → "Translate the whole website".

== Frequently Asked Questions ==

= How do I keep something untranslated? =

Add the CSS class notranslate (Elementor: Advanced → CSS Classes), a CSS selector in the settings, or add the words to "Never translate these words".

= Are my manual corrections kept? =

Yes. Edited translations are never overwritten automatically.

= I switched to Claude, but the site still shows the old translations =

Stored translations are reused. After saving the new engine, click "Re-translate them with Claude" in the notice on the settings page, or use Tools → "Re-translate with the current engine". The old texts stay online until the new ones are ready; manual edits are kept.

= I chose OpenAI, but texts still come from Google Translate =

The red notice at the top of the admin says why. Most often the OpenAI API account has no credit (the API is billed separately from ChatGPT), the API key is missing, or translations were kept from before a reinstall. Fix the cause and click "Test the saved engine": the texts Google filled in are then redone with OpenAI automatically.

= Can I write my own SEO title and description in each language? =

Yes. Edit the page, post, product or category: the box "SEO title & description per language" has a title and a description field for every language, the original one included. Texts in the original language replace the current ones and are translated into all other languages automatically – the quickest way to give every language a description is to write it once in the original language. Translator → SEO lists all pages of a language for quick editing, and the visual editor on the page has the same fields. "Fill all empty fields with the automatic translation" fills every empty field at once as a starting point; save to keep the texts. Empty fields use the automatic translation. Your texts replace the translated title and meta description (and matching Open Graph / Twitter tags); a description you write is added even when the original page has none.

= Are URL slugs translated? =

Not yet. Translated pages keep the original slug with a language prefix, e.g. /fr/about-us/.

== Changelog ==

= 1.3.0 =
* SEO per language now includes the original language (Translator → SEO, the box on edit screens, category and tag fields). Its title and description replace what the theme or SEO plugin shows on the original pages.
* Original-language SEO texts are translated automatically into all other languages – also a description for pages that had none. Own texts of a language still win. Saving them queues the translations right away, so they are ready before the next visitor and show in the admin.

= 1.2.1 =
* SEO per language: "Fill all empty fields with the automatic translation" in Translator → SEO and in the box on edit screens puts the automatic title and description into every empty field at once, ready to review and save.
* Translator → SEO shows 50 pages at a time and asks before leaving with unsaved changes. Pages not seen yet point to Tools → "Translate the whole website", which records their originals.

= 1.2.0 =
* Own SEO title and meta description per language: in a box on the edit screen of pages, posts, products and other content, on category and tag screens, in the new Translator → SEO overview and in the visual editor. They replace the machine translation of the title, the meta description and matching Open Graph / Twitter tags, and a missing meta description is added.
* The original title and description of each page and their automatic translations are shown next to the fields, with character counters.

= 1.1.0 =
* The admin always sees when and why the free engine translates instead of the selected one (not set up, paused, failing), with the number of texts affected.
* OpenAI: an account without credit or over its spending limit is recognised (no more 2-minute retries while Google translates everything); error codes are used instead of guessing from the message.
* OpenAI: structured outputs on api.openai.com, automatic switch to a simpler answer format for servers that do not support it, tolerant answer parsing.
* AI engines: batches with the wrong number of answers are retried in smaller parts.
* Fallback translations are redone with the selected engine as soon as it works again; service outages no longer use up retries, and texts that ran out of retries are tried again daily (also those stuck with version 1.0).
* "Translate again" only uses the selected engine. Export and import keep the engine of each text.
* API keys: pasted keys are cleaned (spaces, "Bearer "), and a saved key is only dropped when the server really changes.
* Deleting the plugin also clears engine pauses and error records; the plugins screen says what happens to the data.

= 1.0.0 =
* First release.
