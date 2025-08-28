# PPTX Generation and Image Tools

This repository contains a small collection of Node.js and Python scripts for generating and manipulating PowerPoint presentations and images.  It was originally developed as part of an internal OpenAI project and illustrates how to build slide decks programmatically, convert presentations to images, and assemble montages of multiple images.  Although the individual scripts are independent, they work well together when creating polished slide decks and associated graphics.

## Contents

The top‑level of this repository includes the following files:

| File | Description |
|-----|-------------|
| **`answer.js`** | Node.js script that uses [pptxgenjs](https://gitbrent.github.io/PptxGenJS/) and FontAwesome icons to generate a PowerPoint presentation.  The current version defines a simple 16×9 template with a title slide and placeholders for additional slides.  Running this file with Node will produce an `answer.pptx` file in the working directory. |
| **`slides_template.js`** | A more comprehensive template for presentations created with `pptxgenjs`.  It defines constants for slide dimensions, font sizes, colours and helper functions (such as cropping or containing images).  It also demonstrates how to add charts, tables, timelines and other layouts.  You can refer to this file when adding new slides to `answer.js`. |
| **`create_montage.py`** | Python script that takes a list of PNG files or a directory containing PNG files and stitches them into a single montage image.  It uses [Pillow](https://python-pillow.org/) to open and manipulate images and supports resizing the final montage to a maximum dimension via the `--max_size` option. |
| **`pptx_to_img.py`** | Python script for converting a PowerPoint file (`.pptx`) to a set of PNG images.  It relies on LibreOffice (`soffice`), [pdf2image](https://github.com/Belval/pdf2image) and [python‑pptx](https://python-pptx.readthedocs.io/) to rasterise slides, add optional padding, and detect when content overflows beyond the slide canvas.  This tool is helpful when previewing generated presentations or ensuring that content stays within the slide boundaries. |
| **`placeholder_light_gray_block.png`** | A simple light grey image used as a placeholder in the slide templates.  When customising your own deck you should replace this image with your own assets or generated artwork. |
| **`package.json`** | Lists the Node.js dependencies required for the presentation scripts, including `pptxgenjs`, `prismjs` for syntax highlighting, `tailwindcss` for styling helpers and FontAwesome icon packages. |

## Requirements

### Node.js

This project uses [Node.js](https://nodejs.org/) to generate PowerPoint files.  To install the JavaScript dependencies, run:

```bash
npm install
```

You can then generate the sample presentation by executing:

```bash
node answer.js
```

The script will create `answer.pptx` in the current directory.  To customise your own slides, edit `answer.js` and refer to the helper functions defined in `slides_template.js`.

### Python

The Python utilities require Python 3.7 or later along with a few third‑party packages.  To install the dependencies, run:

```bash
pip install pillow pdf2image python-pptx numpy
```

`pptx_to_img.py` also relies on LibreOffice to convert `.pptx` files to PDF before rasterising them.  Make sure the `soffice` command is available on your system.

#### Creating a Montage

To create a montage of multiple PNG images:

```bash
python create_montage.py --input_dir path/to/images --output montage.png
```

Alternatively, you can specify files explicitly with `--input_files`:

```bash
python create_montage.py --input_files img1.png img2.png img3.png --output montage.png
```

Use the `--max_size` option to control the maximum dimension of the final montage (defaults to 2048 pixels).

#### Converting PPTX to Images

To convert a PowerPoint file into PNGs for preview or overflow checking:

```bash
python pptx_to_img.py --help
```

This script produces PNG files for each slide and can optionally enlarge the deck to detect content that bleeds off the slide.  See the source code comments for details.

## License

The original code in this repository is © OpenAI.  The scripts are provided as‑is for educational and demonstration purposes.

## Contributing

Feel free to fork this repository and modify the scripts to suit your own projects.  If you find bugs or have suggestions, please open an issue or submit a pull request on GitHub.