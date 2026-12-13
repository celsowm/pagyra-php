# Pagyra PHP

An HTML-to-PDF library written in PHP. It parses HTML and CSS, lays out documents and writes PDF files without Chromium, wkhtmltopdf or an external rendering service.

Pagyra PHP is a port of [pagyra-js](https://github.com/celsowm/pagyra-js). It is under active development and does not yet implement the entire CSS or SVG specification.

## Getting started

Requirements: PHP 8.2 or newer, the DOM extension and Composer.

To try the current development version:

```sh
git clone https://github.com/celsowm/pagyra-php.git
cd pagyra-php
composer install
```

Create `example.php` in the repository directory:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use Pagyra\Pagyra;

$pdf = Pagyra::renderHtmlToPdf([
    'html' => '<h1>Hello, world!</h1><p>Generated with Pagyra PHP.</p>',
    'css' => '@page { size: A4; margin: 15mm; }',
]);

file_put_contents(__DIR__ . '/output.pdf', $pdf);
```

Run `php example.php` and open `output.pdf`.

## What works today

- HTML and CSS styling, including selectors, custom properties and print media rules.
- Block and inline layout, floats, flexbox, grid and tables.
- Page sizes, margins, page breaks and widow/orphan handling.
- JPEG and PNG images, basic vector SVG and CSS backgrounds.
- TrueType font embedding and subsetting, WOFF1 fonts and clickable links.

These are supported subsets, not claims of full browser compatibility. Advanced SVG, WOFF2, complex text shaping, WebP rendering and independent page headers/footers are among the remaining gaps. See the [support matrix](docs/SUPPORT_MATRIX.md) before migrating an existing document template.

## Local playground

```sh
composer playground
```

Open http://127.0.0.1:5177 to try the renderer locally.

## Development

```sh
composer test
composer test:parity
```

The project uses pagyra-js as its behavioral reference. The goal is equivalent rendering for shared fixtures, not identical source code.

- [CSS and rendering support](docs/SUPPORT_MATRIX.md)
- [Rendering options and implementation notes](docs/IMPLEMENTATION_NOTES.md)
- [Porting roadmap](PLAN.md)

## License

MIT (as declared in `composer.json`).
