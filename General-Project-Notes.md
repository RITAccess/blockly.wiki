
**6/3/15:** We wiped the version of blockly that was being used and are starting over. The previous parts that were modified had bad documentation and created a few glitches so we decided to start from scratch since we want to create a custom navigation system anyways. 
 
**6/16/15:** Referred to when creating the comments section is Important Blocks. Important Blocks are any block that can stand on its own without being connected. Non-important blocks are the blocks which need to be connected to important blocks. **This is out of date information but there may be remnants still left of these terms**

**7/1/15:** The Quick Reference Guide contains every block with detail about it. Each block in the Quick Reference Guide has an anchor tag around the header of the block name. The anchor tag is equivalent to the type of the block. They type is an attribute of the block in the XML.

**7/14/15:** Block prefixes will handle up to 701 blocks nested or down after that the getAlphabetical no longer handles letters. 

**7/15/15:** We are using the xml to put blocks from the toolbox to the workspace since the toolbox is very nested into the workspace and you cannot add blocks from the toolbox to the workspace without a mouse click. This way we can put blocks via the keyboard instead.

**7/16/15:** Each p tag in the right-hand comment box has an id equal to the id of the corresponding block. These are assigned in tree_view.js displayComments().

**7/16/15:** There is a function Blockly.hideChaff() - this hides the flyout when called.

**8/3/15:** In order to detect whenever a new block is added into the scene by us, so that we can grab that block as soon as its created, we create it with a comment attached.  This comment is "`4*K".  (the first symbol is the grave key).  We feel that it is unlikely a user would ever leave this specific comment on a block, so it's safe to use, since using this to tag the block as it enters the scene is the easiest way to immediately find it.  The tag is removed as soon as it is found.

**8/7/2015** As of right now to add blocks to the scene you can select a menu block and hit F to add it to coordinates 0,0 but once a block is on the scene you select it with E hit A or D to select your connection then hit C to save it. Hit E then E again to bypass a bug then you open the menu and select a compatible block and hit G it will connect those blocks.

**8/7/15:** Blockly workspace blocks are read from top to bottom when exporting code. After top to bottom the workspace is read from left to right.

**About Reading the Menu**  
     The default strings for each block in Blockly are stored in messages.js however, each block is formed by a concatenation of several different strings and there was no reasonable way to procedurally combine the strings for each block. That is where the blockToString() function comes in, it contains a switch statement that takes the blocks type and returns the string for that block.
     The readToolbox() function is called after menu_navDown() or menu_navUp() is called to read the block. It calls blockToString() and updates an invisible Div <blockReader> on the page that has an aria _assertive_ attribute attached. It then puts the _aria-labelledby_ attribute on the category and has it labelled by the div. On change, the label of the category will be changed by the _assertive_ attribute which causes the block to be read immediately.
     When blocks are added to the workspace the inputs can be edited audibly by altering the parts of the strings enclosed in '' that usually contain a letter 'A' or word 'variable'.

**8/11/15:**  Connecting block process updated:
* Press 'e' to enter edit mode.
* Navigate through the connections using 'a' and 'd'.
* Press 'enter' to select the connection, this will also automatically set focus to the toolbox.
* Select a block and press enter to connect it.
note: Spacebar is now used to open and close the menu.

**10/2/15:** Tree View:
* We tried using closures tree view but it did not work for a dynamically
* resizing array

**11/3/15:**  Updated to newest Blockly:
* Block id's were removed so we added a function that adds the id's back on the blocks