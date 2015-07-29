## Get all blocks in the workspace
    //Check if the workspace is empty
    if (!xmlDoc || !xmlDoc.getElementsByTagName('BLOCK')) {
      console.log("nothings here");
      return null;
    }
    //Add all xml blocks to blockArr 
    var blockArr = xmlDoc.getElementsByTagName('BLOCK');

## Get tags based on other tagnames
    var commentArr = xmlDoc.getElementsByTagName('COMMENT');

## Get the child tags of a block such as value, field, statement, and next
    return blockArr[index].childNodes;  ex return:[field, value, value, value, statement, next]
  
## Get attributes of your block such as the ID
    return blockArr[index].getAttribute('id');  ex return: 17  

## Check for a blocks children depending on the direction your checking
    //The string comparison needs to be in all caps to check properly
    if(blockArr[index].childNodes[index2].nodeName == 'STATEMENT')

## Connection Types
    Input Type = 1    Connecting a block to the right of the current block
    Output Type = 2   Connecting a block to the left of the current block
    Next Type = 3     Connecting a block to the one below it below the current block 
    Previous Type = 4 Connecting to a block above the current block