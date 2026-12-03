---
description: Tidy up your library
---

# Cleanup entries

Select the entries you want to change, then choose **Quality → Clean up entries**. Open the tab for the kind of cleanup you want to run.

* **Single field** applies formatters to individual fields. Choose a field and a formatter from the drop-down lists, then click **Add**. For example, use **HTML to LaTeX** to convert HTML markup in a field. **Reset to recommended** replaces the current list with the recommended formatters for the library's BibTeX or biblatex mode. See the [list of formatting actions](saveactions.md).
* **File-related** works with linked files. You can make paths relative, remove links to missing files, rename files using the configured filename pattern, or remove XMP metadata. File renaming cannot be undone.
* **Multi-field** moves or converts information across fields. For example, it can move DOIs from other fields into the DOI field or convert publication dates between BibTeX and biblatex formats.
* **Journal-related** abbreviates or expands journal names. Select an abbreviation style or choose **Unabbreviate**.

Click **Clean up** to run the chosen actions from the active tab on the selected entries. The dialog stays open so you can switch tabs and run another cleanup. Click **Cancel** to close the dialog.

## See also

{% content-ref url="checkintegrity.md" %}
[checkintegrity.md](checkintegrity.md)
{% endcontent-ref %}

{% content-ref url="saveactions.md" %}
[saveactions.md](saveactions.md)
{% endcontent-ref %}

{% content-ref url="managing-field-names-and-their-content.md" %}
[managing-field-names-and-their-content.md](managing-field-names-and-their-content.md)
{% endcontent-ref %}
