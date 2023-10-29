<!-- (ctime 1393749461 cuser nil mtime 1393749462 muser nil) -->
|テ|ス|ト|ケ|ー|ス|の|作|成|等|で|E|O|F|の|挙|動|を|テ|ス|ト|し|た|い|場|合|、|空|の|ス|ト|リ|ー|ム|が|必|要|に|な|り|ま|す|が|、|空|の|ス|ト|リ|ー|ム|は|、|[|m|a|k|e|-|c|o|n|c|a|t|e|n|a|t|e|d|-|s|t|r|e|a|m|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|m|k|_|c|o|n|.|h|t|m|)|で|0|個|の|ス|ト|リ|ー|ム|を|連|結|し|た|り|、|[|m|a|k|e|-|s|t|r|i|n|g|-|i|n|p|u|t|-|s|t|r|e|a|m|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|m|k|_|s|_|1|.|h|t|m|)|に|空|文|字|列|を|与|え|る|こ|と|で|作|る|こ|と|が|で|き|ま|す|。|
|
|`|`|`|c|l|
|(|r|e|a|d| |(|m|a|k|e|-|c|o|n|c|a|t|e|n|a|t|e|d|-|s|t|r|e|a|m|)|)|
|;|!|!| |e|n|d| |o|f| |f|i|l|e| |o|n| |#|<|C|O|N|C|A|T|E|N|A|T|E|D|-|S|T|R|E|A|M| |:|S|T|R|E|A|M|S| |N|I|L| |{|1|0|2|9|3|A|1|5|2|3|}|>|
|;|!|!| | | | |[|C|o|n|d|i|t|i|o|n| |o|f| |t|y|p|e| |E|N|D|-|O|F|-|F|I|L|E|]|
|
|
|(|r|e|a|d| |(|m|a|k|e|-|s|t|r|i|n|g|-|i|n|p|u|t|-|s|t|r|e|a|m| |"|"|)|)|
|;|!|!| |e|n|d| |o|f| |f|i|l|e| |o|n| |#|<|S|B|-|I|M|P|L|:|:|S|T|R|I|N|G|-|I|N|P|U|T|-|S|T|R|E|A|M| |{|1|0|2|7|C|4|1|4|E|3|}|>|
|;|!|!| | | |[|C|o|n|d|i|t|i|o|n| |o|f| |t|y|p|e| |E|N|D|-|O|F|-|F|I|L|E|]|
|
|
|(|l|e|t| |(|(|s|t|r|e|a|m| |(|m|a|k|e|-|c|o|n|c|a|t|e|n|a|t|e|d|-|s|t|r|e|a|m|)|)|)|
| | |(|l|i|s|t| |(|h|a|n|d|l|e|r|-|c|a|s|e| |(|r|e|a|d| |s|t|r|e|a|m|)|
| | | | | | | | | | |(|e|n|d|-|o|f|-|f|i|l|e| |(|)| |"|e|o|f|"|)|)|
| | | | | | | | |(|h|a|n|d|l|e|r|-|c|a|s|e| |(|r|e|a|d|-|l|i|n|e| |s|t|r|e|a|m|)|
| | | | | | | | | | |(|e|n|d|-|o|f|-|f|i|l|e| |(|)| |"|e|o|f|"|)|)|
| | | | | | | | |(|h|a|n|d|l|e|r|-|c|a|s|e| |(|r|e|a|d|-|c|h|a|r| |s|t|r|e|a|m|)|
| | | | | | | | | | |(|e|n|d|-|o|f|-|f|i|l|e| |(|)| |"|e|o|f|"|)|)|)|)|
|;|=|>| | |(|"|e|o|f|"| |"|e|o|f|"| |"|e|o|f|"|)|
|`|`|`|
|
