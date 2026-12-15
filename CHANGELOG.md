# Change Log

## [Unreleased]
## Changed
- updated dependencies to fix security vulnerabilities (undici, lodash, markdown-it, vite and others)
- settings page banner promotes ONLYOFFICE Docs Connect instead of the discontinued ONLYOFFICE Docs Cloud

## Fixed
- "App loading error" when opening attachments in the editor: the editor page is migrated from the removed `confluence:fullPage` module to `global:fullPage`
- the View action is missing for attachments in view-only formats (doc, odt, txt and others) when the user has edit permission; clicking the file name opens an attachment only if Edit or View is available for it

## 2.1.0
## Added
- new empty file templates
- Forge settings page for configuring ONLYOFFICE Docs connection and demo server access
- space page and content action for browsing Confluence pages, blog posts, and attachments
- content tree actions to create, open, download, and delete attachments
- support for opening referenced documents from the editor

## Changed
- migrated the app from the legacy Atlassian Connect remote app to Forge with Custom UI
- extended list of supported formats
- improved the file browser with localized UI, search, filters, sorting, breadcrumbs, and pagination
- updated editor authorization and configuration flow to use Forge resolvers and backend editor config

## Fixed
- duplicate attachment name handling during file creation
- error states for missing editor configuration, unavailable ONLYOFFICE Docs API, and missing content
- editor session reauthorization before session expiration

## Removed
- legacy Atlassian Connect remote app and related deployment assets

## 1.2.0
## Added
- creating new documents
- user image in editor
- editing pdf
- Paste Special to add a link between files

## Changed
- extended list of supported formats

## 1.0.0
## Added
- configuration page
- collaboration editing for DOCX, XLSX, PPTX
- view option DJVU, DOC, DOCM, DOCX, DOT, DOTM, DOTX, EPUB, FB2, FODT, HTML, MHT, ODT, OTT, OXPS, PDF, RTF, TXT, XPS, XML, CSV, FODS, ODS, OTS, XLS, XLSM, XLSX, XLT, XLTM, XLTX, FODP, ODP, OTP, POT, POTM, POTX, PPS, PPSM, PPSX, PPT, PPTM, PPTX
- JWT support
