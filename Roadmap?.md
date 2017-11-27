# Top Considerations

* Add delete handler\*\* to pair prefab and rendering proxy item, so deleting one deletes the other
    * For SXA could also clear registered renderings (/Presentation/Available Renderings)
* For Experience Editor add "Make Prefab" button to placeholder wrapper too
    * This would grab everything in that placeholder
* Add option "Go to prefab" after creating it, to quickly edit prefab before using it
    * This would expedite changing text to be more general
* Make Sitecore 9 compatible
    * Implement Sitecore 9 dynamic placeholder support

## Other Considerations

* Remove awkward need of static proxy rendering item, and replace with virtual rendering item using Item Provider pipeline processor
    * \*\*Delete handler above would be irrelevant
* Does common multi-site usage need more support?
    * Do we need to support prefabs per SXA tenant?... Or even SXA site group?
* Scaling
    * What is too many prefabs? How do we improve UI for this?
    * Prefabs ribbon?
* User specific prefabs?
    * Or prefabs favoriting?
* When editing a Prefab in a global location, do we need to specify a different site context per prefab?

## What else?

* Let me know your thoughts...
* Which is important to you?