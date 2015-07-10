* The info callout box will only be able to read up to 99 outer most containers, that is a lot of containers so we  don't currently support that many blocks with the info box.

* The functions and variables categories in the flyout menu are loaded separately from the other categories. This may cause issues adding in more menu functionality later.

* The variable and audio categories need special cases for navigation because they have less than 3 blocks.

* Unlike most other screen readers, Voiceover does not support aria treeview functions (treeroot treeitem etc.). If adding aria to a treeview, it is recommended to use aria-activedescendant="id of child node" on the parent node. This method works on all screen readers including Voiceover and allows the tree to be accessible.