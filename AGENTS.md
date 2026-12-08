# MageSuite_CmsSearch

## Overview

- Module: `MageSuite_CmsSearch`
- Namespace: `MageSuite\CmsSearch`
- Package: `creativestyle/magesuite-cms-search`
- GitLab repo: `magesuite/cms-search`
- Project: reusable MageSuite module
- Depends on:
  - `Smile_ElasticsuiteCms` (`smile/module-elasticsuite-cms-search`): the CMS page fulltext indexer action that is replaced
  - `MageSuite_ContentConstructorFrontend` (not declared): `Service\CmsPageRenderer::renderPageContents()` renders the page's content constructor components

## Summary

Makes ElasticSuite's CMS page search index the content of MageSuite content constructor pages: a preference for the ElasticSuite CMS fulltext indexer action renders each page's components from `layout_update_xml` with the store's theme and indexes the resulting text, stripped of tags and collapsed whitespace, as the page `content`.

## Features

### 1. Content constructor text in the CMS search index

- Entry: `Model/Page/Indexer/Fulltext/Action/Full.php`, preference for `Smile\ElasticsuiteCms\Model\Page\Indexer\Fulltext\Action\Full` in `etc/di.xml` (global)
- Logic:
  - `rebuildStoreIndex()` pages through `getSearchableCmsPage()` of the ElasticSuite resource model in batches of 100 by page ID, as the parent does
  - per page: `CmsPageRenderer::renderPageContents($pageData['layout_update_xml'], $storeId)` (sets the store's theme), then `strip_tags`, `htmlspecialchars_decode`, whitespace collapse
- Gotchas:
  - the WYSIWYG `content` is run through the CMS page filter and then always overwritten with the rendered component text; a page without content constructor components is indexed with empty content, so plain WYSIWYG pages are found only by title/meta fields
  - the class extends the Smile action but does not call its constructor and re-declares its private members; the parent's frontend design area loading (`AreaList::load(PART_DESIGN)`) and `RemoveTags` filter are not used. Re-check this class after every ElasticSuite update, because changes to the parent's `rebuildStoreIndex()` are not inherited

## Known inaccuracies

- `etc/module.xml` does not sequence `MageSuite_ContentConstructorFrontend`, and `composer.json` does not require it
- no tests
