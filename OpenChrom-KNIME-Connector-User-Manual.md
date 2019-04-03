# OpenChrom KNIME-Connector User Manual

OpenChrom's [NMR-data processing](https://github.com/OpenChrom/openchromcomp/wiki/NMR-Pre-Processing) is fully supported by corresponding KNIME nodes.

This pages will provide you with some information on how to install and use OpenChrom's KNIME nodes.

## Installing the OpenChrom-KNIME-Connector

OpenChrom nodes are not yet part of the [trusted community contributions](https://www.knime.com/trusted-community-contributions) or any other distribution channel you might be used to. In order to install OpenChrom nodes into KNIME, you need to add a dedicated update site to your KNIME installation.

0. Open the *Help* menu and select *Install new Software..."

    ![install-software](images/install-software.png)

    ![install-software2](images/install-software2.png)

0. Click on *Add...*

    ![add-repository](images/add-repository.png)

0. Add an arbitrary name and the following URL to the dialog:
    https://update.openchrom.net/repositories/knime/3.3.2/repository

    ![add-repository2](images/add-repository2.png)

    Press *OK*.

0. Select the new update site, if not selected already. Make sure *Group items by category* is selected. You should now see only the *KNIME Connector* plugin.

    ![knime-connectors](images/knime-connectors.png)

    Select it and install it.

0. Restart KNIME.

0. The KNIME node repository should now show the OpenChrom categories and nodes.

    ![knime-connectors](images/node-repository.png)

    ![knime-connectors](images/node-repository2.png)