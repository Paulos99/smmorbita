# Graph Report - workspace  (2026-11-29)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 305 nodes · 858 edges · 19 communities (18 shown, 1 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 20 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `262e7f58`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17

## God Nodes (most connected - your core abstractions)
1. `node()` - 36 edges
2. `node()` - 29 edges
3. `api()` - 24 edges
4. `selectLesson()` - 23 edges
5. `renderUsers()` - 23 edges
6. `save()` - 16 edges
7. `renderStats()` - 14 edges
8. `renderList()` - 14 edges
9. `renderEditor()` - 14 edges
10. `openPreview()` - 13 edges

## Surprising Connections (you probably didn't know these)
- `buildPages()` --calls--> `packLessonHtml()`  [EXTRACTED]
  admin.js → htmlpack.js
- `lectureBlock()` --calls--> `docxToSections()`  [EXTRACTED]
  admin.js → docx.js
- `boot()` --calls--> `showNews()`  [EXTRACTED]
  admin.js → news.js
- `api()` --calls--> `getToken()`  [EXTRACTED]
  admin.js → auth.js
- `buildLecture()` --calls--> `docxToSections()`  [EXTRACTED]
  admin.js → docx.js

## Import Cycles
- None detected.

## Communities (19 total, 1 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.08
Nodes (42): applySectionVisibility(), armCabinetBadge(), armReveals(), buildTabs(), doneLessons, EMBED_HOSTS, ensureDoneEnd(), fileExt() (+34 more)

### Community 1 - "Community 1"
Cohesion: 0.13
Nodes (28): buildLecture(), buildMaterials(), buildPages(), buildPresentation(), buildVideos(), buildWorkbook(), extOf(), extraIndex() (+20 more)

### Community 2 - "Community 2"
Cohesion: 0.14
Nodes (22): apiBase(), boot(), denied(), localApi(), loginFromNames(), materialOrderChain, mskToday(), openUsers() (+14 more)

### Community 3 - "Community 3"
Cohesion: 0.21
Nodes (14): armZoomPan(), bindPinch(), bindSwipe(), bindTap(), markZoomed(), PDFViewer, placeZoom(), stageFullButton() (+6 more)

### Community 4 - "Community 4"
Cohesion: 0.11
Nodes (15): API, API_BASES, nativeFetch, setToken(), armInstallHint(), registerShell(), error, forgotForm (+7 more)

### Community 5 - "Community 5"
Cohesion: 0.17
Nodes (19): closeUserMenu(), daysLeft(), filteredPeople(), focusNeighbor(), lessonsTitle(), lessonTitle(), onUserMenuKey(), onUserMenuPlace() (+11 more)

### Community 6 - "Community 6"
Cohesion: 0.28
Nodes (17): accessBlock(), area(), existingLine(), field(), fileBlock(), filePicker(), lectureBlock(), materialsBlock() (+9 more)

### Community 7 - "Community 7"
Cohesion: 0.25
Nodes (16): attr(), dataUri(), decodeText(), inflate(), inlineScripts(), inlineSources(), inlineStyles(), locateIndex() (+8 more)

### Community 8 - "Community 8"
Cohesion: 0.30
Nodes (14): api(), ask(), putPart(), refreshPeople(), removeUser(), resetFromRequest(), resetUser(), saveUser() (+6 more)

### Community 9 - "Community 9"
Cohesion: 0.19
Nodes (13): bindMaterialDrag(), bindSectionDrag(), catalogMaterials(), isDefaultSectionOrder(), materialOrderReady(), moveSection(), normalizeSectionOrder(), persistMaterialOrder() (+5 more)

### Community 10 - "Community 10"
Cohesion: 0.36
Nodes (13): fileList(), isImageResource(), lessonMedia(), mediaActions(), mediaChip(), openImageLightbox(), openPreview(), renderEmbed() (+5 more)

### Community 11 - "Community 11"
Cohesion: 0.30
Nodes (4): bindFreshLink(), PhotoLightbox, refreshMedia(), syncScrollLock()

### Community 12 - "Community 12"
Cohesion: 0.29
Nodes (11): closeRequest(), formatWhen(), lessonSection(), loadStats(), metric(), openStats(), renderStats(), resetCard() (+3 more)

### Community 13 - "Community 13"
Cohesion: 0.31
Nodes (10): blank(), confirmDelete(), fromLesson(), gameCard(), move(), openEditor(), renderList(), row() (+2 more)

### Community 14 - "Community 14"
Cohesion: 0.38
Nodes (6): downloadLink(), ImageViewer, imageViewUrl(), mountPreview(), previewError(), safeUrl()

### Community 15 - "Community 15"
Cohesion: 0.43
Nodes (8): chipSet(), clearUserFilters(), lessonFilter(), rememberUserForm(), renderUsers(), restoreUserFocus(), userFiltersOn(), userTools()

### Community 16 - "Community 16"
Cohesion: 0.40
Nodes (5): ensureCss(), NEWS_END, NEWS_ITEMS, NEWS_STICKERS, showNews()

### Community 17 - "Community 17"
Cohesion: 0.40
Nodes (3): allowedShell(), SHELL, shellPath()

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `getToken()` connect `Community 2` to `Community 8`, `Community 0`, `Community 4`?**
  _High betweenness centrality (0.089) - this node is a cross-community bridge._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.0782608695652174 - nodes in this community are weakly interconnected._
- **Why does `API` connect `Community 4` to `Community 0`, `Community 2`?**
  _High betweenness centrality (0.074) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.13257575757575757 - nodes in this community are weakly interconnected._
- **Why does `clearToken()` connect `Community 8` to `Community 0`, `Community 2`, `Community 4`?**
  _High betweenness centrality (0.063) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.1422924901185771 - nodes in this community are weakly interconnected._
- **Should `Community 4` be split into smaller, more focused modules?**
  _Cohesion score 0.11428571428571428 - nodes in this community are weakly interconnected._