# POST
## /item
finnish _String_

french _String_

alternate _[String]_

score _Number_
## /drop
collection _String_
## /list
title _String_

# GET
## /all
[{id _String_, finnish _String_, french _String_, alternate _[String]_, score _Number_, v _Number_}]
## /list
[{id _String_, title _String_, items _[Objects]_, v Number}]

# PUT
## /list/additem
itemId _String_

listId _String_

## /list/removeitem
itemId _String_

listId _String_
## /populate
## /item/updatescore
itemId _String_

score _Number_

