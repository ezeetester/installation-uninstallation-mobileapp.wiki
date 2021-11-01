Welcome to the installation-uninstallation-mobileapp wiki!  

### **What is installation-uninstallation-mobileapp?**
The installation-uninstallation-mobileapp installs a native mobile app and uninstalls it immediately.

### **What problem does this solve?**  
This script an be used for installation and uninstallation testing of a native app.  Hopefully after a large number of installation and uninstallation cycle, it remains to be seen whether the functionality of the app or the app itself remains stable.

### **What environment does the current script work?**
This should work on Android Kit Kat and above.  You also need to have Android SDK, adb etc installed and configured.

### **How do I get the package name?**
Type the following in the terminal when you launch the app `adb logcat | grep "LAUNCHER"`

The longer route is 
`adb logcat > logs_of_test_app.txt`
after this
`cat logs_of_test_app.txt | grep "LAUNCHER"`

Look for cmp = com.xyz.yyy.zzz/.launch_activity
the com.xyz.yyy.zzz is your application's package name.  
The longer route could help you retain logs, just in case you were looking for something else too.


