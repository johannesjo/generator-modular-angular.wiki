1. Open your settings
2. Go to Tools/External Tools
3. Click on the little green plus
4. Check that your options look [like this](http://www.directupload.net/file/d/3942/rs4giady_png) ![](http://www.directupload.net/file/d/3942/rs4giady_png) (with the exception of '--openInIntellij' which is now '--openInEditor'
5. Add all other moda-generators like this
6. Check your .yo-rc.json for editorCommand to match the one youre using
7. You might need to adjust the node-path in the program line as well as in parameters
8. If this does not work execute `sudo vim /etc/environment` and add your node path there
9. Sometimes the $NODE_PATH is messed up in idea. You can circumvent that by setting an env variable in your desktop file.

For an easy access you can use Quick Lists:

1. Open settings
2. Navigate to Appearance & Behaviour/Quick Lists
3. Click on the little plus sign on the right
4. Add a name and add your previously created tasks via the little plus sign on the right. You can find them under External Tools
5. Add a keyboard shortcut for your quicklist (mine is CTRL+ALT+Y).
6. Have fun!
