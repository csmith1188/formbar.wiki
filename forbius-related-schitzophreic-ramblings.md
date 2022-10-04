My favorite part of Forbius is when he says its forbin time and starts forbing all over the place.

This is the documentation page for the Forbius bot on the Formbar. For now it will be mostly rough notes on whatever I find and will be formatted in a legible fashion later. 

# Relevant files
`formbar\formapp\modules\formbot.py`

`formbar\formapp\modules\bot_ir.py` _(not positive about this one, but seems relevant. Will further investigate)_

# Modules
`formbot.py` and `bot_ir.py` both require you to install a few modules to run. Likely a batch file will be created later that automatically installs them...

## formbot.py
`pip install requests`

Within this file, there is a class named `FormBot`. You need to create an object that uses this class, with a username and a password in order for anything to happen. `objName = FormBot('botname', 'botpassword')`

Once you run this, currently, the formbar will vomit errors because it has an issue with usertypes. 

[error #276](https://github.com/csmith1188/formbar/issues/276)


## bot_ir.py
`pip install ir`
Requires "RPi" module for gpio. pip install RPi does not install anything. 

Without the module, this will not run. 