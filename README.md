<div align="center">

<h1>uxMAX</h1>

<p>
developed and maintained by
<a href="https://www.initmax.com"><img alt="initMAX" src="./.readme/logo/initmax-logo-framed.svg" height="22" valign="middle"></a>
and community
</p>

<p><strong>The Zabbix frontend, adjusted to the way your team actually works.</strong><br>
Colour-coded tags you can read across the room, dashboards without wasted space, a font you can live with, syntax highlighting where you write code - a dozen small changes, one switch each, no forked frontend.</p>

<p>
<img src="./.readme/badge/zabbix.svg" alt="Zabbix 6.0-8.0">
<img src="./.readme/badge/version.svg" alt="version 2.5.3">
<img src="./.readme/badge/php.svg" alt="PHP 7.4+">
<img src="./.readme/badge/free.svg" alt="FREE AGPLv3">
<img src="./.readme/badge/gpg.svg" alt="GPG signed">
</p>

<p>
<a href="#what-you-can-build"><strong>Features</strong></a> &nbsp;·&nbsp;
<a href="#examples"><strong>Examples</strong></a> &nbsp;·&nbsp;
<a href="#install"><strong>Install</strong></a> &nbsp;·&nbsp;
<a href="#free-vs-pro"><strong>FREE vs PRO</strong></a> &nbsp;·&nbsp;
<a href="https://portal.initmax.com"><strong>Portal</strong></a> &nbsp;·&nbsp;
<a href="https://www.initmax.com/wiki/uxmax/"><strong>Docs</strong></a>
</p>

<br>

<img src="./.readme/screen/01-overview.png" width="880" alt="Latest data with tags coloured by rule: red CPU, blue memory, purple disk, orange HTTP service.">

</div>

---

## Unreleased review additions

- **APM saved views (Zabbix 8.0):** personal named filters for Traces, Metrics and Logs, using native Zabbix filter tabs, Save as / Update and the Filter properties dialog for rename/delete. Saved views include filter attributes and the selected relative time range. Optional native tab counters count matching records in the current time range and are enabled separately for each saved view. Empty or unavailable counts display zero in the native numeric badge; a tooltip identifies an unavailable data source or failed query. Native APM permissions remain in effect.
- **Template metadata:** edit Vendor and Version directly in the template form. Clone carries the current values, including unsaved edits, into the new template. Both fields are validated and saved with the native template operation; ordinary users do not gain template permissions.
- **Latest data storage filter:** hide items configured without history storage, while retaining items which simply have no values yet. My uxMAX offers Show, Hide and inherit from the administrator. The default preserves the released behavior.

These changes are a review candidate, not a released version.

## Why uxMAX

Zabbix is generous with what it monitors and sparing with how you look at it. uxMAX adds the adjustments people end up asking for after a few months of living in the interface - each one a single checkbox in one place, each one reversible, none of them a fork of the frontend.

**Colour tags.** Pick a tag name and colour it by a value rule everywhere tags appear - Problems, Hosts, Latest data. On a busy problem list, `service: web` in orange and `env: prod` in grey is the difference between reading and scanning. Value rules match on *starts with*, *contains* or *ends with*, and you can let each user layer their own rules on top of the global ones.

**Dashboards without the gaps.** Remove the padding Zabbix reserves around every widget, and hide the header of any widget you have marked "no header" so it stays hidden outside edit mode. On a wall display that is a couple of extra rows.

**Items you disabled, still where you left them.** Latest data lists only enabled items, so an item somebody switched off simply vanishes - and the next person spends ten minutes working out whether it was deleted, renamed, or is just not collecting. Switch this on and disabled items stay in the list, greyed out and marked **D** in the Info column, so the answer is on screen. Filtering, sorting and mass actions treat them like any other row.

**Colour rules each user can bend.** The global rules are the house style; individual users often need one more of their own. **User settings → My uxMAX** shows every user the global rule set read-only and lets them layer their own rules on top - matching Tag + Operator + Value replaces that colour, a new combination adds to it. If you would rather keep one palette for everyone, switch it off in the configuration and the menu entry is not there at all.

**Tag suggestions wherever Zabbix asks for a tag.** Turn the option on once and every Tag / Value pair - filters, object forms, popups and widget configuration - suggests names and matching values already used on objects the signed-in user may see. The fields remain normal free-text inputs, so macros, wildcards and regular expressions keep working wherever the underlying Zabbix form supports them.

**Regex in native search fields.** Type an expression such as `^web-(prg|par)-[0-9]+$`: uxMAX detects it automatically, without an extra button. Dots, hyphens, plain labels such as `[prod]` and native wildcards such as `web*` keep their normal meaning. For an ambiguous expression, the explicit `regex:` prefix remains available. Matching covers technical and visible host/template names, host/template groups, IP/DNS, item and LLD rule names/keys, trigger names, problem text, graph names and proxies without case sensitivity. It works in the corresponding configuration lists, Monitoring Hosts, global search, Latest data (including Sortable latest data), Problems, Graphs and the Top triggers problem filter (Zabbix 7.0+). Native host, template, group, trigger and proxy filter pickers retain query chips; proxy groups are supported where the installed Zabbix provides them. Numeric fields, audit-log addresses and object editor values retain their native meaning. Text boxes keep their original appearance; native multiselects additionally offer a persistent `regex:…` rule as the first suggestion. Saved rules are evaluated again on each request. Native permissions and other filters still apply. Invalid or overly expensive expressions report an error. Above 50,000 accessible candidate objects, narrow the filters first.

**Find the delayed items that matter.** Queue details can filter by host (including regex), proxy, proxy group, host group, tag name/value, item name/key, LLD item prototype and maintenance. Hosts, host groups, proxies and proxy groups use native autocomplete, Select dialogs and removable selection chips. Item name, item key and LLD prototype also offer suggestions. Choose a specific value, a Contains rule, or the first `regex:…` suggestion to keep an expression as a removable chip. A saved regex is evaluated on every refresh, so newly matching hosts/items are included automatically. Values within a selection combine with OR, and different filters combine with AND. Specific item/key/prototype chips match exactly, Contains rules match partially, and regex rules match without case sensitivity; tag names are exact. Tags have native Add/Remove rows, all six operators and And/Or or Or grouping; Equals is case sensitive and Contains is case insensitive. Tag values include host, inherited and item tags. Proxy groups appear on Zabbix versions that support them. Save as stores a named filter in your own user profile. The tabs, Save as, Update and filter properties dialog use the installed Zabbix components, just like Latest data. Use Update to save the current conditions and the tab cog to rename or delete a filter, or show its record counter. Apply changes only the current view, leaving the saved definition intact. Up to 30 named filters are supported per user. Filters survive page refreshes, and automatic refresh pauses while you edit. For item suggestions, narrow the host selection or search if more than 5,000 candidates match. Filtering covers up to 50,000 queue entries from the server; an explicit warning identifies an incomplete snapshot. All seven columns can be sorted in either direction before pagination. If the Zabbix server is unavailable, Queue shows an explicit error and unavailable counters instead of a misleading empty queue; saved filters remain available. Regex search and Queue enhancements can be disabled independently in uxMAX settings.

**See what a telemetry query reads (Zabbix 8.0+).** uxMAX adds a live illustration beside Update interval, Time shift, Lookback limit and Granularity in item, item prototype, LLD rule and LLD rule prototype forms. Switch between a regular-run example and a first-run/outage example to distinguish the usual read period from the catch-up limit. The shared linear axis keeps equal durations equally wide and shows relative times, the complete blue catch-up reach and granularity intervals. One shared time scale above Time shift, Lookback limit and Granularity identifies now at the right and labels older boundaries in plain language. The catch-up explanation fits inside the blue range; short ranges keep the duration and offer the full text on hover. Native data-gap warnings retain their original rules and remain localized below the range. The calculation follows the native server: it carries the last successful position forward and waits for complete intervals instead of inventing a shorter final bucket. Actual runtime periods depend on the previous successful query. With flexible custom intervals, choose which interval to illustrate. Configurations using only scheduled run times show an explicit explanation instead of a timeline or an invalid-duration message. Duration syntax follows the installed Zabbix frontend. User macros are resolved only by the server, so the illustration needs durations such as `15m`. It can be switched off in uxMAX settings.

**Long lists without the round trip.** Zabbix keeps the paging controls and the mass-action buttons at the very bottom of a list. On a long Latest data page that means scrolling to the end to turn the page, and back up to carry on reading. uxMAX mirrors both in a bar above the list - and only when the page is actually long enough to scroll, so short lists look exactly as they did.

## What you can build

<table>
<tr>
<td width="50%" valign="top">

**Colour-coded tags**

Rules by starts with / contains / ends with paint tags the same colour everywhere in the frontend.

</td>
<td width="50%" valign="top">

**Per-user rules on top**

Users add their own tag colours without touching the global rule set.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Sidebar and background colours**

Tell production from staging at a glance - or match the corporate palette.

</td>
<td width="50%" valign="top">

**Highlighting where you write code**

JavaScript in Script and Browser items and discovery rules, webhook media types and Administration scripts, and preprocessing; Zabbix expressions in triggers and calculated items - two separate switches.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Your own frontend font**

From a Google Fonts URL, or upload the file and have Zabbix serve it locally - which also works on air-gapped instances.

</td>
<td width="50%" valign="top">

**Draggable, wider modals**

Move dialog windows around and set a minimum modal width for long forms.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Disabled items kept in sight**

Latest data keeps items you switched off, greyed out and marked D instead of hiding them.

</td>
<td width="50%" valign="top">

**Pagination and actions on top**

Paging and mass actions mirrored above long lists, so there is no scroll to the bottom and back. Discovery rules support **Execute now** from either action bar.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Light, Dark or System**

A switch in the user menu. System is the default for users who have not made a choice yet; it follows the operating system's own setting and keeps following it, which Zabbix on its own cannot do.

</td>
<td width="50%" valign="top">

**Your logo, your footer**

Replace the Zabbix logo, footer line and help link. Set it once - every frontend in the cluster applies it for itself, including a node added later.

</td>
</tr>
</table>

## Examples

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/02-configuration.png" alt="Configuration"><br><small><b>Configuration</b> - Configure color-tag rules, compact dashboards, hidden widget headers, draggable dialogs and other interface improvements in one place.</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/03-latest-data.png" alt="Latest data"><br><small><b>Latest data</b> - A disabled item stays in the list, greyed out and marked D, so nobody hunts for data that is not being collected.</small></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/04-user-preferences.png" alt="User preferences"><br><small><b>User preferences</b> - My uxMAX: each user sees the global colour rules and can layer their own on top when the administrator allows it.</small></td>
</tr>
</table>

## Configuration

Everything lives on one page: **Administration → uxMAX configuration**. Each row is a switch with a plain-English explanation next to it; there is no separate documentation you have to hold in your head.

Users get their own small page under **User settings → My uxMAX**, where they can add colour-tag rules of their own on top of the global ones. Administrators can switch that off, and then the menu entry is not there at all.

## Install

**FREE** ships as **GPG-signed `deb` / `rpm` packages** for native installations and **RSA-signed Alpine `apk` packages** for Docker frontends, from the initMAX repository. Use `apt` / `dnf` / `zypper` for native installation and updates.

Running the Zabbix frontend in Docker? The **Docker** tab of the Portal installer prepares the Dockerfile block and build command for your edition. Alpine APK is the recommended method; DEB/RPM are also available for matching base images, or use a manual ZIP installation in a persistent volume. For package updates, rebuild your frontend image and recreate the container.

### Easiest way - the guided installer on the Portal

Open the product page, pick your **OS**, and copy the ready-made command. uxMAX has one FREE edition and installation is public (no login). There is a feedback box right there too.

<div align="center">
<a href="https://portal.initmax.com/catalog/zabbix-uxmax#how-to-install"><img src="./.readme/screen/portal-installer.png" width="100%" alt="Guided installer on the initMAX Portal - click to open"></a>
</div>

<p align="center"><a href="https://portal.initmax.com/catalog/zabbix-uxmax#how-to-install"><strong>→ Open the installer on the Portal</strong></a></p>

Prefer a plain archive? Every release also ships as a **ZIP** [straight from the repo](https://repo.initmax.com/zabbix/free/zip/uxmax/) - handy for offline or manual installs.

The module, enhanced searches and Queue filters are enabled by default during package installation. Both search and Queue enhancements can be switched off independently in uxMAX settings; updates preserve an explicit opt-out. Verify the module in **Administration → General → Modules**. Done.

## FREE vs PRO

There is no paid edition - everything below is in the one package.

| Feature | FREE |
| ---------------------------------------------------------- | :----: |
| Colour tags by rule - starts with, contains, ends with | ✅ |
| Permission-aware tag name and value suggestions across Zabbix forms | ✅ |
| Per-user colour rules on top of the global ones | ✅ |
| Sidebar and background colours | ✅ |
| Syntax highlighting - JavaScript scripts and Zabbix expressions | ✅ |
| Custom frontend font - external font URL or an uploaded, locally served file | ✅ |
| Draggable modal windows and a minimum modal width | ✅ |
| Hide widget headers outside edit mode | ✅ |
| Compact dashboard - no gaps between widgets | ✅ |
| Disabled items greyed out in Latest data | ✅ |
| Regex in native host/template, group, IP/DNS, item/LLD, trigger, problem, graph and proxy filters | ✅ |
| Queue filters for hosts, proxies, tags, items, LLD and maintenance | ✅ |
| Personal saved APM views and per-view record counters (Zabbix 8.0) | ✅ |
| Vendor and Version in the native template editor (Zabbix 7.0 - 8.0) | ✅ |
| Latest data history-storage filter with personal inheritance | ✅ |
| Query timeline for Telemetry query items and LLD rules (Zabbix 8.0) | ✅ |
| Pagination and mass actions mirrored above long lists | ✅ |
| Localised into all currently shipped catalogues, with English fallback for newly added strings | ✅ |
| High availability ready | ✅ |
| Licence | AGPLv3 |

## Requirements

|              |                                                              |
| ------------ | ------------------------------------------------------------ |
| **Zabbix**   | 6.0 · 6.2 · 6.4 · 7.0 · 7.2 · 7.4 · 8.0 - one package covers all |
| **PHP**      | 7.4 or newer                                                 |
| **OS**       | Debian/Ubuntu · RHEL/Rocky/Alma/Oracle/Amazon · SUSE; Alpine APK for Docker frontends |
| **Editions** | FREE (public repo) - there is no paid edition                  |
| **Languages** | Follows each user's Zabbix display language; newly added strings fall back to English until their catalogue is updated |
| **High availability** | Ready. Settings live in the Zabbix database (the module's own configuration, and each user's rules in their profile), so any node of an HA cluster serves the same thing - install the package on each of them. Branding is the one setting Zabbix itself reads from a file on the frontend, so each node writes its own copy from those database settings on request - including a node added later. |

### One package, seven Zabbix versions

Zabbix changed its module interface at 6.4 and will not load a module built for the other side of that line, so uxMAX carries **both** builds and the package installs the one your frontend accepts. There is nothing to choose and nothing to redo after a Zabbix upgrade: the package switches builds by itself when the frontend version changes.

The settings page is deliberately identical on every supported version - same switches, same order, same wording. Where an older Zabbix cannot do something, uxMAX does the work itself rather than leaving you a control that does nothing:

- **Colour tags** rely on an attribute Zabbix only added in 7.0. On 6.0 - 6.4 uxMAX supplies it, so the rules colour tags there exactly as they do on 7.0 and newer.
- **Compact dashboards** and **hidden widget headers** target an element Zabbix renamed in 7.0; both names are styled, so both features work across the range.
- **Draggable modals** hook whichever repositioning method the frontend has - the method was renamed in 7.4.

**Branding needs a writable directory.** Zabbix reads the logo and footer from `local/conf/brand.conf.php` next to the frontend, so the web server has to be able to create that directory - on every node. The native DEB/RPM installer prepares it automatically. If it finds an existing `brand.conf.php` not written by uxMAX, it preserves the file under a unique `.uxmax.bak` name and prints both paths in the installation summary instead of overwriting it. A manual ZIP deployment gets the same steps as commands in the `INSTALL.md` shipped in the archive, and the settings page reports any blocking file or permission. The footer text accepts the safe `{ZABBIX_VERSION}` token, for example `initMAX s.r.o. | Zabbix {ZABBIX_VERSION}`; arbitrary PHP is never evaluated.

One honest note on the range: **Zabbix 7.4 and newer offer draggable modal dialogs of their own.** There the uxMAX switch shows as handled natively, so it is the only setting on the page you do not need from 7.4 on.

## Support &amp; links

- **[Documentation / Wiki](https://www.initmax.com/wiki/uxmax/)**
- **[Product page](https://www.initmax.com/product/uxmax/)**
- **[Portal](https://portal.initmax.com)** - downloads, tokens, support tickets
- **Source code (FREE, AGPLv3)** - included in every package and published as a [source archive](https://repo.initmax.com/zabbix/free/zip/uxmax/) on repo.initmax.com
- **[support@initmax.com](mailto:support@initmax.com)**

---

<div align="center">
<sub>FREE: <a href="https://www.gnu.org/licenses/agpl-3.0.html">AGPLv3</a> &nbsp;·&nbsp; © 2021-2026 initMAX s.r.o.</sub>
</div>
