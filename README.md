# Awesome Product Data

A curated list of open source tools, open standards, open data and research for getting product data off the web and into a clean, matched catalog.

Every online shop describes its products in its own way. The same pair of headphones can appear under a dozen titles, with the brand spelt differently, the colour in the title on one site and in a separate field on another, and a barcode on some listings and none on others. Before anyone can compare prices, build a search index or answer a question such as "who sells this and for how much", that data has to be collected from web pages, parsed into fields, tied to a stable identifier such as a GTIN (the number behind a barcode), and matched so that listings of the same product are recognised as one. This list collects the open projects, standards, datasets and papers for each of those steps.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are projects by the maintainers of this list, and entries marked "(maintained by the list authors' affiliates)" are by organisations related to them; see [Disclosure](#disclosure).

## Contents

- [Standards and vocabularies](#standards-and-vocabularies)
- [Extraction and crawling](#extraction-and-crawling)
- [Identifiers and barcodes](#identifiers-and-barcodes)
- [Matching and catalog resolution](#matching-and-catalog-resolution)
- [Open product databases](#open-product-databases)
- [Datasets](#datasets)
- [Research](#research)
- [Related lists](#related-lists)

## Standards and vocabularies

- [GS1 Digital Link toolkit](https://github.com/gs1/GS1DigitalLinkToolkit.js) - JavaScript toolkit for translating between GS1 element strings (such as a GTIN with a batch number) and GS1 Digital Link web addresses.
- [GS1 Web Vocabulary](https://github.com/gs1/WebVoc) - Development site for the GS1 Web Vocabulary, an extension of schema.org for describing products with GS1 attributes.
- [Schema.org](https://github.com/schemaorg/schemaorg) - Source of the schema.org vocabulary, including the `Product`, `Offer` and `AggregateRating` types that shops use to mark up product pages.
- [Shopify product taxonomy](https://github.com/Shopify/product-taxonomy) - Open, versioned taxonomy of product categories and attributes, with mappings to other taxonomies.

## Extraction and crawling

- [cartiq-crawler](https://github.com/cartiq-ai/cartiq-crawler) - Sitemap-driven e-commerce crawler that classifies pages and extracts product fields with small local language models (maintained by the list authors).
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Open source crawler that turns web pages into Markdown and structured data for language model pipelines.
- [Crawlee](https://github.com/apify/crawlee) - Node.js library for crawling and browser automation, with request queues, proxy rotation and storage.
- [extruct](https://github.com/scrapinghub/extruct) - Python library that extracts embedded metadata (JSON-LD, Microdata, RDFa and Open Graph) from HTML, where most product pages carry their schema.org data.
- [Firecrawl](https://github.com/firecrawl/firecrawl) - Self-hostable crawler that turns web pages into Markdown and structured data through an API.
- [LLM Scraper](https://github.com/mishushakov/llm-scraper) - TypeScript library that turns a web page into structured data described by a schema, using a language model.
- [mdcrawl](https://github.com/Skelf-Research/mdcrawl) - Open-source, self-hosted tool to convert web pages to Markdown, run Redis-backed link and sitemap crawls, and extract JSON via OpenAI-compatible models (maintained by the list authors' affiliates).
- [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) - Python scraping library that builds extraction pipelines from a prompt and a language model.
- [Scrapy](https://github.com/scrapy/scrapy) - Python framework for writing web crawlers and extracting structured data from pages.
- [web-poet](https://github.com/scrapinghub/web-poet) - Python library for writing page objects, reusable extraction code kept separate from the crawler that fetches the page.

## Identifiers and barcodes

- [Biip](https://github.com/jodal/biip) - Python library that interprets the data in barcodes, including GTINs, GS1 element strings and SSCCs.
- [python-barcode](https://github.com/WhyNotHugo/python-barcode) - Python library for generating standard barcodes, including EAN-13, UPC-A and ISBN.
- [python-stdnum](https://github.com/arthurdejong/python-stdnum) - Python library for parsing and validating standard numbers, including EAN, ISBN and ISSN check digits.
- [Quagga2](https://github.com/ericblade/quagga2) - JavaScript barcode scanner that reads EAN, UPC and other barcodes from a camera or image in the browser.
- [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) - C++ library for reading and writing barcodes, with wrappers for Python, Android, iOS and WebAssembly.

## Matching and catalog resolution

- [cartiq-mcp](https://github.com/cartiq-ai/cartiq-mcp) - MCP server that lets AI agents resolve merchant titles and barcodes to canonical products, and read offers, through the CartIQ API; needs an API key (maintained by the list authors).
- [Dedupe](https://github.com/dedupeio/dedupe) - Python library for fuzzy matching, deduplication and entity resolution on structured data, trained with active learning.
- [Libem](https://github.com/abcsys/libem) - Python toolchain for entity matching with language models, with benchmarks on product matching datasets.
- [PyDI](https://github.com/wbsg-uni-mannheim/PyDI) - Python framework from the University of Mannheim for end-to-end data integration, including schema matching, entity matching and data fusion.
- [Splink](https://github.com/moj-analytical-services/splink) - Python library for probabilistic record linkage and deduplication that runs on DuckDB, Spark and other backends.
- [Zingg](https://github.com/zinggAI/zingg) - Entity resolution tool built on Spark that learns matching rules from labelled pairs.

## Open product databases

- [Open Beauty Facts](https://world.openbeautyfacts.org/) - Collaborative open database of cosmetics and personal care products, keyed by barcode, from the Open Food Facts project.
- [Open Food Facts data](https://world.openfoodfacts.org/data) - Daily exports of the Open Food Facts database, millions of food products keyed by barcode, under the Open Database License.
- [Open Food Facts JavaScript SDK](https://github.com/openfoodfacts/openfoodfacts-js) - Official JavaScript and TypeScript package for reading from the Open Food Facts API.
- [Open Food Facts server](https://github.com/openfoodfacts/openfoodfacts-server) - Database, API server and website behind Open Food Facts, a collaborative database of food products.
- [Open Library data dumps](https://openlibrary.org/developers/dumps) - Monthly bulk exports of Open Library's book and edition records, including ISBNs.
- [Robotoff](https://github.com/openfoodfacts/robotoff) - Open Food Facts service that predicts product facts, such as brands, labels and categories, from photos and text.

## Datasets

- [Amazon Berkeley Objects](https://amazon-berkeley-objects.s3.amazonaws.com/index.html) - Product listings with multilingual metadata, catalog images and 3D models, released under CC BY 4.0.
- [Amazon Reviews 2023](https://amazon-reviews-2023.github.io/) - Large dataset of reviews and item metadata (titles, features, prices and categories) across Amazon product categories.
- [Web Data Commons schema.org data](https://webdatacommons.org/structureddata/) - Regular extractions of schema.org, Microdata and RDFa data, including products and offers, from the Common Crawl.
- [WDC Products](https://webdatacommons.org/largescaleproductcorpus/wdc-products/) - Benchmark for product matching built from offers marked up with schema.org on many shops.

## Research

- [Deep Entity Matching with Pre-Trained Language Models](https://arxiv.org/abs/2004.00584) - Paper (PVLDB 2020) introducing Ditto, which treats entity matching, including product matching, as sequence-pair classification.
- [Entity Matching using Large Language Models](https://arxiv.org/abs/2310.11244) - Paper comparing prompted and fine-tuned language models on product and other entity matching benchmarks.
- [ExtractGPT](https://arxiv.org/abs/2310.12537) - Paper exploring how well large language models extract attribute values from product titles and descriptions.
- [MAVE](https://arxiv.org/abs/2112.08663) - Paper (WSDM 2022) introducing a dataset of three million attribute-value annotations on Amazon product pages.
- [WDC Products: A Multi-Dimensional Entity Matching Benchmark](https://arxiv.org/abs/2301.09521) - Paper describing the WDC Products benchmark and how it varies corner cases, unseen products and training size.

## Related lists

- [Awesome Entity Resolution](https://github.com/OlivierBinette/Awesome-Entity-Resolution) - Entity resolution software, papers and resources.
- [Awesome LLM Web Crawling](https://github.com/Skelf-Research/awesome-llm-web-crawling) - Open source crawlers, content extractors and HTML-to-Markdown tools for language model pipelines (maintained by the list authors' affiliates).
- [Awesome Web Scraping](https://github.com/lorien/awesome-web-scraping) - Libraries, tools and APIs for web scraping and data processing.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by cartiq-ai, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations that share an owner with cartiq-ai. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
