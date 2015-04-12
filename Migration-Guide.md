This is the migration guide to different PrimeFaces versions. Feel free to drop a comment to add any missing points. Please note that this is not a changelog as it only lists changes that may cause backward compatibility issues in your applications.

## 5.0 to 5.1
* Support for literal texts in filterBy-sortBy expressions were deprecated in 5.0 and it is removed in 5.1. These attributes only work with value expression as in the past.
* Deprecated chart components are removed.

## 4.0 to 5.0
* Chart components are deprecated in favor of new generic chart component with new Chart API. Old chart components are still supported but will be removed in a future release.
* ToolbarGroup deprecated, use left and right facets of toolbar instead. (Reverted back as of 5.0.1, both facets and toolbar groups will be supported instead)
* Defining fields in sortBy-filterBy attributes is deprecated use a value expression instead.e.g. sortBy="#{user.name}" instead of sortBy="name"
* DataTable frozen rows feature take an integer value instead of a collection from now on. This value defined how many rows from the start should be frozen.
* LazyDataModel's filters parameter changed to Map<String,Object> instead of Map<String,String> as a requirement of the new Advanced Filtering Feature.
* Dialog: appendToBody was removed in favor of appendTo="@(body)" to gain more flexibility
* Watermark: forElement was removed in favor of for="@(yourSelector)"
* Widgets must be referenced via "PF". e.g. PF('widgetVarName').show() instead of widgetVarName.show();
* DataTable layout changed to table-layout:fixed.
* PrimeFaces Push is reimplemented, PushContext is deprecated, use EventBus instead along with the new Push API.
* ScrollPanel is reimplemented, usage is backward compatible however UI is slightly different.

## 3.5 to 4.0
* MenuModel is rewritten and not backward compatible with the old version.
* DataTable sortBy and filterBy expressions require the plain property name meaning "name" instead of "#{person.name}". Backward compatibility is maintained for expressions like "#{var.property}" but not for complex expressions.
* FileUpload is reimplemented and it is backward compatible except "showButtons" option is removed.
disabledSelection option of column, moved to DataTable, change is backward compatible and the option will be removed from column in a future release.
* AutoComplete: removed process/global/onstart/oncomplete in favor of "p:ajax event="query" process/global/onstart/oncomplete"
* Preferred way of accessing widgets is via PF('widgetVarName').show(), old way (e.g. widgetVarName.show()) is still supported and will be removed in a future version.

## 3.4 to 3.5
* DateSelectEvent, ScheduleDateSelectEvent, ScheduleEntrySelectEvent classes are removed, use SelectEvent instead.
* Column class in SortEvent and ColumnResizeEvent is replaced with UIColumn to support dynamic columns.
* Scrollable and Resizable DataTable-TreeTable features are reimplemented.
* DataTable and TreeTable no longer render cell container div element with classes ui-dt-c and ui-tt-c.
* Sheet component is removed as it duplicated functionality of DataTable.
* Galleria is reimplemented.
* IE7 support is phased out.

## 3.3 to 3.4
* Tree components dom structure has been reimplemented, if you have overwritten trees look and feel, check for compatibility issues.
* RightClick event to open a contextMenu on datatable does not invoke rowSelect ajax behavior event anymore, use dedicated contextMenu event instead.
* DataTable filtering requires filteredValue reference in backing bean, for backwards compatibility if this reference is not defined, filtering will work using view state however this is a fallback and will be removed in future releases.
* Default event of overlayPanel is changed from mousedown to click.
* DataTable widget's clearFilters client side method, now does an ajax call to clear the filters and update the table compared to just clearing filters on client side in prior versions.
* Dialogs on IE7 have fixed widths to overcome IE7 auto width bugs.
height attribute of selectCheckboxMenu is renamed to scrollHeight.
* DataExporter's excludeColumns is replaced by exportable attribute of column.
effectDuration of selectOneMenu renamed to effectSpeed.
* partialSubmit is now false by default. It can be globally configured using primefaces.SUBMIT context parameter and components can override the global setting with provided partialSubmit attribute.
* RequestContext is also available for non-ajax requests as well.

## 3.2 to 3.3
* Scrollable datatable now requires the column width to be defined via width attribute of column instead of style attribute. Tiered and sliding type menus have their own components, name tieredMenu and slideMenu. readOnlyInpuText attribute of calendar is renamed to readOnlyInput.
* Menu component’s position attribute is renamed to overlay as a boolean.

## 3.1 to 3.2
* Growl now uses css to display the severity icons instead of the previous Icon attributes.
* Password component sets feedback mode to false by default.
* Incell editing datatable requires editable attribute to be set true.
* ProgressBar’s oncomplete attribute is removed in favor of complete ajax behavior.
* Incell editing datatable requires editable attribute to be set true.

## 3.0 to 3.1
* Component referencing is now aligned with JSF Spec, if PrimeFaces cannot find a component, it will throw an exception. Since PrimeFaces 2.2 we’ve been logging an info message that component cannot be found and falling back to the client id. If you haven’t ignored these messages and fixed your code since 2.2, there won’t be a problem. If not, you need to update your component referencing with respect to findComponent specification.
* primefaces.THEME_FORMS setting is removed in favor of plain css, if you need to reset the theme aware styles on input components, add a reset css instead.
* Timeline is removed
* Lightbox is reimplemented
* Selectable tree nodes get pointer cursor

## 2.x to 3.0
See the [dedicated page](https://github.com/primefaces/primefaces/wiki/Migration-from-2.x-to-3) for migration from 2 to 3.