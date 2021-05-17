The following describes tips of writing menu.

1. [textarea](#textarea)

### textarea

These attributes can be used for textarea type

md-maxlength number
The maximum number of characters allowed in this input. If this is specified, a character counter will be shown underneath the input.

The purpose of md-maxlength is exactly to show the max length counter text. If you don't want the counter text and only need "plain" validation, you can use the "simple" ng-maxlength or maxlength attributes.


ng-trim boolean
If set to false, the input text will be not trimmed automatically. Defaults to true.

aria-label string
Aria-label is required when no label is present. A warning message will be logged in the console if not present.

placeholder string
An alternative approach to using aria-label when the label is not PRESENT. The placeholder text is copied to the aria-label attribute.

md-no-autogrow boolean
When present, textareas will not grow automatically.

md-no-asterisk boolean
When present, an asterisk will not be appended to the inputs floating label.

md-no-resize boolean
Disables the textarea resize handle.

max-rows number
The maximum amount of rows for a textarea.

md-detect-hidden boolean
When present, textareas will be sized properly when they are revealed after being hidden. This is off by default for performance reasons because it guarantees a reflow every digest cycle.

By default the textarea grows as the user types. This can be disabled via the md-no-autogrow attribute.
:black_small_square: If a textarea has the rows attribute, it will treat therows as the minimum height and will continue growing as the user types. For example a textarea with rows="3" will be 3 lines of text high initially. If no rows are specified, the directive defaults to 1.
:black_small_square: The textarea's height gets set on initialization, as well as while the user is typing. In certain situations (e.g. while animating) the directive might have been initialized, before the element got it's final height. In those cases, you can trigger a resize manually by broadcasting a md-resize-textarea event on the scope.
:black_small_square: If you want a textarea to stop growing at a certain point, you can specify the max-rows attribute.
:black_small_square: The textarea's bottom border acts as a handle which users can drag, in order to resize the element vertically. Once the user has resized a textarea, the autogrowing functionality becomes disabled. If you don't want a textarea to be resizeable by the user, you can add the md-no-resize attribute.