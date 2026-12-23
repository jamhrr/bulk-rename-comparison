# Bulk Rename Utility: Which Batch Renamer Deserves a Place on Your PC — BRU, PowerRename and ZRename Compared

You have a folder with 2,000 photos named `DSC_4821.jpg`, or a pile of logs that need a date prefix before they go to backup, or an MP3 collection where every track is `track01.mp3`. Renaming those by hand is not tedious, it is dangerous — one slip and a file is gone. This guide covers the three tools people actually land on when they search for a bulk rename utility: **Bulk Rename Utility** (the heavyweight), **PowerRename** (the free one already inside Windows), and **ZRename** (the open-source cross-platform newcomer). By the end you will know exactly which one fits your job, and none of them will cost you a cent unless you are renaming files for a business.

## The 30-second answer

| Tool | Cost | Platforms | Best for |
| --- | --- | --- | --- |
| Bulk Rename Utility | Free for personal use; commercial use requires a paid license | Windows XP through 11, Server 2000–2025 | Massive, messy jobs — photo libraries, file servers, log archives |
| PowerRename | Free (part of Microsoft PowerToys) | Windows | Quick search-and-replace and regex jobs on selected files |
| ZRename | Free, open source (GPL-3.0) | Windows 10/11 and Linux | Safety-critical batches: preview, validation, and undo that survives a reboot |

There is also Advanced Renamer, a long-standing Windows tool with saved rule profiles and metadata support. It is closed source and Windows-only, and it sits in the same middle ground as the three above — I focus on the three where I can give you verified detail.

## Bulk Rename Utility: the heavyweight

Bulk Rename Utility (BRU) started life as a freeware Visual Basic tool and was later completely rewritten in C++, which is why it can chew through folders containing well over 100,000 entries and rename thousands of files in seconds while keeping a memory footprint small enough to leave running all day.

What makes it the tool photographers and sysadmins keep on the taskbar:

- **Text operations on steroids.** Add, remove, replace, or insert text; convert case; auto-number with flexible padding rules; append dates in many formats; change or strip extensions — all combinable, and you can reorder the renaming operations so they apply in the sequence you want.
- **Metadata renaming.** Pull the EXIF "date taken" and resolution out of JPGs to turn `dsc1790.jpg` into something like `NewYork1.jpg`, rename MP3s from their ID3 tags (artist, album, track), or use more than a hundred Windows file properties for video and documents. Recent versions added EXIF support for `.dng`, `.heic`, `.heif`, `.avif` and a long list of camera RAW formats, plus optional PDF and MediaInfo tags.
- **Import a rename list.** Feed it a text file with `old name,new name` (pipe or comma separated) and it renames only the files on that list — handy when the mapping was decided elsewhere.
- **Safety nets.** A detailed preview shows old and new names side by side with removed, changed, and added text highlighted, and it can generate an undo batch file for rollback. You can save your whole rule set as a favorite and reuse it, and log every rename for audit trails.
- **Deployment-friendly.** Recursive sub-directory processing, a "Bulk Rename Here" Explorer context menu, a portable no-install ZIP version, 32-bit and 64-bit builds, and dark mode.

The one thing to be clear about: it is free for personal, private use, but using it inside a business requires a commercial license from the vendor. If that is you, factor it in before standardizing on it across a team.

## PowerRename: the free one already on your PC

PowerRename ships with Microsoft PowerToys. Select files in File Explorer, right-click, choose **Rename with PowerRename**, and you get a search-and-replace pane with a live preview and support for regular expressions. Made a mistake? Explorer's Undo Rename (Ctrl+Z) reverses the last change.

Two things it does surprisingly well:

- **Date-based renaming.** Variables like `$YYYY`, `$MMM`, `$DD` let you inject a file's creation date into its name. Searching for `powertoys` and replacing with `$MMM-$DD-$YY-powertoys` turns `powertoys.png` into `Nov-02-20-powertoys.png`.
- **Counters with padding.** A replace string like `Image_${padding=4;increment=2;start=10}_` turns `a.jpg`, `ab.jpg`, `abc.jpg` into `Image_0010_.jpg`, `Image_0012_b.jpg`, `Image_0014_bc.jpg`.

It also reads photo EXIF metadata (camera make and model, ISO, aperture, shutter, GPS coordinates, date taken) into rename variables, and you can use the Boost regex library in settings for lookbehind patterns the standard library does not support. If you are rusty at regex, Copilot can draft the expressions for you.

Where it falls short: one rule set per pass, no saved profiles, no JavaScript logic, and it is limited to what you select in Explorer. For a one-off cleanup of a few hundred files, that is fine. For a recurring weekly job, it is not.

## ZRename: open source, and the undo actually works

ZRename is the newcomer worth knowing about — free, GPL-3.0, built in Rust, and the only one of the three that runs on both Windows and Linux.

Its pitch is safety, and the design backs it up. Nothing touches the disk while you build rules; the plan is validated against the real filesystem first (collisions, characters Windows rejects, device names like `CON.txt`, the 255-byte ext4 versus 255 UTF-16-unit NTFS name limits, and the 260-character MAX_PATH ceiling). The undo journal is written and flushed to disk *before* the first rename happens, so a crash mid-batch still leaves a complete record — and undo works even after a reboot, verifying each file's size and modification time before restoring it. Overwriting is never the default, and it refuses to let two selected files converge on the same name.

You get eleven stackable rule types, metadata tokens across `exif`, `id3`, `video`, `pdf`, `file`, `folder`, `hash` and `counter` namespaces, ready-made presets (photos to date-based names, TV episodes to `S01E02`, sanitizing names for USB/FAT32), rich filters (extension, glob, regex, size range, modified date, subfolder depth), and a CLI that runs the same presets from scripts or cron — `zrename run ~/Pictures/import --preset "Photos → date-based"` gives you a dry run, `--apply` executes it, `zrename undo` rolls it back.

The speed numbers are credible: scanning, planning and validating 2,000 JPEGs takes 18 ms, applying them to disk with the journal flushed takes 103 ms, and 100,000 files scan, plan and validate in 665 ms even with EXIF lookups on every row.

## Side by side

|  | Bulk Rename Utility | PowerRename | ZRename |
| --- | --- | --- | --- |
| Regex | Yes | Yes (Boost option) | Yes, stacked rules |
| JavaScript logic | Yes (conditions and `parseTags`) | No | No (token formatters instead) |
| EXIF / ID3 / file properties | EXIF, ID3, 100+ Windows properties, PDF/MediaInfo | EXIF variables, file dates | EXIF, ID3, video, PDF, file, hash |
| Saved profiles | Favorites (`.bru`) | No | Presets, shared between GUI and CLI |
| Undo | Undo batch file | Ctrl+Z in Explorer | Journalled, survives reboot |
| Cross-platform | Windows only | Windows only | Windows and Linux |
| Cost | Free personal / paid commercial | Free | Free, open source |

## Which one for your job

- **A few hundred files, right now, in Explorer:** PowerRename. It is free, already available once PowerToys is installed, and Ctrl+Z has your back.
- **A photo or music library with thousands of files, recurring cleanups, or a company file server:** Bulk Rename Utility. Its metadata renaming, favorites, CSV import and logging are unmatched — just remember the commercial license rule if this is work.
- **Anything where a wrong rename would really hurt, or you are on Linux:** ZRename. The validated plan and reboot-proof undo are worth more than any feature list, and the CLI makes it repeatable.

## One more reason you might have searched this

A lot of people looking for a bulk rename utility are developers and indie makers who are building their own file tool and wondering how to charge for it. If that is you, the boring-but-important part is payments: handling cards, subscriptions, sales tax, VAT, invoices and chargebacks on your own is a worse job than the rename engine itself.

[👉 Creem](https://www.creem.io/affiliate?code=AFFPITIGS8RX) is a merchant-of-record platform aimed exactly at this crowd — SaaS apps, AI tools, indie utilities. It takes 3.9% + 40¢ per successful transaction with no setup or monthly fees, and as the legal seller on every sale it calculates and remits sales tax, VAT and GST globally, issues compliant invoices, screens for fraud and absorbs chargebacks. You can charge subscriptions, one-time payments, usage-based billing or credit wallets, and it has a built-in affiliate program: you invite partners by email, set one commission rate, and payouts are handled for you (affiliates verify identity, then get paid on the 1st and 15th, with a $50 minimum). Reviews on Trustpilot and G2 consistently point at fast support and painless integration as the strong points.

Full disclosure so there are no surprises later: that Creem link carries my referral code. If you sign up through it I earn a commission, it costs you nothing extra, and nothing above changes — the pricing is the same with or without it. If you are not shipping a product, ignore this section entirely; the three renamers above are free and need nothing from anyone.
