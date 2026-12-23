# Vantage

Vantage is an assessment workbook for network penetration tests. You set the scope, drop in the output of your tools, review what they found, add your proof, and export the report. It is one HTML file. Open `Vantage.html` in a browser; there is nothing to install and no backend.

## Finding your way

The navigation on the left follows the work: *Engagement* (assessment, workbook, report), *Targets* (assets, URLs, hosts, ports), *Analysis* (findings, compare, timeline) and *Maps*. The numbers beside each view are live. **Ctrl K** (⌘ K on a Mac) finds any view, host, port, finding or action.

On Hosts and Ports, the strip across the top is the estate profile: every host in address order, as tall as its exposure and coloured by severity. When you filter, the hosts that match stay lit. Click a bar to open that host.

The theme button switches between day and night, and the fold button leaves only the icons. `?` lists the keyboard shortcuts.

Useful to know:

- In the host table, *+N* lists every open port of that host, with its playbook and a copy button. A port you search for is shown first.
- The figures above the host list are filters. Click *with open ports* or *at critical risk*.
- Drag the edge between a list and its page to resize it; double-click to reset. Drag the number of a proof step to reorder it, or focus it and use the arrow keys.
- Drop files anywhere on the page to import them.
- *Saved* in the header means the last edit is stored in this browser. Clearing a note, accepting a finding on every host, removing a target and marking a URL done can be undone from the notice that follows.
- If your system asks for reduced motion, nothing moves.

## Running an assessment

1. **Start.** Choose *New external assessment* or *New internal assessment*, or drop a scan as before.
2. **Scope.** One item per line: an address, CIDR block, range or name. `example.com` means that name only; `*.example.com` covers everything under it. Everything else is marked *Not listed*.
3. **Collect.** The Assessment page lists the commands. Its target lists contain only what is in scope. Vantage cannot run the tools itself: run them, then drop the files anywhere on the page.
4. **Review.** Findings appear in the Workbook as *To review*. Mark each one confirmed, false positive or accepted, for all targets or for a single one.
5. **Prove.** Add steps with the command, its output and a pasted screenshot. *Black out* destroys the pixels you cover.
6. **Report.** The Report page lists what is still missing and previews exactly what the client will get. Only confirmed, written-up, retested and accepted entries are included. Private notes never are. The HTML report prints to PDF.
7. **Retest.** Load the new scan. The workbook points out targets that no longer show the issue, and you decide.

**Back up often.** The work lives in this browser, and clearing its data deletes it. *Full backup* writes one file with everything, screenshots included. That file and the reports are not encrypted.

## Copying targets

*Ports*, *By service* sorts every open port into web apps, SSH, RDP, SMB, databases and so on. Copy one line, a whole group or all of them, or save the list as a text file. Web apps come out as `http://IP:PORT` or `https://IP:PORT`, everything else as `IP:PORT`, one per line. The TCP and UDP buttons apply here too.

Https is used when the scan saw TLS or a certificate on the port. Without `-sV` Nmap only guesses from the port number, and so does this list. When a scope is set, hosts outside it are left out until you include them.

## Files it reads

| Tool | Save it with |
|---|---|
| Nmap | `-oX scan.xml` |
| Shodan | `shodan host -S <ip>` |
| waybackurls, gau, or any URL list | one URL per line; `waybackurls -dates` adds dates |
| subfinder, dnsx | `-json`, or one name per line |
| Amass | one name per line, or the JSON that version 3 writes |
| httpx, gowitness, nuclei | `-json` for httpx, JSON Lines for the others |
| testssl.sh | `--jsonfile out.json` |

The format is recognised from the content, not the file name.

- **Shodan** results are marked and rated one step lower until your own scan sees the port. Your own scan always wins.
- **Archived URLs** are sorted by what is worth a look. They stay *historical* until httpx or gowitness has checked them, and are never findings by themselves. Tokens and email addresses in them are masked on screen and in reports, but not in the backup.
- **Severities** from nuclei and testssl.sh are starting points for your review.

## What leaves your machine

Nothing, unless you press **CVE** on a port. That sends the product name, such as `http_server`, to `services.nvd.nist.gov`, and it asks the first time. The version is compared on your machine; versions, addresses and hostnames are never sent.

## What is stored

Sessions are saved in this browser's IndexedDB so you can close the tab and resume. **They are not encrypted.** Each upload is its own session: notes, groups and accepted findings carry over to a new scan only if you choose that on the start screen. If a session is changed in two tabs, the second is saved as its own copy. *Settings*, *Erase all saved data* erases every session, note, playbook tick and the NVD key.

## Getting good results

    nmap -sV -sC -oX scan.xml <targets>

Severity combines how serious the issue is, where the scan ran from (set this at upload) and how much the scan proved. `-sV` supplies versions. `-sC` or `--script` supplies proof. Findings are pattern checks and need confirming by hand before they go in a report.

Interrupted scans load every complete host and are marked *Incomplete scan*.

## CVE lookups

Vantage fetches every CVE NVD lists for a product and matches the version ranges itself. CVEs known to be exploited (CISA KEV) come first, then the highest scores. Two limits:

- Linux distributions patch without changing the version number, so a listed CVE may already be fixed. Check the installed package.
- NVD refuses API keys from a page opened as a local file. Vantage then carries on without the key, at NVD's lower request rate.

## Size limits

Tested with 500,000 URLs, 150 screenshots, 100,000 hosts (126 MB of XML), 300,000 mostly-down hosts, 40 merged scans and hosts with all 65,535 ports open. The table lists every host. URL lists stop at 1.5 million. Cards stop at 1,500 hosts and the heatmap at 500, and both say so. Past 1,200 hosts the map switches to one disc per subnet, worst hosts at the centre.

## Search

Plain text searches everything, script output included. Prefixes narrow it and can be combined:

    port:445 os:windows        ip:10.0.4.        ver:"openssh 7"        script:vulnerable

Prefixes: `ip host port svc ver os cn net risk group note script`

## Changing it

Edit `src/`, then run `python3 build.py` (standard library only). Do not edit the script inside `Vantage.html`: its security policy allows only the exact script that was built, so a hand edit stops the page from running.

- `src/app.js`: scans, views and scoring. Detection rules are the tables under RISK MODEL.
- `src/assess.js`: scope, assets, URLs and the tool readers. `src/workbook.js`: entries, proof, report and backup. `src/writeups.js`: the draft report text for each rule.
- `src/targets.js`: which service belongs in which group on the Ports page, and the copied lines.
- `src/frame.js`: navigation, estate profile, finder, dialogs and the report page.
- `src/interact.js`: notices, button states, focus, menus, dragging and motion. Its opening comment has the rules. An action that returns a promise gets its busy state, double-click protection and error notice for free.
- `src/styles.css`: starts with the design tokens for both themes. Use those rather than new colours or sizes. `--sev-*` colours text, `--fill-*` colours shapes.
- `src/body.html`, `src/playbooks.json`, `src/fonts/`
- `tests/`: `npm i playwright && npx playwright install chromium && node tests/test.js`. `nmap-7.94-lab.xml` and `testssl-lab.json` are real output from services with known faults; `shodan-cli.json.gz` was written by Shodan's own library from invented data.

Markup never contains `onclick`. Use `act('click', 'functionName', arg)` and add the function to `ACTIONS`. Use `say()`, `ask()` and `askText()` in place of `alert`, `confirm` and `prompt`; the last two return promises, so `await` them.

## Browsers

Tested in Chrome, Firefox 88 and WebKit. Opening `.gz` files needs a newer Firefox than 88; unpack them first if it says so.

## Third-party content

- Nine services that HackTricks lists and the bundled playbooks lacked, such as Check Point, SD-WAN and Veeam, have entries written for Vantage (`OWN_PLAYBOOKS`).
- Playbook commands come mainly from [HackTricks](https://book.hacktricks.wiki), whose text is CC BY-NC 4.0: non-commercial use only, with attribution. The playbook drawer shows the credit. For commercial use, ask its authors or build without the commands:

      python3 build.py --no-playbooks         leave them out
      python3 build.py --playbooks mine.json  use your own, in the same format

- Geist and Geist Mono are embedded under the SIL Open Font License 1.1. The icons are from Lucide (ISC licence).
