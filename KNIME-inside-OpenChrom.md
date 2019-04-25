# SDK-Setup

## [Preparations](SDK-preparations)

0. Clone the following projects:

    + [https://github.com/OpenChrom/knimeconnector](https://github.com/OpenChrom/knimeconnector)
    + [https://github.com/OpenChrom/openchromcomp](https://github.com/OpenChrom/openchromcomp)
    + [https://github.com/OpenChrom/processornmrbase](https://github.com/OpenChrom/processornmrbase)

0. Check-out the `develop` branch for all projects.

0. Start Eclipse, preferably with a fresh workspace.

   Hint: We use the *RCP and RAP* Edition of Eclipse but use the *Java Perspective* here.

   ![java-perspective](pics/java-perspective.png)

0. Import all repositories into the workspace using the import wizard (*Existing Projects into Workspace*)

   ![alt text](pics/import-1.png  "alt text")

0. Select all projects and press "Finish".

   ![alt text](pics/import-2.png  "alt text")

0. Press `Ctrl+R` and open the Target Definition *openchrom.community.knime.target*.

    Wait until the target is resolved. This can take some time.

0. Click on Set as *Active Target Platform*.

0. Press `Ctrl+R` and open `net.openchrom.rcp.compilation.community.feature`.

   ![community-feature](pics/community-feature.png) 

   Add the two KNIME features.

   ![knime-features](pics/deprecated-knime-features.png) 

   Save the feature.

   ![community-feature-with-knime](pics/community-feature-with-knime.png) 


0. Press `Ctrl+R` and open the product configuration *openchrom.compilation.community.product*.
   Click on the *Launch an Eclipse application* or *Launch an Eclipse application in debug mode* in the upper-right corner.

0. Open the *Data Analysis* Perspective.

0. In the Project Explorer on the left, right-click and choose *New* &rightarrow; *Project...* &rightarrow; *New KNIME Workflow*.

   The KNIME workflow editor opens up.

   Currently, there is no dedicated KNIME perspective in OpenChrom. Therefore the 'new KNIME project' workaround is always necessary to open up the KNIME workflow editor.

![openchrom-with-knime](pics/openchrom-with-knime.png)