=== WP Affiliate Disclosure ===

Contributors: mojofywp
Requires at least: 6.6
Requires PHP: 7.4
Tested up to: 7.2
Stable tag: 2.0.1
Tags: affiliate disclosure, ftc disclosure, affiliate, amazon affiliate, disclosure statement
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Show a clear affiliate disclosure on every post that needs one. Write it once, set a rule, and new posts get it automatically.

== Description ==

**Every affiliate post needs a disclosure, and the one you forget is the one that counts.**

WP Affiliate Disclosure adds your disclosure to the posts that need it, in the spot readers see before they click a link. You write the statement once and choose which posts it belongs on. From then on, every matching post shows it, including the ones you publish next month.

It's built for bloggers and niche site owners who earn from Amazon Associates and other affiliate programs, and who would rather write than paste the same paragraph into every post.

Trusted on 1,000+ sites. [See it on live posts](https://www.mojofywp.com/wp-affiliate-disclosure/demo/).

= How it works =

1. **Write your disclosure.** Start from the FTC or Amazon Associates template, or write your own. Add links and bold text without touching HTML.
2. **Choose where it shows.** All posts, chosen categories or tags, chosen posts, or a custom post type such as reviews or products.
3. **Turn the rule on.** The live preview shows exactly what readers will see, and the rules table tells you how many posts each rule appears on.

= Readers see it before they click =

Put the disclosure at the top of the post, at the bottom, or both. With Pro, place it after the first, second or third paragraph, right above the links that earn you money, or anywhere you like with a shortcode.

= One setting covers the whole site =

Rules target posts by type, category, tag or ID, so a new post in your Reviews category picks up its disclosure on publish. You don't have to remember it, and neither does anyone else who writes for you.

= Looks like part of your site, and everyone can read it =

Pick Soft, Outline, Banner or Inline, or let it match your theme, and set its colours once in Style. The contrast check tells you if the text is hard to read, and accessible markup labels each disclosure as a note for screen readers.

= Change one post without breaking the rule =

The post sidebar shows which rule applies to the post you're editing. From there you can turn the disclosure off for that post, or give it different text, placement or style. For a post that needs its own wording, drop in the Affiliate Disclosure block or one of its two ready-made patterns.

= Know why a disclosure is (or isn't) showing =

Click "Why this disclosure?" under any post in your Posts list, or open Help > "Why isn't it showing?". It names the rule or block behind the post and the reason, so you can answer the question in seconds instead of guessing.

= Move your setup to another site in a minute =

Export your rules, templates and style as a file, and import it on another site. You see a preview of every change before anything is written, and you can merge with what's there or replace it with a backup kept.

= Free and Pro =

The free plugin gives you one rule, which is enough for one disclosure across your whole site, shown before or after the content.

Pro gives you:

* Unlimited rules, so each kind of post gets its own disclosure (an Amazon notice on reviews, a general one everywhere else).
* Placement after paragraph 1, 2 or 3, and by shortcode.
* More than one post type in a single rule.
* Exceptions that skip chosen posts, categories or tags.
* Control over which rule wins when two match the same post.

Pro starts at $9.99 a year for one site. If Pro ever ends, every rule you made keeps showing exactly as it is. [See Pro plans](https://www.mojofywp.com/wp-affiliate-disclosure/).

= A note on compliance =

The plugin helps you show clear, noticeable disclosures in line with FTC guidance on endorsements and affiliate links. Whether your wording is right for your situation is a legal question, and nothing in this plugin is legal advice.

== Installation ==

1. In your WordPress admin, go to Plugins > Add New and search for "WP Affiliate Disclosure".
2. Click Install Now, then Activate.
3. Open WP Affiliate Disclosure > Disclosure rules and follow the setup step to create your first rule.

== Frequently Asked Questions ==

= Does this make my site FTC compliant? =

It puts a clear, visible disclosure on every post you choose, in the place readers see before they click, which is what FTC guidance asks for. You choose the wording. If you're unsure whether your wording covers your situation, check with a lawyer; this plugin isn't legal advice.

= Does it work with Amazon Associates? =

Yes. The rule editor includes an Amazon Associates template, and the block comes with an Amazon Associates pattern. Edit either to suit your site.

= What does Pro add? =

Unlimited rules, placement after paragraph 1 to 3 or by shortcode, several post types per rule, exceptions for chosen posts, categories or tags, and control over which rule wins when two match. The free plugin is limited to one rule shown before or after the content.

= What happens if my Pro licence ends? =

Every rule keeps showing exactly as it is, including its exceptions and placements. To edit a rule that uses a Pro setting, pick a free option or renew.

= Will it slow down my site? =

The disclosure is added to the post as WordPress builds the page, with no external scripts or web fonts. Since 2.0 the plugin no longer loads Font Awesome.

= Does it work with my theme or page builder? =

It works with themes that use WordPress's standard post content, which is most of them. Builders that skip the standard content filter, such as Oxygen, need the Affiliate Disclosure block or the `[affiliate_disclosure]` shortcode placed in the template.

= Does it work with the Classic Editor? =

Yes. Automatic disclosures, the `[wpadc]` and `[affiliate_disclosure]` shortcodes and your rules work as before. The block, sidebar and patterns appear only in the Block Editor.

= My disclosure isn't showing on any posts =

Check that you have a Live rule, that its placement is set, that the post type and conditions match the post you're viewing, and that page or CDN caches are cleared. Help > "Why isn't it showing?" checks any post and tells you which rule applies and why.

= My disclosure shows on the wrong pages =

Review the rule's conditions. Taxonomy targeting uses slugs and post targeting uses post IDs. On Pro, the rule order decides which rule wins when more than one matches.

= Can I add links or images to the statement? =

Yes. Use the Add link button under the disclosure text to link to a page, a post or any https:// address, such as your full disclosure policy. Basic HTML such as links, bold and images also works.

= What happens if I add the block to a post that already has an automatic rule? =

The block wins, so the post shows one disclosure. Automatic insertion is skipped only when the block would actually show a disclosure; an empty or broken block never removes your automatic one.

= How do per-post overrides work? =

In the editor sidebar you can turn off the disclosure for a post, or override its text, placement or style. An override applies to every automatic rule that matches that post. If you set a placement, only the first matching rule is shown, once, at that position. The `[wpadc]` shortcode in the post also uses the override text and style unless the shortcode sets its own `text`, `template`, `style` or `rule` attribute; `[wpadc rule="N"]` always shows rule N's own text and style.

= Where is Import / Export, and how do I move to a new site? =

Under WP Affiliate Disclosure > Tools. Export downloads a JSON file with your rules, templates, settings and style. On the new site, Import shows a preview before anything is written; choose Merge to add to existing rules or Replace to overwrite them (a backup of what was replaced is kept). Rules that target specific posts or terms are matched by slug, and anything that can't be found is listed as a warning. On the free plugin, an import keeps one rule.

= I put the disclosure block in a header or footer template part =

Header: the block's disclosure is shown and the automatic one is skipped. Footer: both may show (a duplicate, never a missing disclosure). The same holds for a block placed directly in the template: before the Post Content block it replaces the automatic disclosure, after it both show. To stop the duplicate, add `add_filter( 'wpadc_post_has_disclosure_block', '__return_true' );` for the affected post types, turn on "Disable for this post", or use a rule whose placement is shortcode only.

= I hid the disclosure block (or the group it is in) =

A hidden block doesn't count as a disclosure, so the automatic disclosure is shown instead and is never missing. If the block is hidden only on some screen sizes, both may show where the block is visible. Leave the block visible everywhere, or turn on "Disable for this post".

= What happens to the block if I deactivate the plugin or go back to 1.4? =

The block saves a plain-text copy of its disclosure in the post. While the plugin is active the copy is never shown. If the plugin is deactivated or rolled back to 1.4.x, WordPress shows the copy, so the post still has a disclosure. The copy is refreshed each time you save the post in the block editor.

= What changed for rules published before 2.0? =

Every published rule that showed a disclosure is Live and keeps its place: the order is saved as 1, 2, 3 so each position keeps the rule it showed. A published rule that never showed becomes Draft, and a notice tells you. Rule settings now open on their own page under WP Affiliate Disclosure > Disclosure rules, and the old getting-started wizard address redirects there.

= Developers: emptying the block with the wpadc_block_render filter =

If a `wpadc_block_render` filter returns an empty string for a disclosure block in the post content, the plugin still treats the post as having a block and skips the automatic disclosure. When your filter empties a block, also return `false` from `wpadc_post_has_disclosure_block` for that post so the automatic disclosure is shown.

= What is removed when I delete the plugin? =

Deleting the plugin from the Plugins screen removes its rules, style and settings, and the backup from the last Replace import. Deactivating keeps everything. If the other edition (free or premium) is still installed, the data is kept for it. Export your rules under Tools first if you want a copy.

= Is the plugin translation ready? =

Yes. It ships with a POT file, and you can help translate it on translate.wordpress.org.

== Screenshots ==

1. Write your disclosure once and see exactly what readers will see in the live preview as you type.
2. See every rule at a glance: whether it's Live and how many posts it shows on.
3. Choose where the disclosure appears: before or after the content, or after paragraph 1 to 3 with Pro.
4. Pick Soft, Outline, Banner, Inline or Match theme, set your colours, and let the contrast check confirm it's readable.
5. Readers see the disclosure at the top of the post, before they reach a single link.
6. The Affiliate Disclosure block for posts that need their own wording, in any of the five styles.
7. The post sidebar shows which rule applies, and lets you turn it off or change it for one post.
8. Move your rules to another site, with a preview of every change before anything is written.
9. "Why isn't it showing?" checks any post and tells you which rule or block it shows, and why.

== Changelog ==

= 2.0.1 =
* Compatibility: Tested up to WordPress 7.2.
* Fixed: the plugin header states its license, and its translations path is readable again.
* No change to your rules or to how your disclosures look.

= 2.0.0 =
* New: A rebuilt admin: Disclosure rules, a full-page rule editor, Style, Tools and Help. Rules are Live or Draft, with a live preview and the number of posts each rule shows on.
* New: Accessible markup. New sites use it; upgraded sites can turn it on in Style. Each disclosure becomes a labelled note for screen readers.
* New: A site style with a contrast check, and a "Why this disclosure?" check in Help.
* Fixed: an exception on one rule no longer hides the disclosure of another rule. Some posts that showed no disclosure now show one.
* Fixed: on WordPress below 6.6, a post with a disclosure block no longer also shows the automatic disclosure.
* New: An Add link button in the rule editor and the post sidebar links to a page, a post or an address without typing HTML.
* New: Plugins > Delete now removes the plugin's data (rules, settings, per-post overrides), except while the other edition (free or premium) is installed.
* Security: hardening across rendering, the REST API, import and uninstall.
* Fixed: the widget title is escaped when printed.
* Fixed: "Why this disclosure?" says when a site filter skips the disclosure, instead of saying the post is turned off.
* Changed: if Premium ends, every rule you made with it keeps showing, including its exceptions.
* Changed: on update, the rule order is saved as 1, 2, 3... so every placement keeps the rule it showed. Published rules that never showed become Draft.
* Changed: new widget placements are no longer offered. Existing widgets keep working.
* Changed (REST API): `GET /rules` returns every status by default (`status=any`); `POST /rules` creates a Draft unless `status: publish` is sent; the free rule limit counts Drafts; `PUT /rules/reorder` is Premium only and free writes ignore `priority`; validation errors carry a field map.
* Removed: Font Awesome is no longer loaded by the plugin.
* Removed: the Sponsored Post Header block pattern. Posts that already use it keep their text.
* Removed: the admin-ajax actions `wpadcb-*` and the `wpadc-start-wizard` screen (it redirects).
* Updated: Rule editing needs WordPress 6.6. On older WordPress your rules, shortcodes and automatic disclosures keep working and the admin shows one update page.

= 1.5.0 =
* New: Affiliate Disclosure block with Boxed, Banner and Inline style variations.
* New: Editor sidebar panel showing the matching rule, with per-post overrides (disable, text, placement, style).
* New: Four block patterns (Standard FTC, Amazon Affiliate Notice, Sponsored Post Header, Minimal Inline).
* New: Import / Export (Tools) for rules, templates, settings and styling as JSON, with a preview before anything changes.
* Improved: A valid disclosure block on a post prevents a second automatic disclosure.
* Improved: Automatic disclosures never disappear because of an empty or broken block (fail-safe).
* Improved: The disclosure block saves a plain-text copy of its text, shown only if the plugin is deactivated or rolled back to 1.4.x, so the post keeps a disclosure.
* Fixed: Free version limits now also apply to the REST API, Tools import and per-post placement overrides: after-paragraph, shortcode and widget placements, extra post types, exclusion filters and more than one rule need the premium version. Imports into a free site keep one rule and list what was skipped or removed.
* Fixed: The Help page marks premium-only placement guides as Premium on the free version.
* Fixed: The editor sidebar no longer says an empty or hidden disclosure block handles the disclosure.
* Fixed: `[wpadc rule="N"]` shows rule N's own text and style, also on a post with per-post overrides.
* Fixed: A rule can no longer be saved without a post type. A rule created through the REST API keeps the default settings for anything the request leaves out.
* Changed: Per-post placement overrides use the hyphen form (`before-content`, `after-content`), the same as rules. The underscore forms (`before_content`, `after_content`) are still accepted when saving and are converted. Any other value is rejected with a 400 `rest_not_in_enum` error.
* Security: The getting-started wizard and the rule list refresh on the Overview page now require an administrator.
* Security: Disclosure rules can only be read, created, edited or deleted by administrators, on every WordPress path including XML-RPC.
* Security: Rule text saved from the rule editor and the wizard is filtered the same way as in the REST API and import, and rule priority is stored as a number.
* Security: These issues also affect 1.4.x. Updating is recommended.
* Updated: Requires WordPress 6.6 or higher for the block editor features. On older WordPress your existing rules, shortcodes and automatic disclosures keep working, and you will see an update notice.
* Classic Editor: works exactly as before.
* Compatibility: Tested up to WordPress 7.1.5.

= 1.4.1 =

* Updated: Freemius SDK to 2.13.5.
* Compatibility: Tested up to WordPress 7.1.3.

= 1.4.0 =

* New: Visual styling controls in the rule editor — pick from 4 presets (Minimal, Boxed, Banner, Inline) or customize colors, borders, padding, and margin without writing CSS.
* New: After-paragraph placement — show the disclosure after paragraph 1, 2, or 3.
* New: One-click disclosure templates for Amazon Associates and General FTC compliance (short and long variants).
* New: `[affiliate_disclosure]` shortcode alias with `style`, `template`, `variant`, `text`, and `rule` attributes.
* New: REST API CRUD endpoints — POST/PUT/DELETE `/wpadc/v1/rules` and `PUT /wpadc/v1/rules/reorder` for programmatic rule management.
* New: Admin notices when a rule has no targeting conditions or no rules exist (per-user dismissible).
* Fixed: Disclosure no longer injected in widgets, REST output, excerpts, or featured-image processing — main-loop guard added to all `the_content` callbacks.
* Fixed: Autoloader failure now shows a helpful admin notice instead of a white screen.
* Compatibility: `id="wpadc-wrapper"` is now emitted on the **first** disclosure wrapper per page only — preserving backward-compatible CSS for sites with a single disclosure per page. Pages with multiple disclosures (e.g. both before- and after-content placements active) will only see the id on the first wrapper; use `.wpadc-wrapper-class` or `.wpadc-disclosure` to target all wrappers. Advanced users can remove the id entirely by returning `false` from the `wpadc_emit_legacy_wrapper_id` filter.

= 1.3.0 =
* Improved: Refreshed in-plugin Help and FAQ content.
* Under the hood: Modernized the build system for future development.
* Under the hood: Added namespaced service scaffolding and REST API foundations.
* Updated: Now requires WordPress 5.8+ and PHP 7.4+.

== Upgrade Notice ==

= 2.0.1 =
Maintenance release, tested up to WordPress 7.2. Nothing changes in your rules or disclosures. If you still run 1.4.x, please update: 1.5.0 fixed a security issue in that version.

= 2.0.0 =
A rebuilt admin. Your rules, order and styles stay the same. Some posts may gain a disclosure (an exception no longer hides another rule's), and rules that never showed become Draft. REST API users: see the changelog. Export under Tools first if you manage many rules.

= 1.5.0 =
Adds the disclosure block, editor sidebar and import/export, plus security fixes, so updating is recommended. Block features need WordPress 6.6; older sites keep their disclosures.
