SkipOnTab does *not* rely on setting [`tabindex`](https://www.w3.org/TR/html4/interact/forms.html#h-17.11.1) on elements - it uses javascript events instead. Having some experience in trying to use and maintain a site using tabindex, I would not use it again.

## Drawbacks when using tabindex

* It must be used consistently throughout:
 * [The entire form or you'll confuse the users](https://nickdenardis.com/2009/09/23/avoid-frustrating-users-with-tabindex/). Focus might end up somewhere unexpected in the form, or drop out of the form all toghether, when an element is missing a tabindex.
 * All forms in the entire page in order to avoid unexpected orders. This includes site-wide header and footer.
 * Any re-used page components. Tabindex ranges cannot overlap, nor can they be used in different orders on different pages without re-calculating tabindex (perhaps by using a base value per component instance).
* Setting and keeping track of tabindex, be it statically or dynamically, can become a hassle when inserting/showing a new focusable element or the page layout is changed.
* An element skipped with tabindex cannot be reached by tabbing without
 * Tabbing through the reset of the form (if it has a tabindex just higher than the tabindex of the last focusable element in the form).
 * Tabbing through all the menus (since they are usually at the top, before the form) and links on the page.
* Even the new HTML5 standard allows for inconsistency, favoring platform conventions. The tab order for an undefined tabindex *or* an unparseable tabindex *or* `tabindex="0"` can change between platforms; the user agent ["should follow platform conventions"](https://html.spec.whatwg.org/multipage/interaction.html#tabindex-value). If the tabindex greater than 0, it will be in [sequential focus navigation order](https://html.spec.whatwg.org/multipage/interaction.html#sequential-focus-navigation) with the note that the rules ["do not give a precise ordering"](https://html.spec.whatwg.org/multipage/interaction.html#tabindex-ordered-focus-navigation-scope).

Getting and setting tabindex [doesn't act consistently across browsers](https://web.archive.org/web/20141116233347/http://fluidproject.org:80/blog/2008/01/09/getting-setting-and-removing-tabindex-values-with-javascript), but the [Keyboard Accessibility Plugin](https://wiki.fluidproject.org/display/docs/Keyboard+Accessibility+Plugin+API) should help with that and a lot of other useful things.

Note that the specification for `tabindex` and tabbing navigation changed between [HTML4 tabbing navigation](https://www.w3.org/TR/html401/interact/forms.html#h-17.11.1) and [HTML5 sequential focus navigation](https://html.spec.whatwg.org/multipage/interaction.html#sequential-focus-navigation).

## Advantages when using SkipOnTab

* SkipOnTab (using EmulateTab) always works in the predictable tree order.
* It has improved usability over using `tabindex="-1"`, as skipped elements can always be reached with <kbd>shift</kbd>-<kbd>tab</kbd>. Unless using a non-standard mode of input (as given by an example defined in the HTML5 standard), browsers do not allow elements to be reached by keyboard.<sup>citation needed</sup>

## Drawbacks when using SkipOnTab

* It requires [javascript enabled](https://enable-javascript.com/) browsers.
* It requires [jQuery](https://jquery.com/).
* It only moves to the next non-skipped focusable element in the form/page, not to a specific element in a different part of the form/page.

SkipOnTab is fully dynamic in the way it detects and moves focus.