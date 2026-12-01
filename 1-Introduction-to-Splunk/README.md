# 1. Introduction to Splunk

> **Splunk Education (STEP)** · Intro to Splunk (eLearning) · 11 lesson (Rise 360) + Activity 2 (assessment)
> Tiap lesson ada di subfolder sendiri (`NN-Nama-Lesson/README.md` + `img/`).

## Daftar Lesson
| # | Lesson | Durasi | Inti |
|---|---|---|---|
| 1 | [What is Splunk?](01-What-is-Splunk/) | 4:44 | Data mesin → index (sourcetype → event → timestamp) → search, report, dashboard, pivot, alert |
| 2 | [Using Splunk Web](02-Using-Splunk-Web/) | 4:05 | Apps & roles, Home app, 8 komponen Search & Reporting, host/source/sourcetype |
| 3 | [Using Search](03-Using-Search/) | 5:28 | Time range wajib, search job, tab hasil, job lifetime 10 mnt vs shared 7 hari, export, Fast/Smart/Verbose, timeline |
| 4 | [Exploring Events](04-Exploring-Events/) | 1:47 | Event terbaru di atas, tampilan waktu ikut time zone user, add/exclude/new search dari klik teks, detail field |
| 5 | [Using Search Terms](05-Using-Search-Terms/) | 1:41 | Wildcard, case-insensitive, AND/OR/NOT huruf besar, urutan NOT→OR→AND, kutip & escape |
| 6 | [What are Commands?](06-What-are-Commands/) | 3:55 | 5 komponen SPL, pipe, stats by, search di pipeline, nilai di command case-sensitive, 6 best practice |
| 7 | [What are Knowledge Objects?](07-What-are-Knowledge-Objects/) | 2:50 | 5 kategori KO (interpretation, classification, enrichment, normalization, data models), peran Knowledge Manager |
| 8 | [Creating Reports](08-Creating-Reports/) | 6:30 | iplocation & geostats, 4 quick reports, Save As Report, naming convention, Display For & Run As, scheduling |
| 9 | [Creating Dashboards](09-Creating-Dashboards/) | 7:26 | top (default 20) & timechart, Save As Dashboard, Classic vs Studio, Add Panel, edit mode, drilldown |
| 10 | [Dashboard Studio](10-Dashboard-Studio/) | 2:51 | Clone in Dashboard Studio, Absolute vs Grid, edit mode (JSON, data sources), drag-resize panel |
| 11 | [Additional Resources](11-Additional-Resources/) | Bacaan | Training & Certification, How-To YouTube, Docs, Lantern |
| – | Activity 2 (assessment) | – | ⏳ |

## Ringkasan Satu Kalimat
> Splunk menelan data mesin dari mana saja, memberi label sourcetype, memecahnya jadi event ber-timestamp di dalam index, lalu semua fitur lain (search, report, dashboard, pivot, alert) dibangun di atas index itu; aksesnya diatur lewat app dan role.
