OpenChrom nodes are not yet part of the [trusted community contributions](https://www.knime.com/trusted-community-contributions) or any other distribution channel you might be used to. In order to install OpenChrom nodes into KNIME, you need to add a dedicated update site to your KNIME installation.

0. Open the *Help* menu and select *Install new Software...*

    ![install-software](pics/install-software.png)

    ![install-software2](pics/install-software2.png)

0. Click on *Add...*

    ![add-repository](pics/add-repository.png)

0. Add an arbitrary name and the following URL to the dialog:
    https://update.openchrom.net/repositories/knime

    ![add-openchrom-knime-repository](pics/add-openchrom-knime-repository.png)

    Press *OK*.

0. Select the new update site, if not selected already. Make sure *Group items by category* is selected. You should now see the *OpenChrom KNIME nodes* feature.

    ![openchrom-knime-repository](pics/openchrom-knime-repository.png)

    Select it and install it.

0. Restart KNIME.

0. The KNIME node repository should now show the OpenChrom categories and nodes.

    ![knime-connectors](pics/node-repository.png)

    ![knime-connectors](pics/node-repository2.png)