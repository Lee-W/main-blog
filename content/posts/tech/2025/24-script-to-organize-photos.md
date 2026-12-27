Title: 讓照片自動分類的腳本
Subtitle: 我明明一直知道照片的數量很多，為什麼沒有想過早一點整理呢。
Date: 2025-06-06 23:15 +0800
Category: Tech
Tags: Python, Tool, Photo
Slug: script-to-organize-photo
Cover: /images/post-images/2025-script-to-organize-photo/Frieren.jpeg
Authors: Wei Lee
Lang: zh-tw

這篇文章想記錄下我分類照片的腳本
但一直想不到有趣的標題
原本想放棄時後才發現，這直白的標題...

<!--more-->

不就跟芙莉蓮內的魔法很像嗎！
所以才想到了這個副標題，並且附上了四月初的芙莉蓮快閃店
而且也符合現實
需要整理的照片，最早可以回朔到兩年前的...
所以我也開始接受了「恩...照片就是整理不完了吧...」

## 怎麼突然要整理照片了呢

最近源來適你有個有趣的活動 - 《工程師的搜尋紀錄》
前幾場有講到火鳳燎原、奇幻文學跟活俠傳
雖然都不太熟，但每一場都超有趣的！

想說也可以來分享些什麼，就決定分享「朝聖之路」
（也因此要從照片堆中翻出相關的照片...）

![you-went-?](/images/post-images/2025-script-to-organize-photo/you-went.jpg)

我今天把九成的投影片做完了
雖然有點花了太多時間在這件事上...
但我覺得會是一場很好玩的分享！
歡迎下週三 6/11 20:30 (TST) 透過 [這個連結](https://meet.google.com/gyr-szii-eos) 一起來找我聊聊 🙂

## 目標： 要把照片整理成什麼怎樣

G7 拍的照片會分為 jpg 跟 rw2 檔
我希望他們能根據日期以及檔案類型被歸類在不同的資料夾
大致的結構如下

```text
.
└── 2025
    ├── 0101
    │   ├── JPG
    │   └── RW2
    └── 0102
        ├── JPG
        └── RW2
```

## 腳本設計

首先要找出跟拍攝日期相關的 [Exif](https://zh.wikipedia.org/zh-tw/Exif)
其中包含

* 306 DateTime
* 36867 DateTimeOriginal
* 36868 DateTimeDigitized
* 36880 OffsetTime
* 36881 OffsetTimeOriginal
* 36882 OffsetTimeDigitized

雖然最後發現，照片們都只有 `306 DateTime`...

上次已經有了用 [Pillow](https://pypi.org/project/pillow/) 寫腳本刪除部落格照片 Exif 標籤的經驗

這次只要

1. 讀完 Exif 標籤
2. 建立資料夾
3. 再將相對應的照片放進

輕鬆愜意就能解決了

沒想到整理到 RW2 檔的時候， Pillow 告訴我

![daga-kotowaru](/images/meme/jojo-daga-kotowaru.png)

[Add support of RW2 files #1118](https://github.com/python-pillow/Pillow/issues/1118)

還好後來還是有找到適合的函式庫 [ExifRead](https://pypi.org/project/ExifRead/)

後來整理伊豆的照片時，腳本跑到一半就噴了個 `KeyError`
嗯...有 Exif 的照片，也不一定有 `DateTimeOriginal` 啊...

那剩下的照片跟影片怎麼辦？
翻了一下才發現，有兩張 HEIC 把時間記在 XMP 的 `CreateDate`
至於 iPhone 拍的 MOV，則可以從 QuickTime 的 `Keys:CreationDate` 讀到當地時間
我想照旅行當天的日期分類，所以就直接取拍攝地的年月日

這次多用了 [ExifTool](https://exiftool.org/) 來讀這些欄位
如果都讀不到，就先把檔案留在原地
畢竟好幾張照片的檔案修改日期，都是我把照片下載回來的那天...

ExifTool 要另外安裝，在 macOS 上可以用 Homebrew

```sh
brew install exiftool
```

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.13"
# dependencies = ["ExifRead", "tqdm"]
# ///

import shutil
import subprocess
from datetime import datetime
from pathlib import Path

import exifread
from tqdm import tqdm

EXIFTOOL = shutil.which("exiftool")


def parse_time(value: str) -> datetime | None:
    try:
        return datetime.strptime(value[:19], "%Y:%m:%d %H:%M:%S")
    except ValueError:
        return None


def get_time(path: Path) -> datetime | None:
    if path.suffix.lower() not in {".mov", ".mp4"}:
        with path.open("rb") as file:
            tags = exifread.process_file(file, details=False, extract_thumbnail=False)
        taken = parse_time(str(tags.get("EXIF DateTimeOriginal", "")))
        if taken:
            return taken

    if EXIFTOOL:
        result = subprocess.run(
            [
                EXIFTOOL,
                "-s3",
                "-EXIF:DateTimeOriginal",
                "-Keys:CreationDate",
                "-XMP:CreateDate",
                path.absolute(),
            ],
            capture_output=True,
            text=True,
            check=True,
        )
        for value in result.stdout.splitlines():
            if taken := parse_time(value):
                return taken
    return None


def organize(root: Path) -> None:
    if not EXIFTOOL:
        tqdm.write("ExifTool not found. Using ExifRead only.")

    files = [
        path
        for path in root.glob("**/*")
        if path.is_file()
        and not path.is_symlink()
        and path.suffix
        and path.resolve() != Path(__file__).resolve()
        and not any(part.startswith(".") for part in path.relative_to(root).parts)
    ]
    for path in tqdm(files):
        try:
            taken = get_time(path)
            if not taken:
                tqdm.write(f"Skipping {path}: no valid date")
                continue

            directory = root / taken.strftime("%Y/%m%d") / path.suffix[1:]
            if path.parent == directory:
                continue
            target = directory / path.name
            if target.exists() or target.is_symlink():
                tqdm.write(f"Skipping {path}: {target} already exists")
                continue

            directory.mkdir(parents=True, exist_ok=True)
            shutil.move(path, directory)
        except (OSError, ValueError, subprocess.CalledProcessError) as error:
            tqdm.write(f"Skipping {path}: {error}")


if __name__ == "__main__":
    organize(Path.cwd())
```

把腳本存成 `photo_organizer.py`，放在要整理的資料夾裡
在那個資料夾執行下面的指令，腳本會連子資料夾裡的檔案一起搬
如果目的地已經有同名檔案，就會跳過

```sh
uv run --script photo_organizer.py
```

就能讓照片被分類進對應的資料夾

---

什麼？你說上面那串酷酷的註解是什麼
那是 uv 根據 [PEP 723](https://peps.python.org/pep-0723/) 所實作的功能
讓使用者讀取了腳本的 metadata 後，自動去安裝需要的套件後執行腳本
👉 [uv - Running scripts](https://docs.astral.sh/uv/guides/scripts/#running-scripts)

---

結束後，照片就整理完了對吧！
對吧...

沒有，這只是個開始
再來還得花時間看完照片們，看哪些要留些不要留
畢竟[少，但是更好]({filename}/posts/book/2016/05-essentialism.md)
我已經接受照片是整理不完的事實了 🤷‍♂️
