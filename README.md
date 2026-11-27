# Markdown Web Novel Docs Archive

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Format: Markdown](https://img.shields.io/badge/Format-Markdown-000000.svg?logo=markdown&logoColor=white)](https://daringfireball.net/projects/markdown/)
[![Chapters: 1,103](https://img.shields.io/badge/Chapters-1%2C103-blue.svg)](#collection)

A structured, offline-ready Markdown archive of Vietnamese web novels organized by title, complete with per-book tables of contents, chapter-by-chapter navigation links, and clean plain-text formatting for reading directly on GitHub or in any local Markdown viewer.

## Key Features

- **100% Pure Markdown**: Lightweight, portable `.md` files with zero build step or external dependencies.
- **Per-Novel Table of Contents**: Each book directory includes a dedicated `README.md` indexing every chapter.
- **Seamless Chapter Navigation**: Every chapter (`chuong_<N>.md`) provides top and bottom navigation links to the Table of Contents as well as the previous and next chapters.
- **Structured Chapter Metadata**: Each chapter includes its chapter number, original source URL, and archive timestamp in a consistent footer.
- **GitHub & Offline Friendly**: Browse directly on GitHub, read locally in VS Code or Obsidian, or convert to EPUB/PDF with standard Markdown tools such as Pandoc.

## Collection

| Novel Title (Vietnamese) | Directory | Chapters | Start Reading |
| --- | --- | ---: | --- |
| *Bắt Đầu Ác Nô Lấn Chủ: Ta Có Giết Chóc Hệ Thống* | [`bat-dau-ac-no-lan-chu-ta-co-giet-choc-he-thong/`](bat-dau-ac-no-lan-chu-ta-co-giet-choc-he-thong/README.md) | 383 | [Table of Contents](bat-dau-ac-no-lan-chu-ta-co-giet-choc-he-thong/README.md) · [Chapter 1](bat-dau-ac-no-lan-chu-ta-co-giet-choc-he-thong/chuong_1.md) |
| *Vào Tù Mười Năm, Ai Còn Thấy Việc Nghĩa Hăng Hái Làm A* | [`vao-tu-muoi-nam-ai-con-thay-viec-nghia-hang-hai-lam-a/`](vao-tu-muoi-nam-ai-con-thay-viec-nghia-hang-hai-lam-a/README.md) | 720 | [Table of Contents](vao-tu-muoi-nam-ai-con-thay-viec-nghia-hang-hai-lam-a/README.md) · [Chapter 1](vao-tu-muoi-nam-ai-con-thay-viec-nghia-hang-hai-lam-a/chuong_1.md) |

**Total**: 2 novels · 1,103 chapters.

## Tech Stack & Project Structure

- **Format**: GitHub Flavored Markdown (`.md`)
- **Encoding**: UTF-8

```text
docs/
├── README.md                                                  # Repository overview and catalog
├── LICENSE                                                    # MIT License
├── bat-dau-ac-no-lan-chu-ta-co-giet-choc-he-thong/
│   ├── README.md                                              # Book table of contents (383 chapters)
│   ├── chuong_1.md
│   └── ... (chuong_383.md)
└── vao-tu-muoi-nam-ai-con-thay-viec-nghia-hang-hai-lam-a/
    ├── README.md                                              # Book table of contents (720 chapters)
    ├── chuong_1.md
    └── ... (chuong_720.md)
```

## Prerequisites & Getting Started

### Read Online on GitHub

Open any book's Table of Contents from the [Collection](#collection) table above and click a chapter link. Use the navigation links at the top or bottom of each page to move between chapters.

### Clone for Offline Reading

**Prerequisites**: [Git](https://git-scm.com/) and any Markdown viewer or editor (e.g., [VS Code](https://code.visualstudio.com/), [Obsidian](https://obsidian.md/), or Typora).

```bash
git clone https://github.com/sinhsac/docs.git
cd docs
```

You can then open the cloned folder in your preferred Markdown reader or search across all chapters from the command line:

```bash
# Example: search for a keyword across all chapters
grep -rn "Thẩm Dục" bat-dau-ac-no-lan-chu-ta-co-giet-choc-he-thong/
```

## License

This repository is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
