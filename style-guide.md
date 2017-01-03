Index Mweb Module Index Framework Index Master Index
class DS/UIKIT/Autocomplete. Autocomplete
Display a search input with autocomplete.

Constructor Index
o Autocomplete
Data Index
o CLS_HOVERED_ITEM
o CLS_ITEM
o CLS_PARENT_ITEM
o datasets
o getSuggestion
o selectedItems
Methods Index
o _selectCurrentInput
o addDataset
o addItems
o cleanDataset
o defaultDataParser
o defaultRemoteSearchEngine
o defaultSearchEngine
o disable
o disableItem
o enable
o enableItem
o getDataset
o getId
o getItem
o getItemByLabel
o getItemFromSuggestion
o getName
o getSelectedItemPosition
o getSelection
o getSelectionByDataset
o getSuggestions
o getValue
o handleEvents
o isDisabled
o isEmpty
o isSelected
o isValid
o onClickOutside
o onFocus
o onHideSuggests
o onKeyDown
o onKeyUp
o onSelect
o onShowSuggests
o onUnselect
o onUpdateSuggests
o removeDataset
o reset
o resetCache
o resetInput
o setId
o showAll
o toggleSelect
o unselectAll
Constructors
new Autocomplete(options)
Display a search input with autocomplete.

Parameters:
Name	Type	Description
options	Object	
The available options.

Properties

Name	Type	Argument	Default	Description
placeholder	String	<optional>
'Search...'	
Input placeholder.

disabled	Boolean	<optional>
false	
Whether the input should be disabled from start.

noResultsMessage	Object	<optional>
'No results.'	
Message to display when there is no available suggestion for given input text. Set to false to prevent suggestions list to display and have no message at all.

typeDelayBeforeSearch	Number	<optional>
500	
Time in milliseconds to wait before starting to search for suggestions.

showSuggestsOnFocus	Boolean	<optional>
false	
True to show local suggestions on input focus.

minLengthBeforeSearch	Number	<optional>
1	
Minimal required length before starting to search for suggestions.

maxSuggestsToDisplay	Number	<optional>
-1	
Max number of suggestions to display. -1 : no limit.

multiSelect	Boolean	<optional>
false	
True to allow more than one item selection in input.

tokenSeparator	String	<optional>
';'	
Token used to separate selected items while getting selection.

allowFreeInput	Boolean	<optional>
false	
True to allow the input of a text that does not match with any suggestions.

filterEngine	String	<optional>
Optional custom definition of filter engine. This could be used as a post-processing on matching data - sort, remove duplicates... On every matching suggestions. Called with one argument : the suggestions matching input text. Expected to return matching items after filtering. No filtering by default.

events	Object	<optional>
The available events.

Properties

Name	Type	Argument	Description
onSelect	function	<optional>
An event dispatched when a suggestion is selected.

onUnselect	function	<optional>
An event dispatched when a suggestion is unselected.

onShowSuggests	function	<optional>
An event dispatched when suggestions are being shown.

onHideSuggests	function	<optional>
An event dispatched when suggestions are being hidden.

onFocus	function	<optional>
An event dispatched when input is focused.

onBlur	function	<optional>
An event dispatched when input is blurred.

onClickOutside	function	<optional>
An event dispatched when clicking outside autocomplete.

onKeyUp	function	<optional>
An event dispatched when pressing key on input field.

onKeyDown	function	<optional>
An event dispatched when releasing key on input field.

datasets	Object	<optional>
Suggestions data with optionals engines for search, filter and template.

Properties

Name	Type	Argument	Default	Description
name	String	<optional>
Name for dataset identification.

displayName	Boolean	<optional>
false	
True to show dataset name with matching suggestions below.

searchUrl	String	<optional>
Optional URL to be used to retrieve remote suggestions instead of passing them through a static array. Expected to contains '{text}' to be set by the input text to search for. Please use remoteSearchEngine for advanced remote suggestions retrieving.

items	Object	<optional>
Static array of suggestions.

Properties

Name	Type	Argument	Default	Description
value	String			
Required suggestion value.

label	String	<optional>
Suggestion label to display. Takes value if none..

subLabel	String	<optional>
Optional, sub-label displayed below label.

disabled	Boolean	<optional>
false	
True if the suggestion is disabled by default.

selected	Boolean	<optional>
false	
Whether to select this item from start.

handler	function	<optional>
An optional handler to call when this item is clicked.

configuration	Object	<optional>
Configuration for dataset manipulations.

Properties

Name	Type	Argument	Description
searchEngine	function	<optional>
Optional custom definition of search engine for the given dataset. Called with two arguments : the dataset and the text being searched. Expected to return matching items for given input text. Default search engine used if none.

remoteSearchEngine	function	<optional>
Optional custom definition of search engine for the given remote dataset. Called with two arguments : the dataset and the text being searched. Expected to return matching items for given input text. Default remote search engine used if none.

filterEngine	function	<optional>
Optional custom definition of filter engine for the given dataset. This could be used as a post-processing on matching data : sort, remove duplicates... On the given dataset only. Called with two arguments : the dataset and suggestions matching input text. Expected to return matching items after filtering. No filtering by default.

templateEngine	Object	<optional>
Optional custom definition of template engine for the given dataset. This could be used to display suggestions the way you want for the given dataset. Called for every matching suggestion with three arguments : the DOM container where you should inject your template, the suggestion dataset and its corresponding item data.

dataParser	function	<optional>
Optional custom method to parse data in a correct output for autocomplete needs from the response of the searchUrl call. Expected to return items in a correct output i.e. Array of items with at least a 'value' for each item, and additionally any variable to be used in a custom templateEngine. defaultDataParser called if none.

onGetResults	function	<optional>
Optional callback that will be called on remote search results retrieve.

onNoResults	function	<optional>
Optional callback that will be called on remote search results retrieve if no results.

onError	function	<optional>
Optional callback that will be called on remote search results retrieve if an error occurred. Called with the data returned by server and the text of the input.

onTimeout	function	<optional>
Optional callback that will be called on remote search results retrieve if a timeout occurred. Called with the data returned by server and the text of the input.

getSuggestion	Object	<optional>
If using some template engine, this could be set to retrieve the correct parent DOM for the suggestion being clicked. Take one argument : the event target element.

Data
CLS_HOVERED_ITEM :String
Additional CSS class for suggestions being fakely hovered through JS code

Type:
String
CLS_ITEM :String
CSS class for suggestions elements

Type:
String
CLS_PARENT_ITEM :String
Additional CSS class for parents elements

Type:
String
datasets :Object[]
The different suggestions datasets with own properties, sources and suggestion retrieve system.

Type:
Object[]
getSuggestion
Called when a click happens inside the suggestions list. Must return the parent 'autocomplete-item' element.

selectedItems :Object[]
The autocomplete items currently selected.

Type:
Object[]
Methods
_selectCurrentInput()
Try to cast the current input as a selection and toggle its selection.

addDataset(options, configuration)
Add a dataset for autocomplete suggestions.

Parameters:
Name	Type	Argument	Description
options	Object	<optional>
The dataset options

Properties

Name	Type	Argument	Default	Description
name	String	<optional>
Name for dataset identification.

displayName	Boolean	<optional>
false	
True to show dataset name with matching suggestions below.

searchUrl	String	<optional>
Optional URL to be used to retrieve remote suggestions instead of passing them through a static array. Expected to contains '{text}' to be set by the input text to search for. Please use remoteSearchEngine for advanced remote suggestions retrieving.

items	Object	<optional>
Static array of suggestions.

Properties

Name	Type	Argument	Default	Description
value	String			
Required suggestion value.

label	String	<optional>
Suggestion label to display. Takes value if none..

subLabel	String	<optional>
Optional, sub-label displayed below label.

disabled	Boolean	<optional>
false	
True if the suggestion is disabled by default.

handler	function	<optional>
An optional handler to call when this item is clicked.

configuration	Object	<optional>
Configuration for dataset manipulations.

Properties

Name	Type	Argument	Description
searchEngine	function	<optional>
Optional custom definition of search engine for the given dataset. Called with two arguments : the dataset and the text being searched. Expected to return matching items for given input text. Default search engine used if none.

remoteSearchEngine	function	<optional>
Optional custom definition of search engine for the given remote dataset. Called with two arguments : the dataset and the text being searched. Expected to return matching items for given input text. Default remote search engine used if none.

filterEngine	function	<optional>
Optional custom definition of filter engine for the given dataset. This could be used as a post-processing on matching data : sort, remove duplicates... On the given dataset only. Called with two arguments : the dataset and suggestions matching input text. Expected to return matching items after filtering. No filtering by default.

templateEngine	Object	<optional>
Optional custom definition of template engine for the given dataset. This could be used to display suggestions the way you want for the given dataset. Called for every matching suggestion with three arguments : the DOM container where you should inject your template, the suggestion dataset and its corresponding item data.

dataParser	function	<optional>
Optional custom method to parse data in a correct output for autocomplete needs from the response of the searchUrl call. Expected to return items in a correct output i.e. Array of items with at least a 'value' for each item, and additionally any variable to be used in a custom templateEngine. defaultDataParser called if none.

onGetResults	function	<optional>
Optional callback that will be called on remote search results retrieve.

onNoResults	function	<optional>
Optional callback that will be called on remote search results retrieve if no results.

onError	function	<optional>
Optional callback that will be called on remote search results retrieve if an error occurred. Called with the data returned by server and the text of the input.

onTimeout	function	<optional>
Optional callback that will be called on remote search. Called with the data returned by server and the text of the input.

addItems(options, dataset)
Add items in the given dataset.

Parameters:
Name	Type	Description
options	Object[]	
Static array of items.

Properties

Name	Type	Argument	Default	Description
parentItemId	String	<optional>
Optional parent item reference.

level	String	<optional>
Optional sub-level (start from 1).

value	String			
Required item value.

label	String	<optional>
Item label to display. Takes value if none..

subLabel	String	<optional>
Optional, sub-label displayed below label.

selected	Boolean	<optional>
false	
Whether to select this item from start.

disabled	Boolean	<optional>
false	
True if the item is disabled by default.

handler	function	<optional>
An optional handler to call when this item is clicked.

dataset	Object	
An existing dataset to be updated.

cleanDataset(id)
Remove every item and cache of the dataset for the given identifier. This will also unselect its selected items. This will keep the dataset available.

Parameters:
Name	Type	Description
id	Number | String	
Identifier of the dataset to clean (position, id or name).

defaultDataParser(data) → {Object}
Default data parser for remote dataset suggestions. Convert input into array.

Parameters:
Name	Type	Description
data	Object	
Input to convert in array (Json object or xml).

Returns:
Input converted in array (if was possible).
Type
Object
defaultRemoteSearchEngine(dataset, text) → {Object}
Default search engine to retrieve matching items from given input text for remote datasets. Simply calls dataset.searchUrl and expects it to return an array of matching items. Do not contains any search logic.

Parameters:
Name	Type	Description
dataset	Object	
Dataset reference where text is being searched.

text	String	
Text being searched

Returns:
Every items from dataset matching given text.
Type
Object
defaultSearchEngine(dataset, text) → {Object}
Default search engine to retrieve matching items from given input text for non-remote datasets. Simple lowercase/contains test.

Parameters:
Name	Type	Description
dataset	Object	
Dataset reference where text is being searched.

text	String	
Text being searched

Returns:
Every items from dataset matching given text.
Type
Object
disable() → {this}
Shorthand for setDisabled()

Returns:
instance.

Type
this
disableItem(id) → {this}
Disable an item for clicking.

Parameters:
Name	Type	Description
id	Number | String | Element	
Identifier of the item to enable.

Returns:
instance.

Type
this
enable() → {this}
Shorthand for setDisabled(false)

Returns:
instance.

Type
this
enableItem(id) → {this}
Enable an item for clicking.

Parameters:
Name	Type	Description
id	Number | String | Element	
Identifier of the item to enable.

Returns:
instance.

Type
this
getDataset(id) → {Object}
Retrieves the specified dataset.

Parameters:
Name	Type	Description
id	Number | String	
Identifier of the item to retrieve (position, id or name).

Returns:
Item object if retrieved, otherwise false.
Type
Object
getId() → {String}
Get the autocomplete input id.

Returns:
The input id.
Type
String
getItem(id) → {Object}
Retrieves the specified item.

Parameters:
Name	Type	Description
id	Number | String | Element	
Identifier of the item to retrieve (node, position, name, id or value).

Returns:
Item object if retrieved, otherwise false.
Type
Object
getItemByLabel(label) → {Object}
Retrieves the specified item regarding a given label. Useful when trying to retrieve an item from a given input.

Parameters:
Name	Type	Description
label	String	
Label of the item to retrieve

Returns:
Item object if retrieved, otherwise false.
Type
Object
getItemFromSuggestion(suggestion) → {Object}
Retrieves item from its corresponding DOM suggestion.

Parameters:
Name	Type	Description
suggestion	Element	
Suggestion DOM Element for the item to retrieve.

Returns:
Item object if retrieved, otherwise false.
Type
Object
getName() → {String}
Get the autocomplete input name.

Returns:
The input name.
Type
String
getSelectedItemPosition(id) → {Object}
Returns true if the item is selected knowing is id

Parameters:
Name	Type	Description
id	String	
Item id.

Returns:
The corresponding item position in selected items array
Type
Object
getSelection() → {Object}
Get selection as an array containing every useful items data.

Returns:
Array of every selected items.
Type
Object
getSelectionByDataset(datasetName) → {Object}
Get selected items from given dataset only.

Parameters:
Name	Type	Description
datasetName	String	
Dataset identifier.

Returns:
Array of every selected item from given dataset.
Type
Object
getSuggestions(text, silent)
Determine the available suggestions from each dataset for the given input text.

Parameters:
Name	Type	Description
text	String	
Text for which we want suggestion

silent	Boolean	
True to prevent re-showing suggestions list

getValue() → {String}
Get selection as a String of selected items separated by the token separator.

Returns:
A String of selected items separated by the token separator
Type
String
handleEvents()
Main method for handling events.

isDisabled() → {Boolean}
Get if this input is disabled.

Returns:
Type
Boolean
isEmpty() → {Boolean}
Check if is empty.

Returns:
True if is empty.
Type
Boolean
isSelected(datasetId, value) → {Object}
Returns true if the item is selected knowing a dataset and a value. Useful while getting remote data without identifer.

Parameters:
Name	Type	Description
datasetId	String	
Dataset identifier.

value	String	
Item value.

Returns:
The corresponding selected item, otherwise false.
Type
Object
isValid() → {Boolean}
Check if valid (no matter if empty or not)

Returns:
True if valid.
Type
Boolean
onClickOutside()
Default onClickOutside handler.

onFocus()
Invoked when the autocomplete input field is being focused.

onHideSuggests()
Invoked when the list of suggestions is being hidden.

onKeyDown()
Invoked when a key is typed in the autocomplete input field.

onKeyUp()
Invoked when a key is released in the autocomplete input field.

onSelect(item)
Select the given item.

Parameters:
Name	Type	Description
item	Object	
Item reference

Properties

Name	Type	Argument	Description
id	String	<optional>
Required item id (auto-generated on addItem() / addItems()).

label	String	<optional>
Required item label.

onShowSuggests()
Invoked when the list of suggestions is being displayed.

onUnselect(item)
Unselect the given item.

Parameters:
Name	Type	Description
item	Object	
Item reference

Properties

Name	Type	Argument	Description
id	String	<optional>
Required item id (auto-generated on addItem() / addItems()).

onUpdateSuggests(suggestionsByDataset, silent)
Update suggestions container with the given list of items.

Parameters:
Name	Type	Description
suggestionsByDataset	Object	
List of suggestions to display.

silent	Boolean	
True to prevent re-showing suggestions list

removeDataset(id)
Definetly remove dataset for the given identifier. This will also remove and unselect (if appropriate) its items.

Parameters:
Name	Type	Description
id	Number | String	
Identifier of the dataset to remove (position, id or name).

reset()
Reset input and selection.

resetCache()
Reset data cache of every dataset.

resetInput()
Reset input field.

setId(id) → {this}
Set the autocomplete input id attribute.

Parameters:
Name	Type	Description
id	String	
The autocomplete new id.

Returns:
instance.

Type
this
showAll()
Show every items (of non-remote datasets).

toggleSelect(item)
Toggle selection on given item

Parameters:
Name	Type	Description
item	Object	
Item reference

unselectAll()
Unselect every selected items.

This object is included in the framework WebUiAssets and the mweb module UIKIT
If needed, your Imakefile.mk should include the mweb module UIKIT and your IdentityCard should prerequire the framework WebUiAssets.
Copyright © 1999-2017, Dassault Systèmes. All rights reserved.