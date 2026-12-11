# FAQ and tutorial migration

Initially copied on 2026-12-10 from website source `e22183b51b74bbd7920e3497df50d440c9e4b5be`; synchronized to `63290ff966989e9e2a024e13fe7e1133261fb42c` on 2026-12-10. The website is unchanged. Both repositories contain the same complete translations and assets.

## Coverage

All supported website languages; each has 42 FAQ entries in 7 groups, 7 articles, and 5 video entries. This includes dynamic connection cards, the device-selection command example, desktop downloads, nested troubleshooting, device restrictions, original anchors, captions and source links. Website help links are rewritten to repository files; other website resources retain absolute HTTPS URLs.

## Existing documentation and additional guides

| Repository | Existing document (unchanged) | Additional guide |
| --- | --- | --- |
| DroidKit-ADB-Terminal-Toolkit | `md/FAQ.md` | `md/help/en/FAQ.md` |
| DroidKit-ADB-Terminal-Toolkit | `md/ConnectADBText.md` | `md/help/en/tutorials.md` |
| Remote-ADB | `md/tutorials.md` | `md/help/en/tutorials.md` |
| Remote-ADB | `md/connectADB4x_13.md` | `md/help/en/open-wireless-debugging.md` |
| Remote-ADB | `md/connectADB11_13.md` | `md/help/en/remote-connection.md` |
| Remote-ADB | `md/openMobileADB4x_13.md` | `md/help/en/usb-debugging.md` |
| Remote-ADB | `md/openMobileADB11_13.md` | `md/help/en/remote-connection.md` |
| Remote-ADB | `md/openTVADB.md` | `md/help/en/android-tv.md` |

The eight existing FAQ and tutorial documents are restored byte for byte to their pre-session contents. They remain independent documents, not compatibility indexes or redirects. Each repository README retains its original content and adds only the approved documentation-entry paragraph linking to the multilingual help index. The table maps related topics for reference; it does not indicate replacement of the original files.

## Unique legacy supplements

- [Computer commands](legacy/computer-commands.md): desktop Platform Tools installation, manual USB-to-TCP/IP commands, USB mode restore, multi-device commands, automation examples and network inspection.
- [Legacy app screens](legacy/app-connection.md): original Pairing mode and Connect controls, local legacy mode, and original screenshots.
- [TV settings screenshots](legacy/tv-settings.md): the original television settings layout.
- [Additional general video](https://www.youtube.com/watch?v=_JjpbufTMew), retained separately from the five website videos.

Within the newly added documentation, duplicate topics are consolidated and conflicting information follows the website. Existing documentation is not rewritten or removed. Unique legacy supplements are kept in English, their original language; all website translations are copied without adding new translations. Release notes and application code are unchanged.

[Language index](README.md)

## Markdown organization

The repository README links to the language index. Each language README links directly to the FAQ categories, all seven illustrated guides, and the video index. Tutorial indexes list illustrated guides before videos. FAQ files retain category headings and third-level question headings; articles have a chapter index, with brand and system navigation in the device restrictions guide.

Navigation, images and chapter links are stored in Markdown using relative paths. HTML is limited to compatibility anchors, Arabic and Hebrew reading direction, and legacy image dimensions. The local preview renders this Markdown directly without injecting menus, buttons, scripts or language selectors.

## Latest synchronization

- Added complete documentation for [العربية](ar/README.md), [ภาษาไทย](th/README.md), [Filipino](fil/README.md), and [Tiếng Việt](vi/README.md). Existing shared screenshots are reused without modification.
- Applied 11 website FAQ text corrections in Greek, Hebrew, Indonesian, Brazilian Portuguese, European Portuguese, and Russian, including the FILE_NAME and DEVICE_ID examples.
- Matched the website reference-link policy: outside Simplified Chinese, Android and Google references no longer force Chinese through the hl query parameter; the referenced Apple support article uses its language-neutral URL. Other references and Chinese-language documentation are preserved.
- Updated language indexes and the existing README documentation-entry paragraph. Original FAQ/tutorial files, old release notes, and legacy supplements remain unchanged.

## Full review and corrections

The follow-up review checked rendered Markdown, not only the presence of source strings. It identified and fixed the following in each repository:

- Corrected 111 strong-emphasis spans in 18 Arabic, Japanese and Korean documents. Boundary whitespace and punctuation were moved outside Markdown delimiters, preserving visible wording, commands and parameters.
- Restored the start-adb and verify-adb historical bookmarks near the title of every device-restrictions guide (48 aliases).
- Added 480 missing troubleshooting and error-code links to long-guide outlines, following the website order and existing anchors.
- Replaced the unavailable Kyocera Device Control PDF with the [current official manual, debugging restrictions on PDF page 21](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21). The old reference returned HTTP 404; the replacement returned HTTP 200. This is a documented source-link override, not a change to troubleshooting instructions.

External-link results for the added help documentation: 129 accessible on the initial check, 1 confirmed broken link repaired, and 73 unconfirmed due to access restrictions, rate limiting, timeouts or connection failures. Unconfirmed references were retained. The complete categorized URL inventory is stored in migration-manifest.json.

## Validation

- Compared 1,008 FAQ entries and 696 tutorial sections against the actual rendered text in one full language set. Also compared 2,568 device/system cases within their own group, so repeated text elsewhere cannot hide a missing case.
- Verified 49,704 source-text occurrences and 11,064 source-link destinations within those scopes; no semantic mismatches or literal emphasis markers remain. The verified PDF override is the only intentional external-reference deviation from website source 63290ff966989e9e2a024e13fe7e1133261fb42c.
- Checked 502 Markdown documents and 17,796 local link/image references across both repositories; no missing files, broken anchors or duplicate explicit anchors. All 285 shared documentation and resource files match byte for byte, covering the second repository with the same verified language content.
- Existing explicit language anchors, code-block contents and languages, inline command/value contents, screenshot references and captions are preserved. Original image files and legacy supplements retain their pre-review hashes. The original eight FAQ/tutorial files remain unchanged. Each repository README differs from its pre-session version only by the approved documentation-entry paragraph.
- Checked 40 local browser pages, four narrow viewports, and outline/bookmark navigation in both repositories. No broken images or page overflow; Arabic/Hebrew reading direction and left-to-right command blocks are correct.
- GitHub's actual Markdown renderer was checked using only generic minimal examples for the repaired delimiter patterns, RTL/LTR containers and a custom bookmark. Full repository documents were not sent; full-document rendering and content comparisons were performed locally.
- Final verification on 2026-12-11: both README entries use the approved ADB Connection Guides & FAQ copy without inline language lists. Language selection remains in the help index. Checked both entry paragraphs at desktop and narrow widths, along with navigation into the help index and a language homepage.
- Website source, application code and release notes remain unchanged. No commits or pushes were made.
