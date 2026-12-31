# MedJianDu
This is a han-dynasty bamboo slips dataset.

# Han-Dynasty Medical Bamboo & Silk Manuscripts — Dataset 

Four corpora (Mawangdui, Tianhui, Wuwei, Zhangjiashan), each with a **slip-level** folder (character detection annotations) and a **character-level** folder (single-character crops).

For every corpus `<Name>`:

```
<Name>_slip/
├── image/acquisition.txt   Where to download the slip images 
├── label/*.xml             One Pascal VOC file per slip: per-character bounding boxes
└── <Name>统计表.xlsx        Per-character-class statistics

<Name>_character/
├── label_V4.tsv            Index of every character box: path, char, book
└── <Name>/<char>/<ID>.png  Single-character crops grouped by character class
```

**Corpus names:** Mawangdui (马王堆), Tianhui (天回), Wuwei (武威), Zhangjiashan (张家山).

### Slip XML (`*_slip/label/*.xml`)

- `<filename>` — matching slip image (`1728.xml` ↔ `1728.bmp`)
- `<source>` — corpus, chapter, slip, excavation site, dynasty, script
- `<size>` — slip image width and height
- `<object>` — one character: `<name>` = character, `<column>` = text column, `<bndbox>` = xmin / ymin / xmax / ymax

### Character TSV (`*_character/label_V4.tsv`)

Tab-separated, columns `path`, `char`, `book`:

```
㝅/993.png	㝅	马王堆医学简帛
```

`path` is relative to `<Name>/` and the folder name is the class label. The numeric ID in the filename is that box's index within the corpus.
