# System Configuration & Download

* For JIRA version 6.1.9
    * Download https://github.com/FraunhoferCESE/HazardTrackingSystem/releases/tag/v0.2-alpha-6.1.9
    * Java version 1.7 required (may be incompatible with Java 1.8 due to dependencies in this version of JIRA)
* For JIRA version 6.3.15
    * Download https://github.com/FraunhoferCESE/HazardTrackingSystem/releases/tag/v0.2-alpha
    * Java 1.7 or 1.8
* Due to major UI changes in JIRA, it is unlikely the plugin will be supported before 5.0.

# Deployment
**Note: This deployment guide assumes that you have a running instance of JIRA.**
  
1. Open the **System Dashboard**. Go ahead and log in you haven't done so.
  
2. From the **System Dashboard**, in the upper-right corner, click the **gears icon** and a drop-down menu should appear.
  
3. From the drop-down menu, click **Add-ons**. Since you are now entering an administrative page, you might be prompted to enter your username and password.
  
4. You should now be on the **Administration** page. Look at the navigation bar of the left side of the page and find the **Manage add-ons** option. This option should be located under the **Atlassian Marketplace** header which is at the top of the navigation bar.
  
5. You should now be on the **Manage add-ons** subpage. Click the **Upload add-on** option which is located on the upper-right side of the subpage.

6. You should now have a pop-up window open. In the pop-up window, click the **Choose File** button and locate the plug-in file (which has a **.jar** file extension).

7. After selecting the plug-in file, you should see it's name next to the **Choose File** button. Click the **Upload** option and wait until JIRA has finished processing your upload.

8. When a new pop-up appears, letting you know that the plug-in is ready for use, you have successfully installed the plugin. You can navigate to the plugin by scrolling to the top of the page and clicking the **HTS** option on the horizontal navigation bar.