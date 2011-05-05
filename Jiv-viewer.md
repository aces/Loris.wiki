The jiv viewer will be called when a user clicks on a thumbnail in the MRI browser.

If you are having trouble making it work, you should check 2 things: 

## 1- Your Project config file

In your loris_path/project/config.xml

make sure that the pics and jiv files can be found 

`<imagePath>/data/ndn/data</imagePath>`

This path should be the same as $data_dir which is set in your profile.

## 2- show_jiv function

file : loris_path/project/templates/mri_browser_volume_list.tpl

the function named : show_jiv(name, data, combine) needs to be changed

line 49,55 and 56 have incorrect url, the paths are absolute and need to be relative

find `/mri/jiv` and change to `mri/jiv`

