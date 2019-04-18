# SDK-Setup

## Preparations

### Java 8
OpenChrom is developed using **Java 8**. Make sure you have [Java SE Development KIT 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installed.

### Eclipse IDE
OpenChrom is developed using Eclipse. Download (and install if necessary) [Eclipse for RCP and RAP Developers](https://www.eclipse.org/downloads/packages/release/2018-12/r/eclipse-ide-rcp-and-rap-developers).

---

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

0. Press `Ctrl+R` and open the Target Definition *openchrom.community.knime-3.4.target*.

    Wait until the target is resolved. This can take some time.

0. Click on Set as *Active Target Platform*.

0. Press `Ctrl+R` and open the product configuration *openchrom.compilation.community.product*.
   Click on the *Launch an Eclipse application* or *Launch an Eclipse application in debug mode* in the upper-right corner.

0. Open the *Data Analysis* Perspective.

0. In the Project Explorer on the left, right-click and choose *New* &rightarrow; *Project...* &rightarrow; *New KNIME Workflow*.

   The KNIME workflow editor opens up.

   Currently, there is no dedicated KNIME perspective in OpenChrom. Therefore the 'new KNIME project' workaround is always necessary to open up the KNIME workflow editor.