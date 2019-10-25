Players and GMs can enter custom or override data by creating additional Data Files. If you try to customize data by editing original data files you are likely to lose your work each time you receive a Chummer update. Custom and Override Data Files should be saved with UTF-8 encoding.

# Data File Location
Create a folder in Chummer's customdata subdirectory with a unique name, like Dave Home Campaign, to hold your custom and override data files. Later you will use the Tools - Options - Optional Rules tab to select whether your custom data is to be used when you launch Chummer. Initially your new data is not used. Keep a backup copy of this folder in a separate location to help ensure you don't lose it when upgrading or changing versions of Chummer.

# Custom Data File Names
Custom Data File names must start with custom and end with _[datafile].xml. For example, to create custom data for Cyberware, you could name your new file custom_cyberware.xml or custom_StuffFromOtherUsers_cyberware.xml. Custom Data can be spread across multiple Custom Data Files as long as they follow this file naming convention. GUIDs used for new items should be brand new. (A web search will locate sites that create GUIDs online.)

# Override Data Files
Similar to Custom Data Files, you can create Override Data Files which override the content in Chummer's base data files. A GUID used for an override must match that used on the original item. This is useful for changing the BP value of Qualities or changing the bonus information of an item. Override Data Files must start with override and end with _[datafile].xml. For example, to create override data for Cyberware, you could name your new file override_cyberware.xml or override_StuffFromOtherUsers_cyberware.xml. Override Data can be spread across multiple Override Data Files as long as they follow this file naming convention. The XML data in the override file completely replaces the matching item in the base data file, so it is recommended you copy the XML from the base data file into your override file and then make the desired changes.

# Amend Data Files
Amend Data Files are significantly more powerful versions of Override Data Files. They are capable of selectively modifying a given node's contents, or applying the same change to multiple nodes using xpath filters. Amend Data File names must start with amend_ and end with _[datafile].xml. For example, to create amend data for Qualities, you could name your new file amend_qualities.xml or amend_StuffFromOtherUsers_qualities.xml.

In order to elect which nodes should be modified, either an ID or Name node is required, or an xpathfilter attribute on the parent node. This selection is performed by cycles of target -> operate, with default operations being specified according to the node type.
Targeting works by detecting all nodes of the same name at the current level as given in the amend file that comply with xpathfilter if it's defined, otherwise it builds a filter based on matching id child nodes (name child nodes if no id is defined) and matching child nodes with the attribute isidnode="True". If there's still no filter defined after all that, then all nodes of the same name at the current level are targets.

An ID and/or a Name field must be specified for all items regardless, as that is how the system identifies what data to amend. Sub-elements with children that also have ID and/or Name fields (e.g. metavariants lists inside metatype entries) will be treated the same way as their parents, i.e. only nodes present in the amending file will be overwritten, added, or removed.
Operate then performs an operation on all nodes that were targeted with only one exception (addnode). 

* **replace** wholesale replaces all targeted nodes with data that is defined by the amending node. 
* **remove** removes all targeted nodes.
* **addnode** doesn't actually go through the filtering step and just adds one instance of the amending node to the previously targeted location.
* **append** adds text onto the end of the existing content if the node contains pure text, otherwise it functions like addnode.
* **recurse** is special in that doesn't actually manipulate data. Instead, it tells the system to recurse and repeat the target -> operate procedure on the children of all targeted nodes.

If no amendoperation is specified, recurse is the default if the amending node has children, append is the default if the amending node does not have children but no targets were detected (basically behaving like addnode), and replace is the default if the amending node does not have children and at least one target was detected.
If addifnotfound="True" is defined for the amending node and the operation is either recurse or replace, the program will act as if the amending node is using addnode if no targets were detected.

## Examples
In order to change the karma cost of the Wildcard Chimera quality to 10, you could use the below XML. An expanded example including the default operations follows, showing what is done.
```xml
<chummer>
  <qualities>
    <quality>
      <name>Wildcard Chimera</name>
      <karma>10</karma>
    </quality>
  </qualities>
</chummer>
<chummer amendoperation="recurse">
  <qualities amendoperation="recurse">
    <quality xpathfilter="name='Wildcard Chimera'" amendoperation="recurse">
      <karma amendoperation="replace">10</karma>
    </quality>
  </qualities>
</chummer>
```

In order to hide the Bad Rep quality, you could use the below XML.
```xml
<chummer>
  <qualities>
    <quality>
      <name>Bad Rep</name>
      <hide />
    </quality>
  </qualities>
</chummer>
<chummer amendoperation="recurse">
  <qualities amendoperation="recurse">
    <quality xpathfilter="name='Wildcard Chimera'" amendoperation="recurse">
      <hide amendoperation="addnode" />
    </quality>
  </qualities>
</chummer>
```
# Custom Data File Structure
Data in Custom and Override Data Files follow the same data structure as base Data Files. See the description of each Data File type for more detail.

The easiest way to start a new Custom Data File is to copy an existing base Data File. The &lt;version> tag can be safely removed from your new file. When you are done editing it, your Custom Data File should only contain items (identified by GUID) that are not in the base Data File. If a duplicate item exists (same GUID), the information from the base Data File will be used.

Make sure your Custom Data File is 100% valid and properly formatted before attempting to use it with Chummer. Invalid/improperly formatted files that cannot be read may cause Chummer to crash. When you are ready to try your file
use the Tools - Options - Optional Rules tab to enable the directory you made. If your data file does cause Chummer to crash you can edit your file and try again. As a last resort, to get Chummer working again, you can edit the default.xml file to remove your directory from the list of customdirectorynames and then reload Chummer.

# Example
    <chummer>
        <cyberwares>
            <cyberware>
                <id>GUID-GOES-HERE</id> <!--- IMPORTANT: You
                absolutely MUST include a new GUID with a new
                item, or copy the current item if making an
                existing item. www.guidgen.com makes GUIDs -->
                <name>Custom Cyberware Item</name>
                <category>Bodyware</category>
                <rating>0</rating>
                <ess>1</ess>
                <capacity>0</capacity>
                <avail>0</avail>
                <cost>0</cost>
                <source>SR5</source>
                <page>0</page>
            </cyberware>
        </cyberwares>
    </chummer>
