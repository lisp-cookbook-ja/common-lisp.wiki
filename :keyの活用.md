<!-- (ctime 1336366186 cuser nil mtime 1336392187 muser nil) -->
|C|o|m|m|o|n| |L|i|s|p|の|シ|ー|ク|エ|ン|ス|を|扱|う|関|数|に|は|:|k|e|y|に|関|数|を|指|定|す|る|こ|と|で|、|読|み|出|し|方|法|を|指|定|す|る|こ|と|が|可|能|な|こ|と|が|あ|り|ま|す|。|~|%|
|:|k|e|y|を|活|用|す|れ|ば|、|オ|ブ|ジ|ェ|ク|ト|の|ス|ロ|ッ|ト|の|値|に|よ|っ|て|ソ|ー|ト|す|る|等|の|こ|と|が|可|能|で|す|。|~|%|
|ま|た|、|標|準|以|外|の|ラ|イ|ブ|ラ|リ|な|ど|で|も|、|こ|の|規|約|に|沿|っ|た|も|の|が|多|く|あ|り|ま|す|。|~|%|
|:|k|e|y| |が|利|用|で|き|る|C|L|標|準|の|関|数|は|下|記|の|通|り|で|す|~|%|
|[|a|d|j|o|i|n|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|a|d|j|o|i|n|.|h|t|m|)|,| |[|a|s|s|o|c|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|a|s|s|o|c|c|.|h|t|m|)|,| |[|a|s|s|o|c|-|i|f|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|a|s|s|o|c|c|.|h|t|m|)|,| |[|a|s|s|o|c|-|i|f|-|n|o|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|a|s|s|o|c|c|.|h|t|m|)|,| |[|f|i|n|d|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|f|i|n|d|_|.|h|t|m|)|,| |[|f|i|n|d|-|i|f|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|f|i|n|d|_|.|h|t|m|)|,| |[|f|i|n|d|-|i|f|-|n|o|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|f|i|n|d|_|.|h|t|m|)|,| |[|i|n|t|e|r|s|e|c|t|i|o|n|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|i|s|e|c|_|.|h|t|m|)|,| |[|m|e|m|b|e|r|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|a|_|m|e|m|b|e|r|.|h|t|m|)|,| |[|m|e|m|b|e|r|-|i|f|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|m|e|m|_|m|.|h|t|m|)|,| |[|m|e|m|b|e|r|-|i|f|-|n|o|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|m|e|m|_|m|.|h|t|m|)|,| |[|m|e|r|g|e|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|m|e|r|g|e|.|h|t|m|)|,| |[|n|i|n|t|e|r|s|e|c|t|i|o|n|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|i|s|e|c|_|.|h|t|m|)|,| |[|n|s|e|t|-|d|i|f|f|e|r|e|n|c|e|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|e|t|_|d|i|.|h|t|m|)|,| |[|n|s|e|t|-|e|x|c|l|u|s|i|v|e|-|o|r|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|e|t|_|e|x|.|h|t|m|)|,| |[|n|s|u|b|l|i|s|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|l|i|s|.|h|t|m|)|,| |[|n|s|u|b|s|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|s|t|c|.|h|t|m|)|,| |[|n|s|u|b|s|t|-|i|f|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|s|t|c|.|h|t|m|)|,| |[|n|s|u|b|s|t|-|i|f|-|n|o|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|s|t|c|.|h|t|m|)|,| |[|n|u|n|i|o|n|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|u|n|i|o|n|c|.|h|t|m|)|,| |[|p|o|s|i|t|i|o|n|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|p|o|s|_|p|.|h|t|m|)|,| |[|p|o|s|i|t|i|o|n|-|i|f|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|p|o|s|_|p|.|h|t|m|)|,| |[|p|o|s|i|t|i|o|n|-|i|f|-|n|o|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|p|o|s|_|p|.|h|t|m|)|,| |[|p|u|s|h|n|e|w|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|m|_|p|s|h|n|e|w|.|h|t|m|)|,| |[|r|a|s|s|o|c|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|r|a|s|s|o|c|.|h|t|m|)|,| |[|r|a|s|s|o|c|-|i|f|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|r|a|s|s|o|c|.|h|t|m|)|,| |[|r|a|s|s|o|c|-|i|f|-|n|o|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|r|a|s|s|o|c|.|h|t|m|)|,| |[|s|e|t|-|d|i|f|f|e|r|e|n|c|e|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|e|t|_|d|i|.|h|t|m|)|,| |[|s|e|t|-|e|x|c|l|u|s|i|v|e|-|o|r|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|e|t|_|e|x|.|h|t|m|)|,| |[|s|o|r|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|o|r|t|_|.|h|t|m|)|,| |[|s|t|a|b|l|e|-|s|o|r|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|o|r|t|_|.|h|t|m|)|,| |[|s|u|b|l|i|s|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|l|i|s|.|h|t|m|)|,| |[|s|u|b|s|e|t|p|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|s|e|t|.|h|t|m|)|,| |[|s|u|b|s|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|s|t|c|.|h|t|m|)|,| |[|s|u|b|s|t|-|i|f|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|s|t|c|.|h|t|m|)|,| |[|s|u|b|s|t|-|i|f|-|n|o|t|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|s|u|b|s|t|c|.|h|t|m|)|,| |[|u|n|i|o|n|]|(|h|t|t|p|:|/|/|w|w|w|.|l|i|s|p|w|o|r|k|s|.|c|o|m|/|r|e|f|e|r|e|n|c|e|/|H|y|p|e|r|S|p|e|c|/|B|o|d|y|/|f|_|u|n|i|o|n|c|.|h|t|m|)|
|
|#|#| |コ|ー|ド|例|
|下|記|の|例|で|は|、|オ|ブ|ジ|ェ|ク|ト|の|プ|ロ|パ|テ|ィ|を|:|k|e|y|で|拾|う|こ|と|に|よ|り|、|抽|出|、|ソ|ー|ト|、|グ|ル|ー|プ|化|を|し|て|い|ま|す|。|~|%|
|(|ユ|ー|ザ|ー|定|義|の|関|数|の|例|と|し|て|、|c|o|m|.|i|n|f|o|r|m|a|t|i|m|a|g|o|.|c|o|m|m|o|n|-|l|i|s|p|.|l|i|s|t|:|e|q|u|i|v|a|l|e|n|c|e|-|c|l|a|s|s|e|s|を|利|用|し|て|い|ま|す|。|)|
|
|`|`|`|c|l|
|(|i|m|p|o|r|t| |'|c|o|m|.|i|n|f|o|r|m|a|t|i|m|a|g|o|.|c|o|m|m|o|n|-|l|i|s|p|.|l|i|s|t|:|e|q|u|i|v|a|l|e|n|c|e|-|c|l|a|s|s|e|s|)|
|
|;|;|;| |デ|ー|タ|(|購|入|者|名| |商|品|名| |購|入|日|時|(|u|n|i|v|e|r|s|a|l| |t|i|m|e|)|)|
|(|d|e|f|c|l|a|s|s| |i|t|e|m| |(|)|
| | |(|(|p|u|r|c|h|a|s|e|-|d|a|t|e| |:|a|c|c|e|s|s|o|r| |p|u|r|c|h|a|s|e|-|d|a|t|e| |:|i|n|i|t|a|r|g| |:|p|u|r|c|h|a|s|e|-|d|a|t|e|)|
| | | |(|p|u|r|c|h|a|s|e|r| |:|a|c|c|e|s|s|o|r| |p|u|r|c|h|a|s|e|r| |:|i|n|i|t|a|r|g| |:|p|u|r|c|h|a|s|e|r|)|
| | | |(|p|r|o|d|u|c|t|-|n|a|m|e| |:|a|c|c|e|s|s|o|r| |p|r|o|d|u|c|t|-|n|a|m|e| |:|i|n|i|t|a|r|g| |:|p|r|o|d|u|c|t|-|n|a|m|e|)|)|)|
|
|(|d|e|f|v|a|r| |*|i|t|e|m|s|*|
| | |(|m|a|p|c|a|r| |(|l|a|m|b|d|a| |(|p| |n| |d|)|
| | | | | | | | | | | | |(|m|a|k|e|-|i|n|s|t|a|n|c|e| |'|i|t|e|m|
| | | | | | | | | | | | | | | | | | | | | | | | | | | |:|p|u|r|c|h|a|s|e|r| |p|
| | | | | | | | | | | | | | | | | | | | | | | | | | | |:|p|r|o|d|u|c|t|-|n|a|m|e| |n|
| | | | | | | | | | | | | | | | | | | | | | | | | | | |:|p|u|r|c|h|a|s|e|-|d|a|t|e| |d|)|)|
| | | | | | | | |'|(|"|お|そ|松|"| |"|カ|ラ|松|"| |"|チ|ョ|ロ|松|"| |"|一|松|"| |"|十|四|松|"| |"|ト|ド|松|"|)|
| | | | | | | | |'|(|"|テ|レ|ビ|"| |"|テ|レ|ビ|"| |"|エ|ア|コ|ン|"| |"|ノ|ー|ト|P|C|"| |"|扇|風|機|"| |"|掃|除|機|"|)|
| | | | | | | | |'|(|3|5|1|2|6|7|4|6|8|6| |3|5|5|6|8|2|9|8|5|1| |3|5|4|3|5|1|8|6|9|6| |3|5|2|6|5|6|1|1|5|0| |3|5|1|4|8|5|4|8|3|5| |3|5|2|9|8|4|4|1|7|3|)|)|)|
|`|`|`|
|
|`|`|`|c|l|
|;|;|;| |期|間|で|し|ぼ|り|こ|み|
|(|d|e|f|u|n| |b|e|t|w|e|e|n| |(|f|n| |s|t|a|r|t|-|u|t| |e|n|d|-|u|t| |i|t|e|m|s|)|
| | |(|r|e|m|o|v|e|-|i|f|-|n|o|t| |(|l|a|m|b|d|a| |(|i|)|
| | | | | | | | | | | | | | | | | | | |(|<|=| |s|t|a|r|t|-|u|t| |i| |e|n|d|-|u|t| |)|)|
| | | | | | | | | | | | | | | | | |i|t|e|m|s|
| | | | | | | | | | | | | | | | | |:|k|e|y| |f|n|)|)|
|
|
|;|;|;| |オ|ブ|ジ|ェ|ク|ト|の|ス|ロ|ッ|ト|で|ソ|ー|ト|
|(|d|e|f|u|n| |o|r|d|e|r|-|b|y| |(|f|n| |i|t|e|m|s|)|
| | |(|s|o|r|t| |i|t|e|m|s| |#|'|<| |:|k|e|y| |f|n|)|)|
|
|
|;|;|;| |オ|ブ|ジ|ェ|ク|ト|の|ス|ロ|ッ|ト|で|グ|ル|ー|プ|化|
|(|d|e|f|u|n| |g|r|o|u|p|-|b|y| |(|f|n| |i|t|e|m|s|)|
| | |(|e|q|u|i|v|a|l|e|n|c|e|-|c|l|a|s|s|e|s| |i|t|e|m|s| |:|t|e|s|t| |#|'|s|t|r|i|n|g|=| |:|k|e|y| |f|n|)|)|
|
|
|;|;|;| |ア|イ|テ|ム|を|プ|リ|ン|ト|
|(|d|e|f|u|n| |p|r|i|n|t|-|i|t|e|m| |(|i|t|e|m|)|
| | |(|l|e|t| |(|(|i|t|e|m| |(|i|f| |(|c|o|n|s|p| |i|t|e|m|)| |i|t|e|m| |(|l|i|s|t| |i|t|e|m|)|)|)|)|
| | | | |(|f|o|r|m|a|t| |t| |"|商|品| |=| |~|A|~|%|"| |(|p|r|o|d|u|c|t|-|n|a|m|e| |(|c|a|r| |i|t|e|m|)|)|)|
| | | | |(|d|o|l|i|s|t| |(|e| |i|t|e|m|)|
| | | | | | |(|f|o|r|m|a|t| |t| |"|~|4|T|購|入|者|は|、|~|A|さ|ん|~|%|"| |(|p|u|r|c|h|a|s|e|r| |e|)|)| |)|)|)|
|
|
|
|;|;|;| |実|行|
|(|d|o|l|i|s|t| |(|i|t|e|m| |(|g|r|o|u|p|-|b|y| |#|'|p|r|o|d|u|c|t|-|n|a|m|e|
| | | | | | | | | | | | | | | | | | | | | | | | |(|o|r|d|e|r|-|b|y| |#|'|p|u|r|c|h|a|s|e|-|d|a|t|e|
| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |(|b|e|t|w|e|e|n| |#|'|p|u|r|c|h|a|s|e|-|d|a|t|e|
| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |(|e|n|c|o|d|e|-|u|n|i|v|e|r|s|a|l|-|t|i|m|e| |0| |0| |0| |1| |1| |2|0|1|1|)|
| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |(|e|n|c|o|d|e|-|u|n|i|v|e|r|s|a|l|-|t|i|m|e| |0| |0| |0| |3|1| |1|2| |2|0|1|3|)|
| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |*|i|t|e|m|s|*|)|)|)|)|
| | |(|p|r|i|n|t|-|i|t|e|m| |i|t|e|m|)|)|
|;|-|>| | |商|品| |=| |エ|ア|コ|ン|
|;| | | | | | | | |購|入|者|は|、|チ|ョ|ロ|松|さ|ん|
|;| | | | |商|品| |=| |掃|除|機|
|;| | | | | | | | |購|入|者|は|、|ト|ド|松|さ|ん|
|;| | | | |商|品| |=| |ノ|ー|ト|P|C|
|;| | | | | | | | |購|入|者|は|、|一|松|さ|ん|
|;| | | | |商|品| |=| |扇|風|機|
|;| | | | | | | | |購|入|者|は|、|十|四|松|さ|ん|
|;| | | | |商|品| |=| |テ|レ|ビ|
|;| | | | | | | | |購|入|者|は|、|カ|ラ|松|さ|ん|
|;| | | | | | | | |購|入|者|は|、|お|そ|松|さ|ん|
|;|
|;|=|>| | |N|I|L|
|`|`|`|
|
