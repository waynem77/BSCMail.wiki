For version 4, we want to significantly re-architect the codebase. Some possible things we want to accomplish:
* Move from ant to maven as a build system.
* Change Application to be a singleton. This will eliminate the need to pass an Application object back and forth.
* Move application data out of Main and into a properties file.
* Implement the JavaBean standard for ReadWritable classes.
* Replace the ReadWritable-based IO layers to Hibernate plus a relational database (sqlite?).

After the re-architecting, some possible new features:
* The ability to save/restore various configurations. Currently, the best feature of the XML-based ReadWritable system is that the files can be copied/saved/restored, so the application can switch between various configurations.
* An improved add/edit/delete interface for configuration forms. (The frame could display the data of a selected item. Pressing the add or edit buttons could pop open a dialog to receive the new data.)
