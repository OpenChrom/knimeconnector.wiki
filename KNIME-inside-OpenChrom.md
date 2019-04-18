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

0. Press `Ctrl+R` and open the Target Definition *KNIME-AP-3.7-OpenChrom.target*.

   ![open-target](pics/open-target.png)

    Wait until the target is resolved. This can take some time.

0. Click on Set as *Active Target Platform*.

    ![resolved-target](pics/resolved-target.png)

0. Open the `*.product` project and open the product configuration (`*.product`).
   Click on the *Launch an Eclipse application* or *Launch an Eclipse application in debug mode* in the upper-right corner.

    ![launch-product](pics/launch-product.png)