The Scene breakdown shows you a list of referenced content and tells you which items are out of date. 
You access it from the Shotgun Menu.

<center>
![Overview of the breakdown](images/breakdown.png) 
</center>

You can select one more more items and hit update selected. 
This will switch the items to use the latest version of the content.


# Scanning the Scene

When the breakdown app scans the scene for references, it will call a special scanning hook.
The scanning hook will return a list of nodes with file corresponding paths. For each
reference it finds, it returns the file path, and tank will look at the file path and first check
if it recognizes it as a publish, and if it does, see if there is a more recent version available.

If the user clicks the update button that is shown for outdated versions, the app will call
another hook to do the actual update work. This means that by customizing these hooks 
it is relatively simple to add new custom nodes to the breakdown.