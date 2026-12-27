NtrnxXmlNodeRemover
====================

Extension:NtrnxXmlNodeRemover is an extension for MediaWiki that removes specific XML nodes from MediaWiki's output—nodes that could otherwise provide anonymous users with insights into permissions, files, or templates—thereby minimizing security risks.

This extension is available separately, but it is also included with [Mediawiki-Secure-and-Split-LocalSettings](https://github.com/Nitrinax/Mediawiki-Secure-and-Split-LocalSettings).

# The current settings for this extension are as follows:

- Removes the block containing permission errors for anonymous users in the edit view
$wgNtrnxRemoveSourcecodeViewReasonGroupNode = true;

- Removes the 'templatesUsed' block for anonymous users in the edit view
$wgNtrnxRemoveSourcecodeViewTemplateGroupNode = true;
