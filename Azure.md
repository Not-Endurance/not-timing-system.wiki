# Functions
## Linux vs Windows
Linux is a winner as of now because:
- builds faster on a linux worker
- is overall leander and faster (including cold start) which should be cheaper in the end

## Deployment issues:
### Consumption hosting plan doesn't support `WEBSITE_RUN_FROM_PACKAGE = 1`
Instead we should upload the package in a separate storage account and use `WEBSITE_RUN_FROM_PACKAGE = <package-url>`

### Functions not detected in Overview (has warning trace after deployment)
May occur because the zip package doesn't contain `.functions` directory. This directory contains the actual function files and is hiddem, which is ignored by default in `actions/upload-artifact@v4`. Fix by adding: `include-hidden-files: true` when uploading artifact 

### Overview: We were not able to load some functions in the list due to errors. Refresh the page to try again.See details: Encountered an error (ServiceUnavailable) from host runtime. (see image)
![image](https://github.com/user-attachments/assets/fa07020c-5aed-4acb-b42c-03caf0c24de0)

May occur due to `WEBSITE_RUN_FROM_PACKAGE` url pointing to non-existing zip package
