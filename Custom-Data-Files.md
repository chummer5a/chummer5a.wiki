Players and GMs can enter custom or override data by creating additional Data Files. If you try to customize data by editing original data files you are likely to lose your work each time you receive a Chummer update. Custom and Override Data Files should be saved with UTF-8 encoding.

# Data File Location
Create a folder in Chummer's customdata subdirectory with a unique name, like Dave Home Campaign, to hold your custom and override data files. Later you will use the Tools - Options - Optional Rules tab to select whether your custom data is to be used when you launch Chummer. Initially your new data is not used. Keep a backup copy of this directory in a separate location to help ensure you don't lose it when upgrading or changing versions of Chummer.

# Data File Names
Custom Data Files names must start with custom and end with _[datafile].xml. For example, to create custom data for Cyberware, you could name your new file custom_cyberware.xml or custom_StuffFromOtherUsers_cyberware.xml. Custom Data can be spread across multiple Custom Data Files as long as they follow this file naming convention. GUIDs used for new items should be brand new. (A web search will locate sites that make GUIDs online.)

# Override Data Files
Similar to Custom Data Files, you can create Override Data Files which override the content in Chummer's base data files. A GUID used for an override must match that used on the original item. This is useful for changing the BP value of Qualities or changing the bonus information of an item. Override Data Files must start with override and end with _[datafile].xml. For example, to create override data for Cyberware, you could name your new file override_cyberware.xml or override_StuffFromOtherUsers_cyberware.xml. Override Data can be spread across multiple Override Data Files as long as they follow this file naming convention. The XML data in the override file completely replaces the matching item in the base data file, so it is recommended you copy the XML from the base data file into your override file then make the desired changes.

# Custom Data File Structure
Data in Custom and Override Data Files must follow the same data structure as the base Data Files and begin and end with the <chummer> tag. See the description of each Data File for specific information on each file.

The easiest way to start a new Custom Data File is to copy an existing base Data File. The <version> tag can be safely removed from your new file. Your Custom Data File should only contain information that is not already in the base Data File. If duplicate items exist, the information in the base Data File will be used.

As some invalid data files cause Chummer to crash you can make a backup copy of your default.xml file (in the settings directory) before using your data file the first time. Alternately, if you made no backup, you can recover from a crash by manually editing the default.xml file to remove your directory from the list of customdirectorynames.

Make sure your Custom Data File is 100% valid and properly formatted before attempting to use it with Chummer. Invalid/improperly formatted files that cannot be read may cause Chummer to crash. When you are ready to try your file
use the Tools - Options - Optional Rules tab to enable the directory you made.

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