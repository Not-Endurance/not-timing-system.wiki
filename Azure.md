# Azure Functions
## Linux vs Windows
Linux is a winner as of now because:
- builds faster on a linux worker
- is overall leander and faster (including cold start) which should be cheaper in the end

## Deployment issues:
- Consumption hosting plan doesn't support `WEBSITE_RUN_FROM_PACKAGE = 1` - instead we should upload the package in a separate storage account and use `WEBSITE_RUN_FROM_PACKAGE = <package-url>`
- Package doesn't contain `.functions` directory. This directory contains the actual function files and is hiddem, which is ignored by default in `actions/upload-artifact@v4` - Fix by adding: `include-hidden-files: true` when uploading artifact 
