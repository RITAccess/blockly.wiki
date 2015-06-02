In the case that we need to navigate through an XML file in order to create our own navigation system, it's important to understand how Blockly exports to XML files.  The following explains how to interpret the XML file.

First some terminology.  I suggest you go through the https://developers.google.com/blockly/custom-blocks/block-factory tutorial and mess around with the block editor a little bit, as it gives you some good insight on why these things are named what they are.

Block - A block in blockly.
Value - A container for any "value" that exists in the form of additional blocks.  The blocks evalutate out to a value.
Field - A container for information that is edited directly.  This contains the string or number inside a block.
Type - What kind of a block the block is.  When a block is a value, then this usually is a number, boolean, or string.  This can, however, be the specific block it is.  Print, for example, is the type text_print.  Type is used to determine which blocks can be connected by the editor.
Statement - A section of blocks that accomplish something.  They DO.
Next - A connector.

(still in construction)