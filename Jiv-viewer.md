The jiv viewer will be call when a user click on a pic in the mri browser.

If you are having trouble to make it work, you should check 2 things 

## 1- Your Project config file

In your loris_path/project/config.xml

make sure that the pics and jiv data can be found 

`<imagePath>/data/ndn/data</imagePath>`

## 2- show_jiv function

The code of the viewer needs to be change in order for it to locate the correct jars

loris_path/project/templates/mri_browser_volume_list.tpl

the function named : show_jiv(name, data, combine) need to be changed

line 49,55 and 56 have incorrect url, the paths are absolute and need to be relative

find /mri/jiv and change to mri jiv

