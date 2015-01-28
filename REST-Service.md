#Definitions
$HOME is the location where they project exists on your workstation. From this location the WEB-INF, DataTables-*, css and js folders should be directly accessible.

#Orientation
1. Look into $HOME/WEB-INF/src/org/bshouse/wsdb/beans/ and determine the name of the new table object

#New REST service
1. Copy the $HOME/WEB-INF/src/org/bshouse/wsdb/stripes/action/ContactApiAction.java into an ApiAction.java (EventApiAction/MusicApiAction/etc) that fits the new table object
2. Open your new class in the editor of your choice
3. Change the URL binding to match the new table object: @UrlBinding("/api/1.0/????/{id}")
4. On line 39, Refactor the "contact" variable name to something that fits better (event/music/etc)
5. Replace "private Contact" with "private ???" where ??? is new class from $HOME/WEB-INF/src/org/bshouse/wsdb/beans/
6. Import the new class (if it does not automatically)
7. Replace the getters/setters for Contact with getters/setters for the new class
8. Search and Replace "Contact.class" with the new class name
9. Search and Replace "List<Contact>" with "List<???>" where ??? is the new class
10. Search for any remaining instances to the work "contact" and replace as suited


#Considerations
The list() method may need additional Criteria to exclude items. For example, to only include data the has a date in the future.