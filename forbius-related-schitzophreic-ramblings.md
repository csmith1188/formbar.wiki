My favorite part of Forbius is when he says its forbin time and starts forbing all over the place.

This is the documentation page for the Forbius bot on the Formbar. For now it will be mostly rough notes on whatever I find and will be formatted in a legible fashion later. 

# Relevant files
`formbar\formapp\modules\formbot.py`

`formbar\formapp\modules\bot_ir.py` _(not positive about this one, but seems relevant. Will further investigate)_

# Modules
`formbot.py` and `bot_ir.py` both require you to install a few modules to run. Likely a batch file will be created later that automatically installs them...

### formbot.py
`pip install requests`

This file will run however it does not output anything to the command line. The code appears to be logging in to something however no users appear on the userlist. 

### bot_ir.py
`pip install ir`
Requires "RPi" module for gpio. pip install RPi does not install anything. 

Without the module, this will not run. 