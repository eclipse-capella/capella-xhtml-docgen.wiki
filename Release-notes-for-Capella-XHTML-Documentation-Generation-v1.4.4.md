# Compatibility

This release is compatible with Capella 1.4.2

# Modifications

## Fixes

* Avoid long file names in generated documentation (diagrams and seachIndex generated pages)
* Support special characters in search index search field (this is not a regexp support)
* Avoid generation failure because of broken file/image link in capella element documentation content

## New contents / content improvements

* Better support for PVMT addon-based generated property values
* Global enhancement of files/images links in Capella element documentation content
  * Support for copy/pasted images
  * Support for UNC links to images
  * Support for http(s) links to images
  * Better support of files with special characters in their name

# List of fixes

* [[566586](https://bugs.eclipse.org/bugs/show_bug.cgi?id=566586)] Broken file links with special characters in their name in generated documentation
* [[566587](https://bugs.eclipse.org/bugs/show_bug.cgi?id=566587)] Copy/pasted images in richtext editor are not generated in documentation
* [568490] XHTML DocGen exports both definition and instantiation of PVMT property
* [569058] Special characters handling in search index
* [[569431](https://bugs.eclipse.org/bugs/show_bug.cgi?id=569431)] Concepts names have too long names
* [[569542](https://bugs.eclipse.org/bugs/show_bug.cgi?id=569542)] Broken file/image links added in a model element description causes generation failing
* [569767] Capella index extension overrides index generation on non-Capella models
* [[569852](https://bugs.eclipse.org/bugs/show_bug.cgi?id=569852)] Images referenced using UNC path in documentation are not exported correctly

[Bugs details](https://bugs.eclipse.org/bugs/buglist.cgi?bug_status=RESOLVED&bug_status=CLOSED&classification=Polarsys&component=GenDoc%20HTML&list_id=20242168&product=Capella&query_format=advanced&resolution=FIXED&target_milestone=1.4.4)