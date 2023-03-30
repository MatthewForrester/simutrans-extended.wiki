## Testobj script

```bash
#!/bin/bash

./makeobj pak128
find . -name "*.pak*" -execdir cp '{}' /home/matthew/simutrans/addons/Pak128.Britain-Ex/ \;
/home/matthew/Simutrans-Extended/simutrans-extended/simutrans-extended -nomidi -objects Pak128.Britain-Ex/ -addons -load Multitile-test.sve
(cd /home/matthew/simutrans/addons/Pak128.Britain-Ex/ ; rename -f  -v 's/.pak/.bak/' *.pak)
```